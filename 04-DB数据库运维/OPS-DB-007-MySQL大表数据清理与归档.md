# OPS-DB-007 MySQL 大表数据清理与归档 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-DB-007 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

将 > 100 万行或 > 10 GB 的大表历史数据分批归档至归档库/冷存储，避免单次 `DELETE` 锁表与 Binlog 爆炸。

## 2 适用范围

MySQL 8.0 InnoDB 大表（日志表、订单表、流水表），适用于磁盘 > 80% 或单表增长异常时。

## 3 角色与职责

- **执行人**：分批删除、归档、验证。
- **审核人**：批准删除时间范围与归档保留期。
- **业务**：确认归档后业务可查。

## 4 前置条件

- 账号：root 或 `DELETE` 权限账号。
- 工具：`mysql`、`mysqldump`、`pt-archiver`（可选）。
- 备份：**删除前全量备份 + Binlog 归档**（OPS-DB-002），并在测试库演练。
- 变更单：须 OPS-REL-001 审批，窗口 02:00–04:00。
- 窗口：维护窗口执行，单批 ≤ 5 万行。

## 5 操作步骤

### 步骤 1：评估表大小与增长

```sql
SELECT table_name, table_rows, data_length/1024/1024 MB
FROM information_schema.tables WHERE table_schema='appdb' AND table_rows>1000000;
SELECT COUNT(*) FROM orders WHERE created_at < '2026-06-30';
```

- **预期结果**：确认待清理行数与时间范围。

### 步骤 2：创建归档表

```sql
CREATE TABLE orders_archive LIKE orders;
-- 或归档库：CREATE TABLE archive.orders_archive LIKE appdb.orders;
```

- **预期结果**：归档表结构一致。

### 步骤 3：分批归档（先插后删）

```sql
-- 每批 1 万行，循环执行
INSERT INTO orders_archive SELECT * FROM orders
 WHERE created_at < '2026-06-30' LIMIT 10000;
DELETE FROM orders WHERE created_at < '2026-06-30' LIMIT 10000;
```

- **预期结果**：每批耗时 < 5 秒，复制延迟 ≤ 10 秒。

### 步骤 4：用 pt-archiver（可选）

```bash
pt-archiver --source d=appdb,t=orders --dest d=archive,t=orders_archive \
  --where "created_at < '2026-06-30'" --limit 10000 --no-check-charset
```

- **预期结果**：`pt-archiver` 退出码 0，归档行数 = 删除行数。

### 步骤 5：回收表空间

```sql
OPTIMIZE TABLE orders;  -- 或 ALTER TABLE orders FORCE;
```

- **预期结果**：`data_length` 下降，磁盘使用率下降 ≥ 10%。

### 步骤 6：验证数据完整性

```sql
SELECT COUNT(*) FROM orders_archive WHERE created_at < '2026-06-30';
SELECT COUNT(*) FROM orders WHERE created_at < '2026-06-30';  -- 应为 0
```

- **预期结果**：归档行数与原删除行数一致，业务查询正常。

### 步骤 7：清理 Binlog 并记录

```bash
mysql -uroot -p -e "PURGE BINARY LOGS BEFORE NOW() - INTERVAL 1 DAY;"
```

- **预期结果**：Binlog 保留 ≥ 7 天，磁盘 > 80% 告警解除。

## 6 验证方法

归档行数 = 删除行数；业务抽查 3 条归档数据可查；`SHOW REPLICA STATUS` 延迟 ≤ 10 秒。

## 7 回滚/恢复方法

```sql
INSERT INTO orders SELECT * FROM orders_archive WHERE created_at < '2026-06-30';
-- 或从全量备份恢复（OPS-DB-003）
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 删除锁表 > 60 秒 | 减小批次至 5 千行，检查索引 |
| Binlog 爆炸磁盘 > 90% | 先 `FLUSH BINARY LOGS`，再清理 |
| 归档行数不符 | 停止删除，核对时间范围与主键 |

## 9 注意事项

- **删除前必须全量备份**，双人复核时间范围。
- 禁止 `DELETE` 无 `WHERE` 或无索引的范围删除。
- 归档保留 ≥ 1 年，冷数据迁对象存储。

## 10 执行记录模板

| 日期 | 执行人 | 主机 | 表 | 清理范围 | 归档行数 | 删除行数 | 磁盘变化 | 结果 | 审批 |
|---|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | 张三 | db-01 | orders | < 2026-06-30 | 120 万 | 120 万 | 92%→71% | 通过 | 李四 |

## 11 相关 SOP 链接

- OPS-DB-001 MySQL 日常巡检 SOP
- OPS-DB-002 MySQL 备份（全量 / Binlog）SOP
- OPS-DB-003 MySQL 恢复 SOP
- OPS-DB-005 MySQL 慢查询排查与优化 SOP
