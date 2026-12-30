# OPS-DB-013 数据库连接数过高处理 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-DB-013 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

当 MySQL 8.0 / Redis 7 / MongoDB 连接数超过上限 70% 时，30 分钟内定位连接泄漏、长连接堆积与连接池配置，并扩容上限或回收空闲连接，避免拒绝新连接导致业务中断。

## 2 适用范围

适用于 MySQL 8.0、Redis 7.0/7.2、MongoDB 7.0/8.0（Rocky Linux 9 / Ubuntu 22.04），含连接池（HikariCP、Redis Lettuce、MongoDB Driver）场景。

## 3 角色与职责

- **执行人（运维工程师）**：执行连接定位、回收与扩容，记录结果。
- **审核人（运维主管）**：批准 `max_connections` / `maxclients` 调整与重启。
- **DBA / 应用负责人**：确认连接池配置与泄漏代码，配合修复。

## 4 前置条件

- 账号：MySQL `admin`（`PROCESS`、`KILL`）、Redis `admin`（`CLIENT`）、MongoDB `monitor`/`admin`。
- 工具：`mysql` 8.0、`redis-cli` 7.x、`mongosh` 2.x、`ss`、`free`。
- 备份：MySQL 变更前确认全量备份（见 OPS-DB-002）；Redis 确认 RDB（见 OPS-DB-010）。
- 变更单：`max_connections` / `maxclients` 调整须走 OPS-REL-001。
- 窗口：异常时立即执行；扩容在维护窗口（≤ 30 分钟）完成。

## 5 操作步骤

### 步骤 1：确认连接告警等级

```bash
mysql -uroot -p -e "SHOW STATUS LIKE 'Threads_connected'; SHOW VARIABLES LIKE 'max_connections';"
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO clients | grep -E 'connected_clients|maxclients'
mongosh --quiet --eval 'db.serverStatus().connections' --authenticationDatabase admin -u monitor -p 'MongoPass'
```

- **预期结果**：MySQL `Threads_connected` > `max_connections` 的 70% 告警、> 90% 立即处理；Redis `connected_clients` > `maxclients` 的 70%；MongoDB `current` > `maxConnections` 的 70%。

### 步骤 2：MySQL 定位长连接与来源 IP

```sql
SELECT user, host, COUNT(*) AS cnt FROM information_schema.processlist GROUP BY user, host ORDER BY cnt DESC LIMIT 10;
SELECT id, user, host, time, state, LEFT(info,80) AS sql FROM information_schema.processlist WHERE time > 300 ORDER BY time DESC LIMIT 10;
```

- **预期结果**：无单 IP 占比 > 50%；无 `time > 300` 秒的睡眠连接（> 5 个提示泄漏）。

### 步骤 3：Redis 定位客户端来源

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning CLIENT LIST | awk '{print $3}' | cut -d= -f2 | cut -d: -f1 | sort | uniq -c | sort -rn | head -10
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning CLIENT INFO
```

- **预期结果**：无单 IP 连接占比 > 50%；`blocked_clients` = 0。

### 步骤 4：MongoDB 定位当前连接

```bash
mongosh --quiet --eval 'db.serverStatus().connections' --authenticationDatabase admin -u monitor -p 'MongoPass'
mongosh --quiet --eval 'db.currentOp({active:true}).inprog.map(o=>({op:o.op,ns:o.ns,secs_running:o.secs_running}))' --authenticationDatabase admin -u monitor -p 'MongoPass'
```

- **预期结果**：`current` ≤ `maxConnections` 的 70%；无 `secs_running > 300` 的长操作。

### 步骤 5：回收空闲连接（MySQL）

```sql
SET GLOBAL wait_timeout = 28800;   -- 8 小时，动态调整
SET GLOBAL interactive_timeout = 28800;
-- 杀掉 > 1800 秒的 Sleep 连接（先确认业务）
SELECT CONCAT('KILL ', id, ';') FROM information_schema.processlist WHERE command='Sleep' AND time > 1800;
```

- **预期结果**：`wait_timeout` 为 28800；执行 KILL 后 `Threads_connected` 下降 ≥ 20%。

### 步骤 6：扩容 MySQL 上限

```sql
SET GLOBAL max_connections = 1000;
SHOW VARIABLES LIKE 'max_connections';
```

- **预期结果**：`max_connections` 为 1000（或原值 × 1.5）；同时评估 `innodb_buffer_pool_size` 与主机内存，`max_connections × 2MB` ≤ 主机内存的 20%。

### 步骤 7：扩容 Redis 上限

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning CONFIG SET maxclients 10000
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning CONFIG GET maxclients
```

- **预期结果**：`maxclients` 为 10000（或原值 × 1.5）；`connected_clients` 占比 ≤ 70%。

### 步骤 8：调整连接池并验证

```bash
# 应用侧：HikariCP maximumPoolSize 建议 = (核心数*2)+有效磁盘数，单实例 ≤ 200
ss -tn state established | wc -l
mysql -uroot -p -e "SHOW STATUS LIKE 'Aborted_connects';"
```

- **预期结果**：`Aborted_connects` 24 小时增量 < 100；`ss` 建立连接数与 DB 连接数偏差 ≤ 10%。

### 步骤 9：验证连接恢复并记录

```bash
mysql -uroot -p -e "SHOW STATUS LIKE 'Threads_connected';"
redis-cli -h 127.0.0.1 -p 6379 -a 'RedisPass' --no-auth-warning INFO clients | grep connected_clients
mongosh --quiet --eval 'db.serverStatus().connections.current' --authenticationDatabase admin -u monitor -p 'MongoPass'
```

- **预期结果**：三库连接占比均 ≤ 70%；持续 30 分钟无新增告警。

## 6 验证方法

三库连接占比均 ≤ 70%，`Aborted_connects` 增量 < 100/日；抽查 1 个业务接口响应 ≤ 200ms。

## 7 回滚/恢复方法

- MySQL：`SET GLOBAL max_connections = <原值>`；Redis：`CONFIG SET maxclients <原值>`，并同步修改配置文件。
- 连接池回滚：恢复应用配置并重启服务，`Threads_connected` 偏差 ≤ 10%。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| KILL 后仍 > 90% | 检查应用连接泄漏（未关闭连接），见应用负责人 |
| Redis `maxclients` 调整无效 | 检查 `ulimit -n` ≥ 65535，否则扩容后重启 |
| MongoDB 连接 > 90% | 调 `net.maxIncomingConnections`（默认 100000），重启验证 |

## 9 注意事项

- KILL 前确认业务，禁止杀主从复制与备份连接。
- 扩容上限须同步评估内存，禁止仅调 `max_connections`。
- 连接池 `maximumPoolSize` 单实例建议 ≤ 200，总连接 ≤ 上限的 80%。

## 10 执行记录模板

| 日期 | 执行人 | 数据库 | 主机/IP | 连接/上限 | 峰值% | 处置 | 耗时 | 结果 | 异常 | 审批 |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | 张三 | MySQL 8.0 | db-01/10.0.1.10 | 420/500 | 84% | 扩至 1000 | 20min | 通过 | 无 | 李四 |

## 11 相关 SOP 链接

- OPS-DB-001 MySQL 日常巡检 SOP
- OPS-DB-009 Redis 日常巡检 SOP
- OPS-DB-012 MongoDB 备份、恢复与巡检 SOP
- OPS-DB-005 MySQL 慢查询排查与优化 SOP
