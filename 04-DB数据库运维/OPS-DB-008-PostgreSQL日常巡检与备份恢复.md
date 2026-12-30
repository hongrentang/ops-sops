# OPS-DB-008 PostgreSQL 日常巡检与备份恢复 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-DB-008 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 每日 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

每日巡检 PostgreSQL 16 实例的连接、WAL、复制与容量，并保证 `pg_basebackup` + WAL 归档可恢复。

## 2 适用范围

PostgreSQL 16，Rocky/CentOS Stream 9、Ubuntu 22.04，含主备流复制。

## 3 角色与职责

- **执行人**：巡检、备份、恢复。
- **审核人**：批准参数变更与恢复上线。
- **DBA**：处理复制槽与 WAL 积压。

## 4 前置条件

- 账号：`postgres` 超级用户；巡检用 `monitor`（`pg_monitor` 角色）。
- 工具：`psql`、`pg_basebackup`、`pgBackRest`（可选）、`pg_archivecleanup`。
- 备份：`archive_mode=on`，WAL 归档至 `/data/backup/pg/wal/`。
- 变更单：参数变更须 OPS-REL-001 审批。
- 窗口：巡检 09:00–09:30；全量备份 02:00。

## 5 操作步骤

### 步骤 1：确认服务与版本

```bash
systemctl status postgresql-16 --no-pager
psql -U monitor -c "SELECT version(), pg_is_in_recovery();"
```

- **预期结果**：`Active: active`，主库 `pg_is_in_recovery()=f`。

### 步骤 2：检查磁盘与 WAL

```bash
df -h /var/lib/pgsql/16/data /data/backup/pg
psql -U monitor -c "SELECT pg_size_pretty(pg_database_size('appdb'));"
```

- **预期结果**：磁盘 ≤ 80%，> 80% 告警、> 90% 处理。

### 步骤 3：检查连接数

```sql
SELECT count(*) AS total, state FROM pg_stat_activity GROUP BY state;
SHOW max_connections;
```

- **预期结果**：连接数 ≤ `max_connections` 的 70%，`idle` 占比正常。

### 步骤 4：检查复制状态

```sql
SELECT client_addr, state, pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS lag_bytes
FROM pg_stat_replication;
```

- **预期结果**：备库 `state=streaming`，延迟 ≤ 10 MB。

### 步骤 5：检查长事务与锁

```sql
SELECT pid, state, now()-query_start AS dur, query FROM pg_stat_activity
WHERE state <> 'idle' ORDER BY dur DESC LIMIT 10;
SELECT * FROM pg_locks WHERE granted = false;
```

- **预期结果**：无 > 300 秒事务；无未授权锁等待。

### 步骤 7：全量备份（pg_basebackup）

```bash
pg_basebackup -D /data/backup/pg/base_$(date +%F_%H%M) -Ft -z -P -U backup
```

- **预期结果**：`pg_basebackup` 退出码 0，备份文件 > 100 MB。

### 步骤 8：检查 WAL 归档

```bash
ls -lh /data/backup/pg/wal/ | tail -10
psql -U monitor -c "SHOW archive_mode; SHOW archive_command;"
```

- **预期结果**：WAL 归档文件持续增长，`archive_mode=on`。

### 步骤 9：恢复演练（按需）

```bash
# 恢复至指定时间点
# recovery_target_time='2026-12-30 10:16:59'
pg_ctl -D /data/pg_restore -l logfile start
```

- **预期结果**：恢复后 `pg_is_in_recovery()=f`，抽查行数一致。

## 6 验证方法

10 项检查全部记录；备份文件可 `pg_verifybackup` 验证；恢复演练抽查 3 张表行数一致。

## 7 回滚/恢复方法

恢复失败时恢复原数据目录快照：

```bash
cp -a /var/lib/pgsql/16/data /data/backup/pg/data_before_$(date +%F_%H%M)
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| WAL 归档中断 | 检查 `archive_command` 路径与磁盘 |
| 备库延迟 > 100 MB | 检查备库负载与复制槽 |
| 磁盘 > 90% | 清理过期 WAL，见 OPS-SRV-004 |
| 长事务 > 300 秒 | 评估 `pg_terminate_backend(pid)` |

## 9 注意事项

- 备份前确认无大事务；`pg_basebackup` 期间禁止 `VACUUM FULL`。
- 复制槽未清理会导致 WAL 积压磁盘满。
- 阈值：磁盘 > 80% 告警、> 90% 处理；连接 > 70% 告警。

## 10 执行记录模板

| 日期 | 执行人 | 主机 | 版本 | 磁盘% | 连接数 | 复制延迟 | 备份结果 | 异常 | 审批 |
|---|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | 张三 | pg-01 | 16.2 | 58% | 80/200 | 2 MB | 通过 | 无 | 李四 |

## 11 相关 SOP 链接

- OPS-DB-001 MySQL 日常巡检 SOP
- OPS-DB-002 MySQL 备份（全量 / Binlog）SOP
- OPS-DB-003 MySQL 恢复 SOP
- OPS-DB-013 数据库连接数过高处理 SOP
- OPS-BKP-005 备份恢复演练 SOP
