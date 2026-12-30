# OPS-BKP-005 备份恢复演练 SOP

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-BKP-005 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每季度 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 存放目录 | 08-BKP备份与灾备 |

## 1 目的

本 SOP 用于每季度验证生产数据备份集的可恢复性，量化恢复时间（RTO）与恢复点（RPO），确保灾难时可在约定时间内恢复服务。

演练完成后应达到以下量化目标：

- 全量恢复 RTO ≤ 60 分钟，RPO ≤ 15 分钟。
- MySQL 8.0、Redis 7 恢复后数据行数与校验和与备份时一致，误差为 0。
- Docker 容器与 Kubernetes 1.29 工作负载恢复后可用率 100%，Pod Ready 占比 ≥ 99%。
- 演练报告在 3 个工作日内完成并由运维主管签核。

## 2 适用范围

- 适用操作系统：Rocky Linux 9、Ubuntu 22.04 的物理机与虚拟机。
- 适用数据库与中间件：MySQL 8.0（InnoDB）、Redis 7（RDB + AOF）。
- 适用容器平台：Docker 24.x、Kubernetes 1.29（Deployment、StatefulSet、PVC）。
- 适用备份类型：MySQL 全量 + Binlog、Redis RDB/AOF 快照、Docker Volume 归档、Kubernetes VolumeSnapshot / etcd 快照。
- 演练仅在隔离恢复环境执行，禁止直接恢复到生产实例覆盖现网数据。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行备份选取、恢复操作、计时与记录 |
| 运维主管 | 批准演练窗口、审核报告、签核 RTO/RPO 结论 |
| DBA | 负责 MySQL 8.0 备份与恢复校验、Binlog 续接 |
| 应用负责人 | 负责 Redis 7 与业务接口恢复验证 |
| 值班工程师 | 演练期间值守、记录切换与回滚时间 |

## 4 前置条件

- 已选定演练窗口（建议周六 09:00–12:00），并提前 3 天通知全员，生产变更冻结。
- 隔离恢复环境已就绪：Rocky 9 或 Ubuntu 22.04 主机、独立 MySQL 8.0、Redis 7、Docker 与 Kubernetes 1.29 集群（namespace：`dr-drill`）。
- 备份集完整且校验通过：MySQL 备份时间 ≤ 24 小时、Redis 快照 ≤ 15 分钟，`sha256sum -c` 校验通过。
- 准备好 `mysqldump` / `mysqlbinlog`、XtraBackup（如使用）、`redis-cli`、`docker`、`kubectl`、`velero` 或 `restic` 客户端。
- 准备好计时表，字段含：开始时间、各阶段耗时、RTO、RPO、校验结果。
- 生产数据已做只读快照标记，演练不得修改生产主库。

## 5 操作步骤

### 步骤 1：冻结生产并选取备份集

- 操作：通知值班冻结生产变更，执行 `ls -lh /backup/mysql/$(date +%Y%m%d)` 与 `redis-cli --rdb /backup/redis/dump.rdb`（只读核对时间戳）。
- 预期结果：备份集时间在演练窗口前 ≤ 24 小时（MySQL）与 ≤ 15 分钟（Redis）；`sha256sum -c *.sha256` 全部 `OK`。

### 步骤 2：准备隔离恢复环境

- 操作：执行 `kubectl create namespace dr-drill`、`docker volume create dr-drill-data`，并在恢复主机安装 MySQL 8.0 与 Redis 7，执行 `mysql --version; redis-server --version`。
- 预期结果：恢复主机系统为 Rocky 9 或 Ubuntu 22.04；MySQL 8.0.x 与 Redis 7.x 版本确认；`dr-drill` 命名空间就绪。

### 步骤 3：恢复 MySQL 8.0 全量数据

- 操作：执行 `mysql -uroot -p < /backup/mysql/full.sql` 或 `xtrabackup --prepare --target-dir=/backup/mysql/xtra` 后 `xtrabackup --copy-back --target-dir=/backup/mysql/xtra` 并启动 mysqld。
- 预期结果：全量恢复耗时 ≤ 30 分钟；`mysql -e "SHOW DATABASES;"` 与生产库名一致；`SELECT COUNT(*) FROM <核心表>` 与备份时记录误差为 0。

### 步骤 4：续接 Binlog 并恢复增量

- 操作：执行 `mysqlbinlog --start-datetime="<备份后>" --stop-datetime="<演练开始>" /backup/mysql/binlog.* | mysql -uroot -p`。
- 预期结果：增量续接耗时 ≤ 10 分钟；`SHOW BINARY LOGS` 可见最新 Binlog；抽查 3 条变更记录与生产一致。

### 步骤 5：恢复 Redis 7 数据

- 操作：将 RDB 快照放入 `/var/lib/redis/dump.rdb`，执行 `redis-cli --rdb` 或重启 `systemctl restart redis`；如用 AOF，执行 `redis-cli --aof` 校验后恢复。
- 预期结果：恢复耗时 ≤ 5 分钟；`redis-cli INFO keyspace` 与备份时 `DBSIZE` 误差为 0；`redis-cli PING` 返回 `PONG`。

### 步骤 6：恢复 Docker 容器与 Volume

- 操作：执行 `docker run -d --name dr-app -v dr-drill-data:/data <镜像>:<tag>`，并将 Volume 归档解压到挂载点。
- 预期结果：容器状态为 `Up`；`docker exec dr-app ls -lh /data` 文件数与归档清单一致；应用健康检查接口返回 200。

### 步骤 7：恢复 Kubernetes 1.29 工作负载

- 操作：执行 `kubectl apply -f /backup/k8s/dr-drill.yaml -n dr-drill`，并执行 `velero restore create --from-backup <backup-name>`（如使用 Velero）。
- 预期结果：Deployment/StatefulSet Pod 全部 `Running` 且 `Ready` 占比 ≥ 99%；PVC 绑定成功，`kubectl get pvc -n dr-drill` 状态均为 `Bound`。

### 步骤 8：数据与业务校验

- 操作：执行 MySQL 核心表行数与 `CHECKSUM TABLE`、Redis `DBSIZE` 与抽查 Key、接口冒烟测试（登录、列表、写操作各 1 次）。
- 预期结果：校验和误差为 0；接口响应时间 ≤ 2 秒；写操作后数据可读回，业务负责人签字确认。

### 步骤 9：计算 RTO/RPO 并清理演练环境

- 操作：汇总计时表计算 RTO 与 RPO；执行 `kubectl delete namespace dr-drill`、`docker rm -f dr-app; docker volume rm dr-drill-data`。
- 预期结果：RTO ≤ 60 分钟且 RPO ≤ 15 分钟；演练环境残留资源为 0；报告与执行记录在 3 个工作日内提交审核。

## 6 验证方法

- MySQL：`SELECT COUNT(*)` 与备份清单逐表对比，误差为 0；`CHECKSUM TABLE` 与备份时一致。
- Redis：`redis-cli DBSIZE` 与备份时一致；抽查 10 个 Key 的值与类型正确。
- Kubernetes：`kubectl get pods -n dr-drill -o json | grep -c '"ready": true'` 占比 ≥ 99%。
- Docker：`docker ps` 显示容器 `Up`，健康检查接口连续 3 次返回 200。
- 计时复核：RTO 与 RPO 由运维主管复核，超标项须写整改计划与期限。

## 7 回滚/恢复方法

- MySQL 回滚：停止演练实例 `systemctl stop mysql`，删除演练数据目录后重新执行步骤 3；生产主库全程未动，无需回滚。
- Redis 回滚：`systemctl stop redis`，恢复演练前 `dump.rdb` 备份文件后重启。
- Kubernetes 回滚：`kubectl delete namespace dr-drill`，从 Velero 备份重新恢复。
- Docker 回滚：`docker rm -f dr-app` 并删除演练 Volume，重新执行步骤 6。
- 回滚后重新执行步骤 8 校验，误差为 0 方可判定恢复成功。

## 8 异常处理

- 恢复超时：单阶段超 30 分钟立即记录，排查磁盘 `df -h`、I/O `iostat -x 1 3` 与备份集完整性。
- 行数误差不为 0：先查 Binlog 续接起止时间，再查核心表 `SELECT COUNT(*)` 与备份清单，必要时重做步骤 3–4。
- Pod Pending：检查 PVC `Bound` 状态与节点 `kubectl get nodes`，必要时扩容节点。
- 演练污染生产：立即停止演练，确认生产主库 `SHOW SLAVE STATUS` 正常，汇报运维主管。

## 9 注意事项

- 演练只在隔离环境执行，恢复前须再次确认目标实例不是生产主库。
- 备份集、密码与 Token 不得外发，执行记录中仅写路径与校验结果。
- 计时从开始恢复第一步起算，含等待时间，不得事后修改。
- 每季度固定执行一次，P0 级别，超标项须在下季度前整改闭环。
- 演练报告须含 RTO/RPO 实测值、校验证据与遗留问题清单。

## 10 执行记录模板

| 日期 | 执行人 | 备份集时间 | MySQL 恢复耗时 | Redis 恢复耗时 | K8s/Docker 耗时 | RTO（分钟） | RPO（分钟） | 校验结果 | 审核人 |
|---|---|---|---|---|---|---|---|---|---|
| 2026-12-30 |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- [OPS-BKP-001 MySQL 备份 SOP](OPS-BKP-001-MySQL备份.md)
- [OPS-BKP-002 Redis 备份 SOP](OPS-BKP-002-Redis备份.md)
- [OPS-BKP-003 Kubernetes 备份 SOP](OPS-BKP-003-Kubernetes备份.md)
- [OPS-BKP-004 灾备切换 SOP](OPS-BKP-004-灾备切换.md)
- [OPS-MON-010 监控盲区排查 SOP](../07-MON监控告警与巡检/OPS-MON-010-监控盲区排查.md)
