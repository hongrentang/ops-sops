# OPS-DB-010 Redis 备份、恢复与主从切换 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-DB-010 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

保障 Redis 7 数据可恢复：每日 RDB + AOF 备份、异地保留 ≥ 7 天；主库故障时 15 分钟内完成从库提升为主库并恢复写入。

## 2 适用范围

适用于 Redis 7.0/7.2 单机、主从（`replicaof`）与 Sentinel 部署（Rocky Linux 9 / Ubuntu 22.04），不含 Cluster 分片迁移与 MySQL/MongoDB。

## 3 角色与职责

- **执行人（运维工程师）**：执行备份、恢复与切换，记录结果。
- **审核人（运维主管）**：批准切换与恢复，确认业务窗口。
- **DBA**：处理复制中断、AOF 重写异常与数据校验。

## 4 前置条件

- 账号：`admin`（`SAVE`、`BGSAVE`、`REPLICAOF`、`CONFIG` 权限），备份账号只读文件系统。
- 工具：`redis-cli` 7.x、`redis-check-rdb`、`redis-check-aof`、`rsync`、`tar`。
- 备份：确认上一日 RDB/AOF 备份成功，磁盘剩余 ≥ 20GB。
- 变更单：切换与恢复须走 OPS-REL-001，业务确认只读/停写窗口。
- 窗口：备份每日 02:00；切换/恢复在维护窗口（≤ 30 分钟）执行。

## 5 操作步骤

### 步骤 1：确认实例状态与版本

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning PING
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO server | grep redis_version
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO replication
```

- **预期结果**：`PONG`，版本 `7.x`；主库 `role:master`，从库 `master_link_status:up`，延迟 ≤ 10 秒。

### 步骤 2：触发 RDB 全量备份

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning BGSAVE
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning LASTSAVE
ls -lh /var/lib/redis/dump.rdb; date
```

- **预期结果**：`Background saving started`；`LASTSAVE` 时间戳与当前偏差 ≤ 60 秒；`dump.rdb` 大小 > 0 且修改时间 ≤ 5 分钟。

### 步骤 3：校验 RDB 文件完整性

```bash
redis-check-rdb /var/lib/redis/dump.rdb | tail -5
```

- **预期结果**：输出 `Checksum OK`，`rdb_bytes` 与文件大小一致，无 `CRC error`。

### 步骤 4：备份 AOF 并校验

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO persistence | grep -E 'aof_enabled|aof_last_write_status'
redis-check-aof --fix /var/lib/redis/appendonlydir/appendonly.aof.1.base.rdb 2>/dev/null || redis-check-aof /var/lib/redis/appendonlydir/*.aof
tar -czf /backup/redis/redis-aof-$(date +%F).tar.gz -C /var/lib/redis appendonlydir
```

- **预期结果**：`aof_enabled:1`、`aof_last_write_status:ok`；`redis-check-aof` 输出 `AOF analyzed`，无 `CRC error`；归档文件大小 > 0。

### 步骤 5：归档并异地同步

```bash
tar -czf /backup/redis/redis-rdb-$(date +%F).tar.gz -C /var/lib/redis dump.rdb
rsync -avz /backup/redis/ user@10.0.3.10:/backup/redis/ --delete-after
find /backup/redis -name '*.tar.gz' -mtime +7 -delete
```

- **预期结果**：异地同步返回码 0；本地保留最近 7 天备份，`find` 清理后文件数 ≥ 7。

### 步骤 6：从备份恢复（演练/故障时）

```bash
systemctl stop redis
cp /backup/redis/dump.rdb /var/lib/redis/dump.rdb   # 或解压对应日期归档
chown redis:redis /var/lib/redis/dump.rdb
systemctl start redis
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning DBSIZE
```

- **预期结果**：服务 `Active: active`，`PING` 返回 `PONG`，`DBSIZE` 与备份时记录偏差 ≤ 1%。

### 步骤 7：主库故障时提升从库

```bash
# 在目标从库上执行
redis-cli -h 10.0.2.11 -p 6379 -a 'RedisPass' --no-auth-warning REPLICAOF NO ONE
redis-cli -h 10.0.2.11 -p 6379 -a 'RedisPass' --no-auth-warning INFO replication | grep role
```

- **预期结果**：`role:master`；`connected_slaves` 归 0（待其他从库重指向）。

### 步骤 8：重定向其他从库

```bash
# 在其余从库上执行，指向新主库
redis-cli -h 10.0.2.12 -p 6379 -a 'RedisPass' --no-auth-warning REPLICAOF 10.0.2.11 6379
redis-cli -h 10.0.2.12 -p 6379 -a 'RedisPass' --no-auth-warning INFO replication | grep -E 'master_link_status|master_last_io_seconds_ago'
```

- **预期结果**：`master_link_status:up`，`master_last_io_seconds_ago` ≤ 10 秒。

### 步骤 9：Sentinel 模式下验证自动切换（可选）

```bash
redis-cli -p 26379 SENTINEL master mymaster | grep -E '^(name|ip|port|num-slaves|flags)'
redis-cli -p 26379 SENTINEL failover mymaster   # 演练手动故障转移
```

- **预期结果**：`flags:master` 仅 1 个；`failover` 返回 `OK`，≤ 60 秒内新主库 `flags` 变为 `master`。

## 6 验证方法

备份：`redis-check-rdb` 与 `redis-check-aof` 均无 `CRC error`；恢复：`DBSIZE` 偏差 ≤ 1%，抽查 3 个业务 Key 存在；切换：新主库可写（`SET test 1` 成功），从库 `master_link_status:up`。

## 7 回滚/恢复方法

- 切换回滚：旧主库恢复后执行 `REPLICAOF <新主库IP> 6379` 降为从库，确认同步后再切回。
- 恢复回滚：保留恢复前 `dump.rdb` 副本，异常时 `cp` 回并重启。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| `BGSAVE` 状态 `fail` | 查磁盘 > 90% 与 `fork` 日志，扩容后重做 |
| AOF `CRC error` | 用 `redis-check-aof --fix` 修复后重写 AOF |
| 切换后延迟 > 30 秒 | 检查新主库负载与网络，见 OPS-DB-009 |
| Sentinel 未切换 | 查 `sentinel.conf` 的 `down-after-milliseconds`（建议 ≤ 30000） |

## 9 注意事项

- 备份窗口避开业务高峰；`BGSAVE` 期间禁止 `SAVE` 阻塞主线程。
- `maxmemory-policy` 与 `appendonly` 变更须重启或 `CONFIG SET` 后验证持久化。
- 切换前确认新主库数据完整（`DBSIZE` 与旧主偏差 ≤ 1%）。

## 10 执行记录模板

| 日期 | 执行人 | 主机/IP | 类型 | 备份文件 | 大小 | 校验 | 切换/恢复 | 耗时 | 结果 | 审批 |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | 张三 | redis-01/10.0.2.10 | RDB+AOF | redis-rdb-2026-12-30.tar.gz | 1.2GB | OK | 无 | 120s | 通过 | 李四 |

## 11 相关 SOP 链接

- OPS-DB-009 Redis 日常巡检 SOP
- OPS-DB-011 Redis 内存过高与缓存击穿处理 SOP
- OPS-DB-014 数据库版本升级 SOP
- OPS-BKP-003 数据库备份策略 SOP
