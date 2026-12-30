# OPS-DB-009 Redis 日常巡检 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-DB-009 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每日 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

每日核查 Redis 7 实例的可用性、内存、持久化、复制与命中率，量化发现内存、主从延迟、Big Key 与过期 Key 风险，在 OOM 与雪崩前完成处置。

## 2 适用范围

适用于 Rocky Linux 9 / Ubuntu 22.04 上的 Redis 7.0/7.2（单机、主从、Sentinel），不含 Cluster 分片专项巡检（见 OPS-DB-010）与 MySQL/MongoDB。

## 3 角色与职责

- **执行人（运维工程师）**：执行巡检、记录结果、处置 P0/P1 异常并升级。
- **审核人（运维主管）**：复核巡检记录，批准内存扩容与参数变更。
- **DBA**：处理 Big Key、慢日志与复制结构性故障。

## 4 前置条件

- 账号：只读账号 `monitor`（`INFO`、`DBSIZE`、`SLOWLOG`、`MEMORY` 等只读命令），禁止用默认无密码访问生产。
- 工具：`redis-cli` 7.x、`systemctl`、`free`、`df`。
- 备份：确认上一日 RDB/AOF 备份成功（见 OPS-DB-010），巡检只读操作不改变数据。
- 变更单：无；参数变更须另走 OPS-DB-014 / OPS-REL-001。
- 窗口：工作日 09:00–09:30（维护窗口外只读巡检）。

## 5 操作步骤

### 步骤 1：确认服务与版本

- **目的**：确认 redis-server 存活且版本正确。

```bash
systemctl status redis --no-pager
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning PING
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO server | grep -E 'redis_version|tcp_port|uptime_in_seconds'
```

- **预期结果**：`Active: active (running)`，`PONG`，`redis_version` 为 `7.0.x` 或 `7.2.x`，`uptime` > 86400 秒（无非计划重启）。

### 步骤 2：检查内存使用率

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO memory | grep -E 'used_memory_human|maxmemory_human|used_memory_rss_human|mem_fragmentation_ratio'
```

- **预期结果**：`used_memory` ≤ `maxmemory` 的 75% 正常；> 80% 告警登记；> 90% 立即执行 OPS-DB-011。`mem_fragmentation_ratio` 正常范围 1.0–1.5，> 2.0 排查内存碎片。

### 步骤 3：检查 Key 数量与过期策略

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning DBSIZE
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO stats | grep -E 'expired_keys|evicted_keys|keyspace_hits|keyspace_misses'
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning CONFIG GET maxmemory-policy
```

- **预期结果**：`DBSIZE` 环比增幅 < 20%；`evicted_keys` 24 小时增量 < 1000；`maxmemory-policy` 为 `allkeys-lru` 或 `volatile-lru`；命中率 = hits/(hits+misses) ≥ 95%。

### 步骤 4：检查持久化（RDB/AOF）

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO persistence | grep -E 'rdb_last_bgsave_status|rdb_last_bgsave_time_sec|aof_enabled|aof_last_write_status'
ls -lh /var/lib/redis/dump.rdb /var/lib/redis/appendonlydir/ 2>/dev/null
```

- **预期结果**：`rdb_last_bgsave_status:ok`，最近一次 RDB ≤ 24 小时；AOF 启用时 `aof_last_write_status:ok`，`aof_last_write_time` 增量 < 10 秒。

### 步骤 5：检查主从复制状态

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO replication
```

- **预期结果**：主库 `role:master`、`connected_slaves` ≥ 1；从库 `role:slave`、`master_link_status:up`、`master_last_io_seconds_ago` ≤ 10 秒；从库延迟 ≤ 10 秒。

### 步骤 6：检查慢查询日志

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning SLOWLOG GET 10
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning CONFIG GET slowlog-log-slower-than
```

- **预期结果**：无 > 10000 微秒（10ms）的命令；`slowlog-log-slower-than` ≤ 10000。出现 > 100ms 命令须定位 Big Key。

### 步骤 7：检查连接与客户端

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO clients | grep -E 'connected_clients|blocked_clients'
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning CLIENT LIST | wc -l
```

- **预期结果**：`connected_clients` ≤ `maxclients` 的 70%；`blocked_clients` = 0；无单 IP 连接占比 > 50% 的异常。

### 步骤 8：检查 CPU/内存与日志

```bash
free -h; uptime; ps -eo pid,%cpu,%mem,etime,cmd --sort=-%mem | head -10
tail -n 100 /var/log/redis/redis.log | grep -iE 'warning|error|oom|fork'
```

- **预期结果**：主机内存使用率 ≤ 85%（持续 5 分钟 > 85% 告警）；日志无 `OOM command not allowed`、`fork: Cannot allocate memory`。

### 步骤 9：检查大 Key 与过期 Key 分布

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning --scan --pattern '*' | head -20
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO keyspace
```

- **预期结果**：`INFO keyspace` 各 DB 的 `expires` 占比 ≥ 50%（避免无过期 Key 堆积）；无单 Key 内存 > 10MB（用 `MEMORY USAGE <key>` 抽查）。

## 6 验证方法

巡检报告 9 项检查全部有记录且阈值内；`PING` 返回 `PONG`；`INFO persistence` 的 RDB 状态为 `ok`。抽查 1 项：`redis-cli INFO stats` 的命中率 ≥ 95%。

## 7 回滚/恢复方法

巡检为只读操作，无回滚。若误执行写操作，立即按 OPS-DB-010 从最近 RDB/AOF 恢复：

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning BGSAVE
systemctl restart redis   # 仅在确认备份后执行
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 内存 > 90% | 立即 OPS-DB-011，1 小时内扩容或清理 |
| 命中率 < 90% | 检查缓存预热与穿透，见 OPS-DB-011 |
| `master_link_status:down` | 检查主库存活与网络，见 OPS-DB-010 |
| RDB 状态 `fail` | 查日志磁盘空间，手动 `BGSAVE` 验证 |

## 9 注意事项

- 禁止用无密码巡检；禁止在生产执行 `FLUSHALL`、`KEYS *`（用 `--scan`）。
- 阈值：内存 > 80% 告警、> 90% 处理；命中率 < 95% 告警、< 90% 处理。
- 巡检记录当日 10:00 前提交，异常项当天闭环。

## 10 执行记录模板

| 日期 | 执行人 | 主机/IP | 版本 | 内存% | 命中率 | DBSIZE | 复制状态 | 结果 | 异常 | 审批 |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | 张三 | redis-01/10.0.2.10 | 7.2.4 | 62% | 97.2% | 152340 | up | 通过 | 无 | 李四 |

## 11 相关 SOP 链接

- OPS-DB-010 Redis 备份、恢复与主从切换 SOP
- OPS-DB-011 Redis 内存过高与缓存击穿处理 SOP
- OPS-DB-013 数据库连接数过高处理 SOP
- OPS-MON-001 监控体系日常巡检 SOP
