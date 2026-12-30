# OPS-BKP-003 数据库备份策略 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-BKP-003 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每日（全量 + Binlog 持续） |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | MySQL 8.0、Redis 7、PostgreSQL 15、MongoDB 7（Rocky Linux 9 / Ubuntu 22.04） |

## 1. 目的

保证数据库在误删、误写、宕机后能在 RPO ≤ 15 分钟（Binlog PITR）、RTO ≤ 2 小时内恢复。

## 2. 适用范围

生产 MySQL 8.0 主库、Redis 7、PostgreSQL、MongoDB；不包括测试库与缓存型 Redis（可丢数据）。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| DBA / 运维工程师 | 配置备份、Binlog、主从，执行恢复 |
| 运维主管 | 审批备份窗口与恢复，月度复核 |
| 应用负责人 | 确认备份窗口、恢复后业务验证 |
| 安全工程师 | 确认备份加密与异地权限 |

## 4. 前置条件

- 账号：MySQL `backup` 账号（`SELECT`、`RELOAD`、`LOCK TABLES`、`SHOW VIEW`、`PROCESS`、`FILE`、`BINLOG`）；Redis `redis-cli` 管理员；`mongodump` 账号。
- 工具：`mysqldump`、`xtrabackup`（Percona XtraBackup 8.0）、`redis-cli`、`pg_dump`、`mongodump`、`rclone`。
- 备份：首次备份前，手动 `mysqldump --all-databases` 并校验可导入。
- 变更单：改备份窗口/频率须有变更单。
- 窗口：全量备份每日 02:00–04:00（低峰）；Binlog 持续归档；禁止在发布窗口内做全量。

## 5. 操作步骤

### 步骤 1：开启 Binlog 与 GTID

- **目的**：支持时间点恢复（PITR）。
- **命令或操作**：

```ini
# /etc/my.cnf [mysqld]
server-id=1
log_bin=mysql-bin
binlog_format=ROW
gtid_mode=ON
enforce_gtid_consistency=ON
expire_logs_days=7
```

```bash
systemctl restart mysqld
mysql -uroot -p -e "SHOW VARIABLES LIKE 'log_bin'; SHOW VARIABLES LIKE 'gtid_mode';"
```

- **预期结果**：`log_bin=ON`，`gtid_mode=ON`。

### 步骤 2：MySQL 全量备份（XtraBackup）

- **目的**：在线一致性全量备份。
- **命令或操作**：

```bash
xtrabackup --backup --target-dir=/backup/mysql/full_20261230_020000 \
  --user=backup --password=xxx --parallel=4 --compress
xtrabackup --prepare --target-dir=/backup/mysql/full_20261230_020000
```

- **预期结果**：`xtrabackup_checkpoints` 状态 `backup_completed`，退出码 0。

### 步骤 3：mysqldump 逻辑备份（小库/结构）

- **目的**：跨版本恢复与结构备份。
- **命令或操作**：

```bash
mysqldump -uroot -p --single-transaction --routines --triggers \
  --databases appdb | gzip > /backup/mysql/appdb_20261230_020000.sql.gz
```

- **预期结果**：文件大小 >0，`gzip -t` 通过。

### 步骤 4：Binlog 归档

- **目的**：实现 15 分钟级 RPO。
- **命令或操作**：

```bash
# 每 5 分钟归档当前 binlog
mysql -uroot -p -e "FLUSH BINARY LOGS;"
cp /var/lib/mysql/mysql-bin.* /backup/mysql/binlog/ 2>/dev/null || \
  rsync -a /var/lib/mysql/mysql-bin.* /backup/mysql/binlog/
```

- **预期结果**：`/backup/mysql/binlog/` 每 5 分钟新增文件。

### 步骤 5：Redis 备份（RDB + AOF）

- **目的**：保证缓存与持久化数据。
- **命令或操作**：

```bash
redis-cli -a 'xxx' BGSAVE
redis-cli -a 'xxx' LASTSAVE
cp /var/lib/redis/dump.rdb /backup/redis/dump_20261230_020000.rdb
cp /var/lib/redis/appendonly.aof* /backup/redis/ 2>/dev/null
```

- **预期结果**：RDB 文件时间更新，`redis-check-rdb` 通过。

### 步骤 6：PostgreSQL / MongoDB 备份

- **目的**：覆盖其他数据库。
- **命令或操作**：

```bash
pg_dumpall -U postgres | gzip > /backup/pg/pg_all_20261230_020000.sql.gz
mongodump --uri="mongodb://admin:xxx@db01:27017" --out=/backup/mongo/20261230_020000
```

- **预期结果**：退出码 0，文件/目录完整。

### 步骤 7：配置定时任务与保留

- **目的**：自动化与清理。
- **命令或操作**：

```bash
0 2 * * * /usr/local/bin/backup_mysql_full.sh >> /var/log/backup_mysql.log 2>&1
*/5 * * * * /usr/local/bin/archive_binlog.sh >> /var/log/backup_binlog.log 2>&1
find /backup/mysql/binlog -type f -mtime +7 -delete
find /backup/mysql -maxdepth 1 -type d -name 'full_*' -mtime +7 -exec rm -rf {} +
```

- **预期结果**：全量保留 7 天，Binlog 保留 7 天（异地保留 30 天）。

### 步骤 8：异地同步

- **目的**：防单点丢失。
- **命令或操作**：

```bash
rclone sync /backup/mysql/ remote:backup/mysql/ --progress
```

- **预期结果**：异地文件数量与本地一致（见 OPS-BKP-007）。

### 步骤 9：校验备份可恢复

- **目的**：保证备份可用。
- **命令或操作**：

```bash
# 测试恢复到临时实例
xtrabackup --prepare --target-dir=/backup/mysql/full_20261230_020000 --apply-log-only
mysql -uroot -p -e "SELECT COUNT(*) FROM appdb.t_orders;"
```

- **预期结果**：行数与生产一致 ±5%。

## 6. 验证方法

1. 检查 `SHOW BINARY LOGS;` 与归档目录文件数一致。
2. 随机恢复一次全量 + Binlog 到指定时间点，`SELECT` 数据抽查 10 条。
3. Redis：`redis-cli INFO persistence` 中 `rdb_bgsave_in_progress:0`。
4. Grafana 监控“最后备份时间”在 1 小时内。

## 7. 回滚/恢复方法

MySQL PITR：

```bash
xtrabackup --decompress --target-dir=/backup/mysql/full_20261230_020000
xtrabackup --prepare --target-dir=/backup/mysql/full_20261230_020000
xtrabackup --copy-back --target-dir=/backup/mysql/full_20261230_020000
chown -R mysql:mysql /var/lib/mysql; systemctl start mysqld
mysqlbinlog --start-datetime="2026-12-30 01:00:00" --stop-datetime="2026-12-30 02:00:00" \
  /backup/mysql/binlog/mysql-bin.* | mysql -uroot -p
```

Redis：停服后替换 `dump.rdb` 并启动。恢复前先备份当前数据（双人复核）。

## 8. 异常处理

| 异常 | 处理 |
|---|---|
| `xtrabackup` 退出码 ≠0 | 查日志，磁盘 >90% 先扩容；重跑 `--prepare` |
| Binlog 归档缺失 | 检查 `expire_logs_days`，手动 `FLUSH BINARY LOGS` 补归档 |
| `mysqldump` 锁表超时 | 加 `--single-transaction --max-allowed-packet=512M` |
| Redis BGSAVE 失败 | 查 `INFO persistence`，磁盘满先清理 |

## 9. 注意事项

- **危险操作前强调备份、维护窗口、双人复核**：恢复、覆盖 `/var/lib/mysql` 前先全量备份当前库。
- Binlog 必须与全量备份配套，单独保留 Binlog 无意义。
- 备份账号密码存放于密钥管理（Vault），禁止明文写脚本。
- 大表备份用 XtraBackup，避免 `mysqldump` 长锁。

## 10. 执行记录模板

| 执行人 | 执行时间 | 主机/库 | 备份类型 | 大小 | 结果 | 异常 | 审批 |
|---|---|---|---|---|---|---|---|
|  | 2026-12-30 02:00 | db01/appdb | 全量+Binlog |  | 通过/未通过 |  | 运维主管 |

## 11. 相关 SOP 链接

- OPS-BKP-001 备份策略总则 SOP
- OPS-BKP-002 服务器文件备份 SOP
- OPS-BKP-004 备份校验 SOP
- OPS-BKP-005 备份恢复演练 SOP
- OPS-BKP-007 异地备份 SOP
- OPS-DB-002 MySQL 备份（全量 / Binlog）SOP
- OPS-DB-010 Redis 备份、恢复与主从切换 SOP
