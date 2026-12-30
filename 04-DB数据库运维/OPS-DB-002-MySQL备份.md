# OPS-DB-002 MySQL 备份（全量 / Binlog）SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-DB-002 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每日 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

使用 `mysqldump` / `xtrabackup` 每日全量备份并持续归档 Binlog，保证 RPO ≤ 24 小时（Binlog 归档后 ≤ 5 分钟）、RTO ≤ 1 小时。

## 2 适用范围

MySQL 8.0（InnoDB）生产主库，Rocky/CentOS Stream 9、Ubuntu 22.04，含 Docker 部署。保留策略：全量 7 天、Binlog 30 天、异地一份。

## 3 角色与职责

- **执行人**：配置与执行备份、校验备份文件。
- **审核人**：每周抽查备份可恢复性，批准保留策略变更。
- **DBA**：处理 `xtrabackup` 升级与 Binlog 格式变更。

## 4 前置条件

- 账号：`backup`（`SELECT`、`SHOW VIEW`、`LOCK TABLES`、`RELOAD`、`FILE`），`xtrabackup` 需 root 或 `mysql` 用户读数据目录权限。
- 工具：`mysqldump 8.0`、`percona-xtrabackup 8.0`、`gzip`、`sha256sum`。
- 备份：备份目录 `/data/backup/mysql/` 与数据目录不同盘；异地存储可用（OPS-BKP-007）。
- 变更单：新增/修改备份任务须 OPS-REL-001 审批；全量备份窗口 02:00–04:00。
- 窗口：全量备份在低峰 02:00 执行，Binlog 归档每 5 分钟。

## 5 操作步骤

### 步骤 1：确认 Binlog 已开启

- **目的**：Binlog 是全量与增量之间的桥梁。

```sql
SHOW VARIABLES LIKE 'log_bin%';
SHOW VARIABLES LIKE 'binlog_format';
SHOW VARIABLES LIKE 'gtid_mode';
```

- **预期结果**：`log_bin=ON`，`binlog_format=ROW`，`gtid_mode=ON`（开启 GTID 便于恢复）。

### 步骤 2：全量逻辑备份（mysqldump）

```bash
mysqldump -uroot -p --single-transaction --routines --triggers \
  --events --master-data=2 --flush-logs --compress \
  --all-databases | gzip > /data/backup/mysql/full_$(date +%F_%H%M).sql.gz
```

- **预期结果**：文件大小 > 10 MB，`--single-transaction` 保证一致性快照。

### 步骤 3：全量物理备份（xtrabackup）

```bash
xtrabackup --backup --target-dir=/data/backup/mysql/xtra_$(date +%F_%H%M) \
  --user=root --password=XXX --compress --parallel=4
```

- **预期结果**：`xtrabackup: completed OK!`，`xtrabackup_checkpoints` 存在。

### 步骤 4：Binlog 归档

```bash
mysql -uroot -p -e "FLUSH BINARY LOGS;"
cp /var/lib/mysql/binlog.* /data/backup/mysql/binlog/ 2>/dev/null
# 或用 mysqlbinlog --read-from-remote-server 定时拉取
```

- **预期结果**：归档后 `SHOW BINARY LOGS` 中已归档文件不再增长。

### 步骤 5：校验完整性

```bash
sha256sum /data/backup/mysql/full_*.sql.gz > /data/backup/mysql/full_*.sha256
gzip -t /data/backup/mysql/full_*.sql.gz && echo "gzip OK"
xtrabackup --prepare --target-dir=/data/backup/mysql/xtra_*  # 第二次 prepare
```

- **预期结果**：`gzip OK`，`xtrabackup --prepare` 无错误。

### 步骤 6：清理过期备份

```bash
find /data/backup/mysql -name 'full_*.sql.gz' -mtime +7 -delete
find /data/backup/mysql/binlog -mtime +30 -delete
```

- **预期结果**：保留全量 7 天、Binlog 30 天，磁盘占用 ≤ 100 GB。

### 步骤 7：异地同步

```bash
rsync -avz --delete /data/backup/mysql/ backup-server:/backup/mysql/
```

- **预期结果**：异地文件数量与本地一致，校验和一致。

### 步骤 8：登记与告警

- **目的**：备份失败 30 分钟内告警。

```bash
# cron 示例：0 2 * * * /usr/local/bin/mysql_backup.sh >> /var/log/mysql_backup.log 2>&1
# 脚本退出码 != 0 时发邮件/钉钉告警
```

- **预期结果**：备份日志无 `error`，监控面板显示最近备份时间 < 24 小时。

## 6 验证方法

随机抽取昨日备份执行 `mysql -uroot -p -e "source full_*.sql"` 到测试库，数据行数与生产抽样一致；`xtrabackup --prepare` 后 `xtrabackup --copy-back` 可恢复。

## 7 回滚/恢复方法

备份本身无回滚。恢复见 OPS-DB-003：`xtrabackup --prepare --apply-log-only` 后 `--copy-back`，或 `mysql < full.sql.gz`。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 备份文件为 0 字节 | 检查 `mysqldump` 密码与权限，立即重跑 |
| xtrabackup 报错 `file not found` | 检查数据目录权限与 SELinux |
| 磁盘 > 90% | 先清理 30 天外 Binlog，再扩容 |
| Binlog 归档中断 | 手动 `FLUSH BINARY LOGS` 后补归档 |

## 9 注意事项

- 全量备份前确认无大事务（见 OPS-DB-001 步骤 9）。
- `mysqldump` 全量备份期间禁止 `FLUSH TABLES WITH READ LOCK` 长时间占用。
- 备份文件权限 `600`，异地备份加密传输。
- 危险操作：`PURGE BINARY LOGS` 前必须确认 Binlog 已归档。

## 10 执行记录模板

| 日期 | 执行人 | 主机 | 备份类型 | 文件 | 大小 | 校验结果 | 保留至 | 异常 | 审批 |
|---|---|---|---|---|---|---|---|---|---|
| 2026-12-30 02:00 | 张三 | db-01 | 全量+Binlog | full_2026-12-30_0200.sql.gz | 2.1 GB | OK | 2027-01-06 | 无 | 李四 |

## 11 相关 SOP 链接

- OPS-DB-001 MySQL 日常巡检 SOP
- OPS-DB-003 MySQL 恢复 SOP
- OPS-DB-004 MySQL 主从切换 SOP
- OPS-BKP-003 数据库备份策略 SOP
- OPS-BKP-004 备份校验 SOP
