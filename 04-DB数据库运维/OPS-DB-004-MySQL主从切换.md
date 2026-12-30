# OPS-DB-004 MySQL 主从切换 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-DB-004 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

主库宕机或维护时，60 分钟内将从库提升为主库、重建复制链路，业务中断 ≤ 5 分钟。

## 2 适用范围

MySQL 8.0 GTID 主从（1 主 1 从或 1 主多从），Rocky/CentOS Stream 9、Ubuntu 22.04。含 MHA / Orchestrator 辅助场景。

## 3 角色与职责

- **执行人**：执行切换、重建复制。
- **审核人**：批准切换并通知业务。
- **DBA**：处理 GTID 冲突、数据不一致。

## 4 前置条件

- 账号：root + `repl` 复制账号（`REPLICATION SLAVE`）。
- 工具：`mysql` 客户端、Prometheus MySQL Exporter、VIP 脚本（可选）。
- 备份：切换前确认从库 `Seconds_Behind_Master ≤ 10` 秒。
- 变更单：计划切换须 OPS-REL-001 审批；故障切换可事后补单。
- 窗口：计划切换在维护窗口；故障切换立即执行。

## 5 操作步骤

### 步骤 1：确认主库故障

- **目的**：避免双主写入。

```bash
systemctl status mysqld; mysqladmin -h db-01 -uroot -p ping
```

- **预期结果**：主库 `ping` 超时或 `Active: failed`。

### 步骤 2：确认从库复制状态

```sql
SHOW REPLICA STATUS\G
-- Replica_IO_Running: Yes, Replica_SQL_Running: Yes, Seconds_Behind_Master ≤ 10
```

- **预期结果**：从库已追平主库（延迟 ≤ 10 秒）。

### 步骤 3：停止从库复制并提升为主库

```sql
STOP REPLICA;
RESET REPLICA ALL;
SET GLOBAL read_only = OFF;
SET GLOBAL super_read_only = OFF;
```

- **预期结果**：从库可写，`read_only=OFF`。

### 步骤 4：修改新主库 server_id 与 VIP

```bash
# 在 my.cnf 中确认 server_id 唯一，重启或动态修改
mysql -uroot -p -e "SET GLOBAL server_id = 2;"
# 绑定 VIP（示例）
ip addr add 10.0.1.100/24 dev eth0
```

- **预期结果**：新主库 server_id 唯一，VIP 可达。

### 步骤 5：重建其他从库指向新主库

```sql
STOP REPLICA; RESET REPLICA ALL;
CHANGE REPLICATION SOURCE TO SOURCE_HOST='10.0.1.100', SOURCE_USER='repl',
  SOURCE_PASSWORD='XXX', SOURCE_AUTO_POSITION=1, SOURCE_SSL=1;
START REPLICA;
SHOW REPLICA STATUS\G
```

- **预期结果**：`Replica_IO_Running: Yes`，延迟 ≤ 10 秒。

### 步骤 6：更新应用连接串

- **目的**：业务写入指向新主库。

```bash
# 修改应用配置或中间件（ProxySQL / 云数据库 VIP）
# 验证：mysql -h 10.0.1.100 -uroot -p -e "SELECT @@server_id, @@read_only;"
```

- **预期结果**：应用写入成功，新主库 `read_only=OFF`。

### 步骤 7：验证写入与复制

```sql
CREATE DATABASE IF NOT EXISTS switch_test; DROP DATABASE switch_test;
SHOW REPLICA STATUS\G  -- 所有从库延迟 ≤ 10 秒
```

- **预期结果**：写入成功且从库同步。

### 步骤 8：处理旧主库（如恢复）

```bash
# 旧主库恢复后降为从库：
mysql -uroot -p -e "SET GLOBAL read_only=ON; SET GLOBAL super_read_only=ON;"
```

- **预期结果**：旧主库只读，不再接收写入。

## 6 验证方法

1. 新主库可写、所有从库 `Seconds_Behind_Master ≤ 10` 秒。
2. 业务方执行 1 次写入 + 1 次查询。
3. 监控面板主从状态均为绿色。

## 7 回滚/恢复方法

切换失败时：`STOP REPLICA; RESET REPLICA ALL;` 恢复原主库 `read_only=OFF`，将 VIP 切回原主库，重新 `CHANGE REPLICATION SOURCE` 指向原主库并 `START REPLICA`。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 从库延迟 > 60 秒 | 先 `START REPLICA` 追平再提升，必要时全量重建 |
| GTID 冲突 `Error 3092` | 检查 `gtid_executed`，用 `SET GTID_PURGED` 修正 |
| 双主写入 | 立即 `SET read_only=ON` 旧主库，核对数据差异 |
| VIP 绑定失败 | 检查网卡与防火墙，见 OPS-SRV-009 |

## 9 注意事项

- **切换前必须确认从库追平**，否则数据丢失。
- 双人复核：执行人 + 审核人共同确认新主库。
- 切换期间禁止在旧主库写入。
- 切换后 24 小时重点巡检（OPS-DB-001）。

## 10 执行记录模板

| 日期 | 执行人 | 旧主库 | 新主库 | 切换类型 | 延迟(s) | 业务中断 | 验证结果 | 异常 | 审批 |
|---|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | 张三 | db-01 | db-02 | 故障切换 | 3 | 4 分钟 | 通过 | 无 | 李四 |

## 11 相关 SOP 链接

- OPS-DB-001 MySQL 日常巡检 SOP
- OPS-DB-002 MySQL 备份（全量 / Binlog）SOP
- OPS-DB-003 MySQL 恢复 SOP
- OPS-DB-006 MySQL 账号与权限管理 SOP
- OPS-DB-013 数据库连接数过高处理 SOP
