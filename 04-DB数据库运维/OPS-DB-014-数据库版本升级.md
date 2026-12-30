# OPS-DB-014 数据库版本升级 SOP

| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-DB-014 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

本规程规范 MySQL 8.0 / Redis 7 等数据库版本升级的评估、备份、预升级、正式升级、验证与回滚流程，确保升级后数据完整率 100%、主从延迟不超过 1 秒、业务恢复时长不超过 60 分钟。

升级须先在预生产环境验证 7 天，生产升级窗口预留 120 分钟，升级失败自动回滚至升级前版本。

## 2 适用范围

适用于 MySQL 8.0.x 小版本升级（如 8.0.32 → 8.0.36）与 Redis 7.0.x → 7.2.x 升级，运行于 Rocky Linux 9 / Ubuntu 22.04，部署于 Docker / Kubernetes 1.29。

适用于主从复制架构（主库 1 台、从库不少于 1 台）、Prometheus / Grafana 监控的数据库实例。

不适用于数据库迁移至新集群（见 OPS-DB-015）、端口开放（见 OPS-NET-009）与 CDN 配置（见 OPS-NET-010）。

## 3 角色与职责

| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 执行预升级、备份、升级、验证与回滚操作 |
| 运维主管 | 审批升级计划，批准生产窗口与回滚决策 |
| DBA | 评估兼容性，审核 SQL 变更与慢查询影响 |
| 业务负责人 | 确认升级窗口，验收业务读写恢复情况 |

执行人须持有数据库管理员账号，账号口令不少于 12 位，升级权限包含重启服务与恢复备份。

## 4 前置条件

1. 已确认目标版本官方发布说明，兼容性检查报告更新时间不超过 7 天。
2. 运维跳板机 Rocky 9 / Ubuntu 22.04 已安装 `mysql` 客户端、`redis-cli`、`percona-xtrabackup`、`docker` 或 `kubectl`。
3. 已确认磁盘可用空间不低于 50 GB，备份目录 `/data/dbbackup/` 权限为 750，备份保留 90 天。
4. 已确认 Prometheus / Grafana 面板正常，`mysql_up`、`redis_up` 指标为 1，主从延迟 `Seconds_Behind_Master` 小于 1 秒。
5. 已确认业务高峰已过，升级窗口时长预留 120 分钟，业务负责人已书面确认窗口。

## 5 操作步骤

**步骤 1：评估兼容性与风险清单。**

```bash
mysql -uroot -p -e "SELECT VERSION(); SHOW VARIABLES LIKE 'version%';"
redis-cli INFO server | grep redis_version
```

预期结果：当前版本已记录，目标版本兼容性清单条目数不少于 5 条，风险项均有应对措施。

**步骤 2：预生产环境预升级验证。**

在预生产执行相同升级，验证时长 7 天，期间 `mysql_up` 连续 7 天为 1，慢查询占比不超过 5%。

预期结果：预生产业务读写正常，主从延迟小于 1 秒，验证报告已提交运维主管。

**步骤 3：全量备份生产数据。**

```bash
# MySQL 8.0 物理备份
xtrabackup --backup --target-dir=/data/dbbackup/mysql-20261230 --user=root --password=***
# Redis RDB 备份
redis-cli BGSAVE
cp /var/lib/redis/dump.rdb /data/dbbackup/redis-20261230.rdb
```

预期结果：MySQL 备份目录大小不低于 1 GB，`xtrabackup --prepare` 成功；Redis RDB 文件大小与当前一致，`Last Save` 时间在 5 分钟内。

**步骤 4：计算备份校验值并异地归档。**

```bash
sha256sum /data/dbbackup/mysql-20261230/* > /data/dbbackup/mysql-20261230.sha256
rsync -avz /data/dbbackup/ backup@172.16.10.20:/archive/dbbackup/
```

预期结果：SHA256 长度 64 位，异地传输返回码 0，传输时长不超过 30 分钟。

**步骤 5：停止写入并确认主从同步。**

```bash
mysql -uroot -p -e "SHOW SLAVE STATUS\G" | grep Seconds_Behind_Master
# 业务侧暂停写入，等待延迟归零
```

预期结果：`Seconds_Behind_Master` 为 0，业务写入暂停时长不超过 10 分钟，读流量可继续。

**步骤 6：升级主库（MySQL 8.0 / Redis 7）。**

```bash
# Rocky 9 / Ubuntu 22.04：安装新版本包
dnf install -y mysql-community-server-8.0.36   # 或 apt install mysql-server=8.0.36
systemctl restart mysqld
# Docker 示例
docker pull mysql:8.0.36 && docker compose up -d mysql
```

预期结果：服务重启成功，`SELECT VERSION()` 返回目标版本，重启时长不超过 10 分钟。

**步骤 7：升级从库并重建复制。**

```bash
mysql -uroot -p -e "STOP SLAVE; CHANGE MASTER TO MASTER_HOST='<主库IP>', MASTER_PORT=3306; START SLAVE;"
```

预期结果：从库 `Slave_IO_Running` 与 `Slave_SQL_Running` 均为 `Yes`，延迟小于 1 秒，复制线程存活率 100%。

**步骤 8：验证数据完整性与性能。**

```bash
mysql -uroot -p -e "SELECT COUNT(*) FROM information_schema.TABLES;"
redis-cli INFO keyspace
```

预期结果：表数量与升级前一致（偏差 0），Redis Key 数偏差不超过 1%，`mysql_up` 与 `redis_up` 均为 1。

**步骤 9：业务验收与流量恢复。**

业务负责人执行读写测试，订单写入成功率 100%，查询 P99 延迟不超过 200 ms，恢复时长目标不超过 60 分钟。

预期结果：业务验收单签字，Grafana 面板 `mysql_qps` 恢复至基线 95% 以上，告警条目 0 条。

**步骤 10：归档升级记录并清理旧版本。**

升级后保留旧版本包 30 天，执行记录归档至 `/data/dbbackup/upgrade-20261230.log`，旧备份保留 90 天。

预期结果：记录完整，旧版本包存放于 `/data/dbbackup/old-8.0.32/`，磁盘可用空间不低于 30 GB。

## 6 验证方法

1. `SELECT VERSION()` 与 `redis-cli INFO server` 返回目标版本，偏差 0。
2. 主从延迟 `Seconds_Behind_Master` 小于 1 秒，连续 10 分钟采样无超限。
3. 表数量与 Key 数与升级前一致，偏差 0 / 不超过 1%。
4. Grafana 面板 `mysql_up`、`redis_up` 连续 10 分钟为 1，无告警。
5. 业务读写测试成功率 100%，P99 延迟不超过 200 ms。

## 7 回滚/恢复方法

1. 停止写入，记录当前版本与数据量快照。
2. 停止服务：`systemctl stop mysqld` 或 `docker compose stop mysql`。
3. 恢复备份：`xtrabackup --prepare --target-dir=/data/dbbackup/mysql-20261230`，再 `xtrabackup --copy-back` 并重启服务。
4. Redis 回滚：停止服务，恢复 `/data/dbbackup/redis-20261230.rdb` 至 `/var/lib/redis/dump.rdb`，重启服务。
5. 重新建立主从复制，验证延迟小于 1 秒，回滚时长目标不超过 60 分钟。

## 8 异常处理

| 异常现象 | 处理方法 | 阈值/时限 |
| --- | --- | --- |
| 升级后服务无法启动 | 查看 `journalctl -u mysqld`，回滚至旧版本包 | 15 分钟内 |
| 主从延迟超过 5 秒 | 检查主库写入量，降低写入并等待追平 | 30 分钟内 |
| 数据表数量不一致 | 对比 `information_schema`，恢复缺失表备份 | 30 分钟内 |
| Redis Key 丢失超过 1% | 恢复 RDB 备份并重放 AOF | 30 分钟内 |
| 业务 P99 超过 500 ms | 检查慢查询，`EXPLAIN` 优化后复测 | 20 分钟内 |

## 9 注意事项

1. 升级前必须全量备份并异地归档，备份校验通过后方可升级。
2. 禁止跨大版本直接升级（如 8.0 → 9.0），须分步验证。
3. 升级窗口外禁止重启数据库，紧急升级须在 4 小时内补工单。
4. 升级后 24 小时内保留回滚点，禁止删除旧版本包与备份。
5. Redis 升级前确认 `save` 参数与持久化方式，RDB 与 AOF 至少保留 1 种。

## 10 执行记录模板

| 日期 | 实例名称 | 升级前版本 | 升级后版本 | 备份大小 | 升级时长 | 执行人 | 审核人 | 结果 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 | mysql-prod-01 | 8.0.32 | 8.0.36 | 12 GB | 45 分钟 | 张三 | 李四 | 成功 |

## 11 相关 SOP 链接

- [OPS-NET-008 交换机/路由器配置备份与恢复](../02-NET网络运维/OPS-NET-008-交换机路由器配置备份与恢复.md)
- [OPS-NET-009 端口与服务开放申请](../02-NET网络运维/OPS-NET-009-端口与服务开放申请.md)
- [OPS-NET-010 CDN 配置与缓存刷新](../02-NET网络运维/OPS-NET-010-CDN配置与缓存刷新.md)
- [OPS-DB-001 MySQL 主从复制配置](OPS-DB-001-MySQL主从复制配置.md)
- [OPS-BKP-005 数据备份与灾备演练](../08-BKP备份与灾备/OPS-BKP-005-数据备份与灾备演练.md)
