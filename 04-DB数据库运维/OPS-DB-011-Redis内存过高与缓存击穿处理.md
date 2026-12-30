# OPS-DB-011 Redis 内存过高与缓存击穿处理 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-DB-011 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

当 Redis 7 内存使用率 > 80% 或缓存击穿（热点 Key 失效瞬间大量请求回源）时，30 分钟内定位 Big Key/无过期 Key 并扩容或预热，避免 OOM、驱逐雪崩与回源压垮 MySQL。

## 2 适用范围

适用于 Redis 7.0/7.2 单机、主从与 Sentinel 部署（Rocky Linux 9 / Ubuntu 22.04），不含 Cluster 分片扩容与 MySQL/MongoDB。

## 3 角色与职责

- **执行人（运维工程师）**：执行内存定位、清理与预热，记录结果。
- **审核人（运维主管）**：批准内存扩容、参数变更与业务降级。
- **DBA / 应用负责人**：确认热点 Key 业务来源，配合预热与降级。

## 4 前置条件

- 账号：`admin`（`MEMORY`、`CONFIG`、`DEL`、`SCAN` 权限），清理前先备份（见 OPS-DB-010）。
- 工具：`redis-cli` 7.x、`redis-cli --scan`、`redis-cli --bigkeys`（7.2+）、`free`、`df`。
- 备份：确认最近 RDB/AOF 备份成功（≤ 24 小时），磁盘剩余 ≥ 20GB。
- 变更单：扩容与 `maxmemory` 调整须走 OPS-REL-001，业务确认预热窗口。
- 窗口：异常时立即执行；扩容在维护窗口（≤ 30 分钟）完成。

## 5 操作步骤

### 步骤 1：确认内存告警等级

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO memory | grep -E 'used_memory_human|maxmemory_human|used_memory_rss_human|mem_fragmentation_ratio'
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO stats | grep -E 'evicted_keys|expired_keys|keyspace_hits|keyspace_misses'
```

- **预期结果**：内存 > 80% 告警、> 90% 立即处理；命中率 < 95% 告警、< 90% 判定击穿；`evicted_keys` 24 小时增量 > 1000 提示驱逐。

### 步骤 2：定位 Big Key

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning --bigkeys
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning MEMORY USAGE '<热点Key>' SAMPLES 1000
```

- **预期结果**：列出 > 10MB 的 Key；`MEMORY USAGE` 单 Key > 10MB 即为 Big Key，须拆分或分批删除。

### 步骤 3：统计 Key 类型与过期分布

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO keyspace
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning --scan --pattern '*' | wc -l
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning TTL '<热点Key>'
```

- **预期结果**：无过期 Key（`TTL=-1`）占比 > 50% 提示堆积；`DBSIZE` 与 `--scan` 计数偏差 ≤ 1%。

### 步骤 4：检查驱逐策略与 maxmemory

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning CONFIG GET maxmemory
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning CONFIG GET maxmemory-policy
```

- **预期结果**：`maxmemory-policy` 为 `allkeys-lru` 或 `volatile-lru`；`maxmemory` ≤ 主机内存的 70%（留 OS 与 fork 余量）。

### 步骤 5：清理无用与过期 Key（分批）

```bash
# 先备份，再分批删除，避免 DEL 大 Key 阻塞
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning BGSAVE
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning --scan --pattern 'temp:*' | head -100 | xargs -I{} redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning DEL {}
```

- **预期结果**：每批 ≤ 100 个 Key，单批耗时 ≤ 5 秒；删除后内存下降 ≥ 5%。

### 步骤 6：扩容 maxmemory（动态调整）

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning CONFIG SET maxmemory 16gb
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning CONFIG GET maxmemory
```

- **预期结果**：`CONFIG GET` 返回 `16gb`（或主机内存 70% 的值）；`INFO memory` 的 `maxmemory_human` 同步更新。

### 步骤 7：处理缓存击穿——预热热点 Key

```bash
# 业务侧预热：批量回填热点 Key 并设置过期
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning SET 'hot:product:1001' '{"id":1001}' EX 3600
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning TTL 'hot:product:1001'
```

- **预期结果**：预热后命中率回升 ≥ 95%；`TTL` 为 3600 秒（或业务约定），无 `TTL=-1`。

### 步骤 8：验证慢日志与主从同步

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning SLOWLOG GET 5
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO replication | grep -E 'master_link_status|master_last_io_seconds_ago'
```

- **预期结果**：无 > 100ms 命令；从库 `master_link_status:up`，延迟 ≤ 10 秒。

### 步骤 9：验证内存恢复并记录

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO memory | grep -E 'used_memory_human|maxmemory_human'
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO stats | grep -E 'keyspace_hits|keyspace_misses'
```

- **预期结果**：内存使用率 ≤ 75%；命中率 ≥ 95%；`evicted_keys` 增量 < 100/小时。

## 6 验证方法

内存 ≤ 75%、命中率 ≥ 95%、无 > 10MB Big Key 残留；抽查 3 个热点 Key 的 `TTL` 均 > 0；从库延迟 ≤ 10 秒。

## 7 回滚/恢复方法

- `maxmemory` 回滚：`CONFIG SET maxmemory <原值>`，并同步修改 `redis.conf` 后重启验证。
- Key 清理回滚：从最近 RDB/AOF 恢复（见 OPS-DB-010），`DBSIZE` 偏差 ≤ 1%。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 内存仍 > 90% | 检查 `mem_fragmentation_ratio` > 2.0，重启后重写 AOF |
| 击穿反复 | 热点 Key 改逻辑过期 + 互斥锁（SET NX EX），见应用侧 |
| `DEL` 阻塞 > 10 秒 | 改用 `UNLINK`（7.0+）异步删除 |
| 驱逐雪崩 | 临时 `CONFIG SET maxmemory-policy volatile-lru`，评估业务 |

## 9 注意事项

- 禁止在生产用 `KEYS *`、`FLUSHALL`；删除用 `--scan` + `UNLINK`。
- Big Key 拆分须与应用同步，避免旧 Key 残留。
- 预热窗口避开业务高峰，预热量 ≤ 内存 50%。

## 10 执行记录模板

| 日期 | 执行人 | 主机/IP | 内存% | 命中率 | Big Key数 | 清理Key数 | maxmemory | 结果 | 异常 | 审批 |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | 张三 | redis-01/10.0.2.10 | 92%→68% | 88%→97% | 3 | 1200 | 8gb→16gb | 通过 | 无 | 李四 |

## 11 相关 SOP 链接

- OPS-DB-009 Redis 日常巡检 SOP
- OPS-DB-010 Redis 备份、恢复与主从切换 SOP
- OPS-DB-013 数据库连接数过高处理 SOP
- OPS-DB-005 MySQL 慢查询排查与优化 SOP
