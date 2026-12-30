# OPS-DB-006 MySQL 账号与权限管理 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-DB-006 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

按最小权限原则管理 MySQL 账号，消除 `root@'%'` 远程登录与超期账号，口令 90 天更换。

## 2 适用范围

MySQL 8.0 全部账号，含应用账号、复制账号、备份账号与 DBA 账号。

## 3 角色与职责

- **执行人**：创建/回收账号、改密、审计权限。
- **审核人**：批准高权限账号（`GRANT OPTION`、`SUPER`）。
- **安全**：每月审计（见 OPS-SEC-003）。

## 4 前置条件

- 账号：root（`mysql_native_password` / `caching_sha2_password`）。
- 工具：`mysql` 客户端、`mysql_config_editor`（可选）。
- 备份：改密前记录旧口令于密码柜；变更前备份 `mysql.user`。
- 变更单：新增高权限账号须 OPS-REL-001 审批。
- 窗口：生产改密在低峰执行，先改从库再改主库。

## 5 操作步骤

### 步骤 1：盘点现有账号

```sql
SELECT user, host, plugin FROM mysql.user ORDER BY user, host;
SHOW GRANTS FOR 'appuser'@'10.0.1.%';
```

- **预期结果**：无 `root@'%'`；应用账号仅绑定业务网段。

### 步骤 2：创建应用账号（最小权限）

```sql
CREATE USER 'appuser'@'10.0.1.%' IDENTIFIED BY 'StrongPass_2026!' 
  REQUIRE SSL PASSWORD EXPIRE INTERVAL 90 DAY;
GRANT SELECT, INSERT, UPDATE, DELETE ON appdb.* TO 'appuser'@'10.0.1.%';
```

- **预期结果**：账号创建成功，口令 90 天过期。

### 步骤 3：创建复制账号

```sql
CREATE USER 'repl'@'10.0.1.%' IDENTIFIED BY 'ReplPass_2026!' REQUIRE SSL;
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'10.0.1.%';
```

- **预期结果**：仅 `REPLICATION SLAVE` 权限。

### 步骤 4：修改口令

```sql
ALTER USER 'appuser'@'10.0.1.%' IDENTIFIED BY 'NewPass_2027!';
FLUSH PRIVILEGES;
```

- **预期结果**：新口令登录成功，旧口令失效。

### 步骤 5：回收与禁用账号

```sql
REVOKE ALL PRIVILEGES, GRANT OPTION FROM 'olduser'@'%';
DROP USER 'olduser'@'%';
-- 临时禁用：
ALTER USER 'appuser'@'10.0.1.%' ACCOUNT LOCK;
```

- **预期结果**：账号已删除或锁定，`SHOW GRANTS` 无权限。

### 步骤 6：限制 root 远程登录

```sql
DELETE FROM mysql.user WHERE user='root' AND host='%';
FLUSH PRIVILEGES;
```

- **预期结果**：仅 `root@localhost` 可登录。

### 步骤 7：验证登录

```bash
mysql -h db-01 -uappuser -p'NewPass_2027!' -e "SELECT CURRENT_USER();"
mysql -h db-01 -uroot -p -e "SELECT 1;"  # 应失败
```

- **预期结果**：应用账号成功，root 远程失败。

### 步骤 8：审计与记录

```sql
SELECT user, host, account_locked, password_last_changed FROM mysql.user;
```

- **预期结果**：无超期未改密账号，审计记录归档。

## 6 验证方法

用新口令登录成功、旧口令失败；`SHOW GRANTS` 与申请单一致；应用连接池无报错。

## 7 回滚/恢复方法

```sql
ALTER USER 'appuser'@'10.0.1.%' IDENTIFIED BY 'OldPass_2026!';
GRANT SELECT, INSERT, UPDATE, DELETE ON appdb.* TO 'appuser'@'10.0.1.%';
FLUSH PRIVILEGES;
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 应用连不上 | 检查 host 网段、SSL、防火墙 3306 |
| 改密后复制断开 | 从库 `CHANGE REPLICATION SOURCE ... SOURCE_PASSWORD` |
| 口令过期锁账号 | `ALTER USER ... PASSWORD EXPIRE NEVER` 临时处理 |

## 9 注意事项

- 口令 ≥ 12 位、含大小写数字符号，存密码柜不存明文脚本。
- `GRANT OPTION` 仅 DBA 拥有。
- 每月审计一次，离职账号 24 小时内回收。

## 10 执行记录模板

| 日期 | 执行人 | 主机 | 操作 | 账号 | 权限 | 验证结果 | 异常 | 审批 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | 张三 | db-01 | 新建 | appuser@10.0.1.% | SELECT/INSERT/UPDATE/DELETE | 通过 | 无 | 李四 |

## 11 相关 SOP 链接

- OPS-DB-001 MySQL 日常巡检 SOP
- OPS-DB-002 MySQL 备份（全量 / Binlog）SOP
- OPS-DB-004 MySQL 主从切换 SOP
- OPS-SEC-003 账号口令管理与定期更换 SOP
