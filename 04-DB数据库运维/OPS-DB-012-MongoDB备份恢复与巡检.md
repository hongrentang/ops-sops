# OPS-DB-012 MongoDB 备份、恢复与巡检 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-DB-012 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 每日 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

每日核查 MongoDB 7.0/8.0 实例的可用性、复制、连接与慢查询，并完成 `mongodump` 全量备份与 `mongorestore` 恢复验证，保障数据可恢复。

## 2 适用范围

适用于 Rocky Linux 9 / Ubuntu 22.04 上的 MongoDB 7.0/8.0 单机与副本集（Replica Set），不含分片集群（Sharded Cluster）专项与 MySQL/Redis。

## 3 角色与职责

- **执行人（运维工程师）**：执行巡检、备份与恢复，记录结果。
- **审核人（运维主管）**：复核巡检记录，批准备份保留与参数变更。
- **DBA**：处理复制中断、慢查询优化与分片故障。

## 4 前置条件

- 账号：只读账号 `monitor`（`find`、`db.stats()`、`serverStatus`、`replSetGetStatus`），备份账号 `backupAdmin`。
- 工具：`mongosh` 2.x、`mongodump`/`mongorestore` 7.0+、`systemctl`、`df`、`free`。
- 备份：确认上一日 `mongodump` 备份成功，磁盘剩余 ≥ 20GB。
- 变更单：无；参数变更须另走 OPS-DB-014 / OPS-REL-001。
- 窗口：巡检工作日 09:00–09:30；备份每日 02:00（`--quiet`）。

## 5 操作步骤

### 步骤 1：确认服务与版本

```bash
systemctl status mongod --no-pager
mongosh --quiet --eval 'db.runCommand({ping:1})' --authenticationDatabase admin -u monitor -p 'MongoPass'
mongosh --quiet --eval 'db.version()' --authenticationDatabase admin -u monitor -p 'MongoPass'
```

- **预期结果**：`Active: active (running)`，`ping` 返回 `{ ok: 1 }`，版本为 `7.0.x` 或 `8.0.x`。

### 步骤 2：检查副本集状态

```bash
mongosh --quiet --eval 'rs.status().members.map(m=>({name:m.name,stateStr:m.stateStr,health:m.health}))' --authenticationDatabase admin -u monitor -p 'MongoPass'
mongosh --quiet --eval 'rs.conf().members.map(m=>({host:m.host,priority:m.priority}))' --authenticationDatabase admin -u monitor -p 'MongoPass'
```

- **预期结果**：恰有 1 个 `PRIMARY`，其余 `SECONDARY` 且 `health:1`；`optime` 延迟 ≤ 10 秒。

### 步骤 3：检查连接数与内存

```bash
mongosh --quiet --eval 'db.serverStatus().connections' --authenticationDatabase admin -u monitor -p 'MongoPass'
mongosh --quiet --eval 'db.serverStatus().mem' --authenticationDatabase admin -u monitor -p 'MongoPass'
free -h; df -h /var/lib/mongodb
```

- **预期结果**：`current` ≤ `maxPoolSize` 的 70%（默认 `maxConnections: 1000`，建议 ≤ 700）；`resident` ≤ 主机内存 70%；数据盘使用率 ≤ 80%。

### 步骤 4：检查慢查询与操作计数

```bash
mongosh --quiet --eval 'db.getMongo().setReadPref("primary"); db.adminCommand({getParameter:1, slowms:1})' --authenticationDatabase admin -u monitor -p 'MongoPass'
mongosh --quiet --eval 'db.serverStatus().opcounters' --authenticationDatabase admin -u monitor -p 'MongoPass'
mongosh --quiet --eval 'db.getSiblingDB("local").system.profile.find().sort({ts:-1}).limit(5).toArray()' --authenticationDatabase admin -u monitor -p 'MongoPass'
```

- **预期结果**：`slowms` ≤ 100；无单日慢查询增量 > 500 条；`opcounters` 24 小时增量与业务基线偏差 ≤ 20%。

### 步骤 5：检查数据库容量与索引

```bash
mongosh --quiet --eval 'db.getSiblingDB("admin").runCommand({listDatabases:1}).databases.map(d=>({name:d.name,sizeOnDiskMB:(d.sizeOnDisk/1048576).toFixed(1)}))' --authenticationDatabase admin -u monitor -p 'MongoPass'
mongosh --quiet --eval 'db.getSiblingDB("appdb").getCollectionInfos().map(c=>c.name)' --authenticationDatabase admin -u monitor -p 'MongoPass'
```

- **预期结果**：无单库 24 小时环比增长 > 20%；`appdb` 集合数与基线一致，无未建索引的热点集合。

### 步骤 6：执行全量备份

```bash
mongodump --uri="mongodb://backupAdmin:BackupPass@127.0.0.1:27017/?authSource=admin" --quiet --out=/backup/mongo/mongodump-$(date +%F)
ls -lh /backup/mongo/mongodump-$(date +%F) | head -5
find /backup/mongo -maxdepth 1 -name 'mongodump-*' -mtime +7 -exec rm -rf {} +
```

- **预期结果**：`mongodump` 返回码 0，输出目录大小 > 0；保留最近 7 天备份。

### 步骤 7：恢复演练（验证备份）

```bash
mongorestore --uri="mongodb://backupAdmin:BackupPass@127.0.0.1:27017/?authSource=admin" --drop --quiet /backup/mongo/mongodump-$(date +%F)   # 仅演练库执行
mongosh --quiet --eval 'db.getSiblingDB("appdb").getCollectionNames().length' --authenticationDatabase admin -u monitor -p 'MongoPass'
```

- **预期结果**：`mongorestore` 返回码 0；集合数与备份时一致，抽查 3 个文档存在。

### 步骤 8：检查错误日志与 WiredTiger 缓存

```bash
tail -n 100 /var/log/mongodb/mongod.log | grep -iE 'error|warning|fatal'
mongosh --quiet --eval 'db.serverStatus().wiredTiger.cache' --authenticationDatabase admin -u monitor -p 'MongoPass'
```

- **预期结果**：无 `FATAL`、`Corrupt`；WiredTiger 缓存 `used` ≤ `maximum` 的 80%。

## 6 验证方法

巡检 8 项全部有记录且阈值内；`mongodump` 与 `mongorestore` 均返回码 0；副本集恰 1 个 `PRIMARY`，延迟 ≤ 10 秒。

## 7 回滚/恢复方法

巡检为只读操作，无回滚。恢复回滚：保留恢复前集合副本，异常时用上一日 `mongodump` 目录重新 `mongorestore --drop`。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 无 `PRIMARY` | 检查多数派存活，`rs.status()` 后重启故障节点 |
| 连接 > 70% 上限 | 见 OPS-DB-013，评估连接池 |
| `mongodump` 失败 | 查磁盘 > 90%，见 OPS-SRV-004 |
| 慢查询 > 500/日 | 建索引或优化查询，见 OPS-DB-005 方法 |

## 9 注意事项

- 禁止用 root 巡检；备份用 `--quiet` 避免日志噪声。
- `mongorestore --drop` 会清空目标库，生产恢复须走 OPS-REL-001。
- 阈值：磁盘 > 80% 告警、> 90% 处理；连接 > 70% 上限告警。

## 10 执行记录模板

| 日期 | 执行人 | 主机/IP | 版本 | 连接/上限 | 慢查询增量 | 复制延迟(s) | 备份大小 | 结果 | 异常 | 审批 |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | 张三 | mongo-01/10.0.4.10 | 7.0.14 | 210/1000 | 120 | 3 | 2.1GB | 通过 | 无 | 李四 |

## 11 相关 SOP 链接

- OPS-DB-013 数据库连接数过高处理 SOP
- OPS-DB-014 数据库版本升级 SOP
- OPS-DB-002 MySQL 备份（全量 / Binlog）SOP
- OPS-BKP-003 数据库备份策略 SOP
