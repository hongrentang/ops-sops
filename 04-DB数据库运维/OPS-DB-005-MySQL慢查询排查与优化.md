# OPS-DB-005 MySQL 慢查询排查与优化 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-DB-005 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每周 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

定位执行时间 > 1 秒的慢 SQL，优化索引与 SQL 结构，使慢查询占比 < 1%、单日增量 < 500 条。

## 2 适用范围

MySQL 8.0，含 `slow_query_log`、Performance Schema 与 `pt-query-digest` 工具链。

## 3 角色与职责

- **执行人**：采集慢日志、分析 Top SQL、提出索引建议。
- **审核人**：批准索引变更与上线窗口。
- **DBA / 开发**：修改 SQL 与表结构。

## 4 前置条件

- 账号：`monitor`（`SELECT`、`PROCESS`、`RELOAD`），索引变更用 root。
- 工具：`mysql`、`pt-query-digest`、`EXPLAIN`、Performance Schema。
- 备份：建索引前备份相关表（OPS-DB-002）；`ALTER TABLE ... ADD INDEX` 在线 DDL（`ALGORITHM=INPLACE`）。
- 变更单：索引变更须 OPS-REL-001 审批，窗口 02:00–04:00。
- 窗口：分析可随时进行，变更在维护窗口。

## 5 操作步骤

### 步骤 1：开启慢查询日志

```sql
SET GLOBAL slow_query_log = ON;
SET GLOBAL long_query_time = 1;
SET GLOBAL log_queries_not_using_indexes = ON;
```

- **预期结果**：`slow_query_log=ON`，`long_query_time=1`。

### 步骤 2：采集慢日志

```bash
# 导出 24 小时慢日志
mysqldumpslow -s t -t 20 /var/log/mysql/slow.log
pt-query-digest --type=slowlog --limit=10% /var/log/mysql/slow.log > /tmp/digest.txt
```

- **预期结果**：Top 10 SQL 按总耗时排序，含 `Query_time`、`Rows_examined`。

### 步骤 3：从 Performance Schema 定位

```sql
SELECT digest_text, count_star, avg_timer_wait/1000000000 AS avg_sec,
       sum_rows_examined, sum_rows_sent
FROM performance_schema.events_statements_summary_by_digest
WHERE avg_timer_wait > 1000000000 ORDER BY sum_timer_wait DESC LIMIT 10;
```

- **预期结果**：平均耗时 > 1 秒的 SQL 列出。

### 步骤 4：EXPLAIN 分析

```sql
EXPLAIN SELECT * FROM orders WHERE user_id=123 AND status=1;
EXPLAIN FORMAT=JSON SELECT ...;
```

- **预期结果**：`type` 不为 `ALL`；`key` 非 NULL；`rows` 估计合理；无 `Using temporary; Using filesort` 异常。

### 步骤 5：检查索引与统计信息

```sql
SHOW INDEX FROM orders;
ANALYZE TABLE orders;
SELECT TABLE_NAME, INDEX_LENGTH, DATA_LENGTH FROM information_schema.tables WHERE TABLE_NAME='orders';
```

- **预期结果**：确认缺失索引或统计过期。

### 步骤 6：建索引（在线）

```sql
ALTER TABLE orders ADD INDEX idx_user_status (user_id, status), ALGORITHM=INPLACE, LOCK=NONE;
```

- **预期结果**：建索引不锁表，耗时 < 10 分钟（大表分批）。

### 步骤 7：验证优化效果

```sql
EXPLAIN SELECT * FROM orders WHERE user_id=123 AND status=1;
SELECT digest_text, avg_timer_wait FROM performance_schema.events_statements_summary_by_digest
 WHERE digest_text LIKE '%orders%' LIMIT 5;
```

- **预期结果**：`rows` 下降 ≥ 90%，平均耗时 < 0.1 秒。

### 步骤 8：回归与记录

```bash
# 重新采集 24 小时慢日志，对比 Top SQL 总耗时下降 ≥ 50%
```

- **预期结果**：慢查询增量 < 500 条/日，占比 < 1%。

## 6 验证方法

优化前后 `EXPLAIN` 对比；24 小时慢查询增量下降 ≥ 50%；业务接口 P95 延迟下降。

## 7 回滚/恢复方法

```sql
ALTER TABLE orders DROP INDEX idx_user_status, ALGORITHM=INPLACE, LOCK=NONE;
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 建索引锁表 > 5 分钟 | 检查 `innodb_lock_wait_timeout`，改用 `pt-online-schema-change` |
| 优化后更慢 | 检查索引顺序与统计，`ANALYZE TABLE` 后重测 |
| 慢日志文件 > 1 GB | 轮转清理，见 OPS-SRV-011 |

## 9 注意事项

- 优先覆盖索引与联合索引左前缀，避免 `SELECT *`。
- 大表建索引前备份并在窗口执行。
- 索引数量控制在 5 个以内，避免写性能下降。

## 10 执行记录模板

| 日期 | 执行人 | 主机 | Top SQL | 优化前耗时 | 优化措施 | 优化后耗时 | 结果 | 异常 | 审批 |
|---|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | 张三 | db-01 | SELECT orders | 2.3 s | 加联合索引 | 0.08 s | 通过 | 无 | 李四 |

## 11 相关 SOP 链接

- OPS-DB-001 MySQL 日常巡检 SOP
- OPS-DB-002 MySQL 备份（全量 / Binlog）SOP
- OPS-DB-006 MySQL 账号与权限管理 SOP
- OPS-DB-007 MySQL 大表数据清理与归档 SOP
