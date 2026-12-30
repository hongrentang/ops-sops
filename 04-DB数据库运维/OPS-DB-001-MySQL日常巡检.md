# OPS-DB-001 MySQL 日常巡检 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-DB-001 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每日 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

每日核查 MySQL 8.0 实例的可用性、性能、容量与复制状态，量化发现磁盘、连接、慢查询与主从延迟风险，在故障前完成处置。

## 2 适用范围

适用于 Rocky Linux 9 / CentOS Stream 9、Ubuntu 22.04 上的 MySQL 8.0 主库与从库（含 Docker 部署的 `mysql:8.0` 容器），不含 PostgreSQL、Redis、MongoDB。

## 3 角色与职责

- **执行人（运维工程师）**：执行巡检、记录结果、处置 P0/P1 异常并升级。
- **审核人（运维主管）**：复核巡检记录，批准磁盘扩容、参数变更。
- **DBA**：处理慢查询优化、复制结构性故障。

## 4 前置条件

- 账号：只读账号 `monitor@'%'`（`SELECT`、`SHOW DATABASES`、`PROCESS`、`REPLICATION CLIENT`），禁止使用 root 日常巡检。
- 工具：`mysql` 客户端 8.0、`df`、`free`、`systemctl`、Prometheus MySQL Exporter（可选）。
- 备份：确认上一日全量备份成功（见 OPS-DB-002），巡检只读操作不改变数据。
- 变更单：无；参数变更须另走 OPS-DB-014 / OPS-REL-001。
- 窗口：工作日 09:00–09:30（维护窗口外只读巡检）。

## 5 操作步骤

### 步骤 1：确认服务与版本

- **目的**：确认 mysqld 存活且版本正确。
- **命令**：

```bash
systemctl status mysqld --no-pager
mysql -umonitor -p -e "SELECT VERSION(), @@hostname, @@server_id, NOW();"
```

- **预期结果**：`Active: active (running)`，版本为 `8.0.x`，`NOW()` 与主机时间偏差 ≤ 60 秒。

### 步骤 2：检查磁盘与数据目录

- **目的**：防止数据目录写满导致实例崩溃。

```bash
df -h /var/lib/mysql /var/log/mysql
du -sh /var/lib/mysql/* | sort -h | tail -20
```

- **预期结果**：使用率 ≤ 80% 正常；> 80% 告警并登记；> 90% 立即执行 OPS-DB-007 清理或扩容（见 OPS-SRV-004）。

### 步骤 3：检查连接数

- **目的**：连接打满会拒绝新连接。

```sql
SHOW STATUS LIKE 'Threads_connected';
SHOW VARIABLES LIKE 'max_connections';
SHOW STATUS LIKE 'Aborted_connects';
```

- **预期结果**：`Threads_connected` ≤ `max_connections` 的 70%；`Aborted_connects` 24 小时增量 < 100。

### 步骤 4：检查慢查询与 QPS

```sql
SHOW GLOBAL STATUS LIKE 'Queries';
SHOW GLOBAL STATUS LIKE 'Slow_queries';
SELECT * FROM performance_schema.events_statements_summary_by_digest
 ORDER BY sum_timer_wait DESC LIMIT 10;
```

- **预期结果**：慢查询占比 < 1%；单日慢查询增量 < 500 条，否则按 OPS-DB-005 排查。

### 步骤 5：检查表空间与碎片

```sql
SELECT table_schema, SUM(data_length+index_length)/1024/1024 MB
FROM information_schema.tables
WHERE table_schema NOT IN ('information_schema','performance_schema','sys')
GROUP BY table_schema ORDER BY MB DESC LIMIT 10;
```

- **预期结果**：无单表 24 小时环比增长 > 20% 的异常表。

### 步骤 6：检查主从复制状态

```sql
SHOW REPLICA STATUS\G
```

- **预期结果**：`Replica_IO_Running: Yes`、`Replica_SQL_Running: Yes`、`Seconds_Behind_Master ≤ 10` 秒；异常时执行 OPS-DB-004。

### 步骤 7：检查错误日志与 Binlog

```bash
tail -n 100 /var/log/mysql/error.log | grep -iE 'error|warning|corrupt|innodb'
ls -lh /var/lib/mysql/*.err 2>/dev/null; mysql -umonitor -p -e "SHOW BINARY LOGS;"
```

- **预期结果**：无 `InnoDB: Assertion failure`、`Corrupt` 等致命错误；Binlog 保留 ≥ 7 天。

### 步骤 8：检查 CPU/内存与进程

```bash
free -h; uptime; ps -eo pid,%cpu,%mem,etime,cmd --sort=-%mem | head -10
```

- **预期结果**：内存使用率 ≤ 85%（持续 5 分钟 > 85% 告警）；mysqld 内存 ≤ `innodb_buffer_pool_size` + 20%。

### 步骤 9：检查表锁与长事务

```sql
SELECT * FROM performance_schema.data_locks WHERE OBJECT_NAME IS NOT NULL LIMIT 20;
SELECT trx_id, trx_started, TIME_TO_SEC(TIMESTAMPDIFF(NOW(), trx_started)) AS sec, trx_mysql_thread_id
FROM information_schema.innodb_trx ORDER BY sec DESC LIMIT 10;
```

- **预期结果**：无 > 300 秒的长事务；无阻塞等待 > 60 秒的锁。

### 步骤 10：检查备份与表健康

```sql
mysqlcheck -umonitor -p --check --databases --all-databases 2>&1 | grep -iE 'error|corrupt' || echo "OK"
```

- **预期结果**：无 `Error` / `corrupt`；备份文件时间戳为昨日。

## 6 验证方法

巡检报告 10 项检查全部有记录且阈值内；`SHOW REPLICA STATUS` 延迟 ≤ 10 秒；错误日志无致命错误。抽查 1 项：`mysqladmin -umonitor -p ping` 返回 `mysqld is alive`。

## 7 回滚/恢复方法

巡检为只读操作，无回滚。若误执行写操作，立即按 OPS-DB-002 备份恢复：

```bash
mysql -uroot -p -e "STOP SLAVE; RESET SLAVE ALL;"  # 仅从库，慎用
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 磁盘 > 90% | 立即 OPS-DB-007 / OPS-SRV-004，1 小时内扩容 |
| 复制延迟 > 60 秒 | 检查从库负载与大事务，见 OPS-DB-004 |
| 长事务 > 300 秒 | 定位 `trx_mysql_thread_id`，评估 KILL |
| mysqld 宕机 | `systemctl restart mysqld`，查 error.log，必要时 OPS-DB-003 |

## 9 注意事项

- 禁止用 root 巡检；禁止在生产执行 `OPTIMIZE TABLE`、`FLUSH TABLES WITH READ LOCK`。
- 阈值：磁盘 > 80% 告警、> 90% 处理；CPU/内存持续 > 85% 5 分钟告警。
- 巡检记录当日 10:00 前提交，异常项当天闭环。

## 10 执行记录模板

| 日期 | 执行人 | 主机/IP | 版本 | 磁盘% | 连接数/上限 | 慢查询增量 | 复制延迟(s) | 结果 | 异常 | 审批 |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | 张三 | db-01/10.0.1.10 | 8.0.36 | 62% | 120/500 | 80 | 2 | 通过 | 无 | 李四 |

## 11 相关 SOP 链接

- OPS-DB-002 MySQL 备份（全量 / Binlog）SOP
- OPS-DB-003 MySQL 恢复 SOP
- OPS-DB-004 MySQL 主从切换 SOP
- OPS-DB-005 MySQL 慢查询排查与优化 SOP
- OPS-DB-013 数据库连接数过高处理 SOP
- OPS-MON-001 监控体系日常巡检 SOP
