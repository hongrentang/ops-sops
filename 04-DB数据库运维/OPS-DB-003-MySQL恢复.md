# OPS-DB-003 MySQL 恢复 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-DB-003 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

在数据丢失、误删除、主库损坏时，按全量备份 + Binlog 增量恢复至指定时间点（PITR），RTO ≤ 1 小时、RPO ≤ 5 分钟。

## 2 适用范围

MySQL 8.0（InnoDB）误操作、磁盘损坏、主库宕机恢复；不含主从切换（见 OPS-DB-004）。

## 3 角色与职责

- **执行人**：执行恢复、验证数据。
- **审核人**：批准恢复目标时间点与恢复后上线。
- **DBA**：处理 Binlog 截断、GTID 冲突等复杂恢复。

## 4 前置条件

- 账号：root 账号；恢复后业务账号需重新验证。
- 工具：`mysqldump`、`mysqlbinlog`、`xtrabackup`、`rsync`。
- 备份：确认全量备份 + 覆盖目标时间的 Binlog 可用（OPS-DB-002）。
- 变更单：恢复前须 OPS-REL-001 审批；**先备份当前库**（恢复是覆盖性操作）。
- 窗口：维护窗口内执行，业务停写或切从库只读。

## 5 操作步骤

### 步骤 1：冻结写入并备份现状

- **目的**：避免恢复被新写入覆盖。

```bash
systemctl stop mysqld
cp -a /var/lib/mysql /data/backup/mysql/before_restore_$(date +%F_%H%M)
```

- **预期结果**：mysqld 已停，现状备份完成。

### 步骤 2：确定恢复时间点

```bash
mysqlbinlog --start-datetime="2026-12-30 10:15:00" --stop-datetime="2026-12-30 10:20:00" \
  /data/backup/mysql/binlog/mysql-bin.000123 | head -50
```

- **预期结果**：确认误操作发生在 10:17，目标恢复至 10:16:59。

### 步骤 3：恢复全量备份

```bash
# 方式 A：mysqldump
mysql -uroot -p -e "DROP DATABASE IF EXISTS appdb; CREATE DATABASE appdb;"
zcat /data/backup/mysql/full_2026-12-30_0200.sql.gz | mysql -uroot -p
# 方式 B：xtrabackup
xtrabackup --prepare --target-dir=/data/backup/mysql/xtra_2026-12-30_0200
xtrabackup --copy-back --target-dir=/data/backup/mysql/xtra_2026-12-30_0200
chown -R mysql:mysql /var/lib/mysql
```

- **预期结果**：全量数据导入完成，`SELECT COUNT(*)` 与备份时一致。

### 步骤 4：回放 Binlog 至目标时间

```bash
mysqlbinlog --start-datetime="2026-12-30 02:00:00" --stop-datetime="2026-12-30 10:16:59" \
  --stop-position=0 /data/backup/mysql/binlog/mysql-bin.00012* | mysql -uroot -p
```

- **预期结果**：Binlog 回放无错误，数据状态回到 10:16:59。

### 步骤 5：启动并验证

```bash
systemctl start mysqld
mysql -uroot -p -e "SHOW DATABASES; SELECT COUNT(*) FROM appdb.orders;"
mysqladmin -uroot -p ping
```

- **预期结果**：`mysqld is alive`，抽样行数与预期一致。

### 步骤 6：重建主从（如适用）

```sql
CHANGE REPLICATION SOURCE TO SOURCE_HOST='db-01', SOURCE_USER='repl',
  SOURCE_PASSWORD='XXX', SOURCE_AUTO_POSITION=1;
START REPLICA;
SHOW REPLICA STATUS\G  -- Seconds_Behind_Master ≤ 10
```

- **预期结果**：复制正常，延迟 ≤ 10 秒。

## 6 验证方法

1. 抽查 3 张核心表行数与业务确认一致。
2. 业务方执行 1 次写入 + 1 次查询验证。
3. `mysqlcheck --all-databases --check` 无 corrupt。

## 7 回滚/恢复方法

恢复失败时：`systemctl stop mysqld` → 恢复步骤 1 的 `before_restore_*` 快照 → `systemctl start mysqld`。若 Binlog 回放超目标时间，重新执行步骤 3 全量恢复。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| Binlog 缺失 | 只能恢复到最近全量，RPO 变为 24 小时，升级 P0 告警 |
| `mysqlbinlog` 报错 `file not found` | 检查 Binlog 文件名与归档完整性 |
| 启动报 `InnoDB: Tablespace not found` | 检查 `datadir` 权限与 SELinux |
| 恢复后行数不符 | 检查是否回放了误操作时间点之后的数据 |

## 9 注意事项

- **恢复前必须备份现状**，恢复是不可逆覆盖。
- 双人复核：执行人 + 审核人共同确认目标时间点。
- 恢复期间业务停写或切只读，避免 Binlog 冲突。
- 恢复完成后 24 小时内重点巡检（OPS-DB-001）。

## 10 执行记录模板

| 日期 | 执行人 | 主机 | 恢复类型 | 目标时间 | 备份文件 | 验证结果 | 耗时 | 异常 | 审批 |
|---|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | 张三 | db-01 | PITR | 10:16:59 | full+binlog.000123 | 通过 | 38 分钟 | 无 | 李四 |

## 11 相关 SOP 链接

- OPS-DB-001 MySQL 日常巡检 SOP
- OPS-DB-002 MySQL 备份（全量 / Binlog）SOP
- OPS-DB-004 MySQL 主从切换 SOP
- OPS-DB-006 MySQL 账号与权限管理 SOP
- OPS-BKP-005 备份恢复演练 SOP
