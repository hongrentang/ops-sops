# OPS-BKP-006 灾难恢复（DR）切换 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-BKP-006 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 演练/灾难时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

本 SOP 用于在主数据中心发生火灾、断电、网络中断、MySQL 8.0 主库损坏等灾难事件时，将生产服务切换至异地灾备中心。
目标恢复点目标（RPO）≤15 分钟，恢复时间目标（RTO）≤60 分钟，保障业务连续性。
本 SOP 同时适用于每季度一次的 DR 演练与真实灾难切换，演练须在业务低峰期执行并全程留痕。

## 2 适用范围

适用于 Rocky 9 与 Ubuntu 22.04 服务器集群，含 MySQL 8.0 主从复制、Redis 7 主从/Cluster、Docker 容器与 Kubernetes 1.29 集群。
适用于异地备中心：同城备与异地备两套环境，含 Prometheus 与 Grafana 监控告警体系。
不适用于单机故障的日常重启（见 OPS-BKP-001）与单库误删除恢复（见 OPS-DB-014 等数据库类 SOP）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行切换命令、记录计时、维护切换日志 |
| 运维主管 | 宣布灾难等级、批准切换与回切、评审演练报告 |
| DBA | 提升 MySQL 备库为主库、校验 binlog 断点与数据一致性 |
| 网络工程师 | 切换 DNS、VIP 与防火墙策略，验证链路延迟 ≤50 ms |
| 应用负责人 | 确认应用连通性、发布回滚与业务验收 |

## 4 前置条件

- 异地备库已完成最近一次全量备份，备份时间距今 ≤24 小时，校验和 `sha256sum` 一致。
- MySQL 备库复制延迟 `Seconds_Behind_Master ≤10` 秒，Redis 备库 `slave-lag ≤5` 秒。
- 备中心 Kubernetes 1.29 集群节点 Ready 率 100%，关键 Pod 副本数与生产一致。
- Prometheus 目标 `up=1`，Grafana 关键面板可访问，告警通道（邮件/电话）测试成功。
- 已准备切换检查清单、回切方案与联系人电话表，演练需运维主管书面批准。

## 5 操作步骤

### 步骤 1：宣布灾难并冻结写入

操作：运维主管电话+群公告宣布 P0 灾难，记录灾难开始时间 T0，应用负责人冻结生产写入 5 分钟。
预期结果：所有写入暂停，切换计时启动，T0 精确到分钟并写入执行记录。

### 步骤 2：确认主中心不可用

命令（Rocky 9 / Ubuntu 22.04）：`ping -c 4 <主中心IP>`；`mysql -h <主库IP> -e "SELECT 1;"`
预期结果：主中心连续 3 次探测失败或 MySQL 连接超时 ≥30 秒，确认主库不可用。

### 步骤 3：停止主库写入与复制残留

命令：`mysql -e "STOP SLAVE; RESET SLAVE ALL;"`（备库执行前先确认主库已停）
预期结果：备库复制线程停止，`Slave_IO_Running` 与 `Slave_SQL_Running` 均为 `No`。

### 步骤 4：提升 MySQL 备库为主库

命令：`mysql -e "CHANGE REPLICATION SOURCE TO SOURCE_HOST=''; STOP REPLICA; RESET REPLICA ALL; SHOW REPLICA STATUS\\G"`；按 OPS-DB 类 SOP 重配 `server_id` 唯一。
预期结果：备库提升成功，`Read_only=OFF`，可执行 `INSERT` 测试并在 10 秒内提交。

### 步骤 5：提升 Redis 备库为主库

命令：`redis-cli -h <备库IP> REPLICAOF NO ONE`；`redis-cli INFO replication`
预期结果：`role:master`，`connected_slaves` 数量与设计一致，PING 返回 `PONG`。

### 步骤 6：切换 Kubernetes 与 Docker 服务

命令：`kubectl config use-context <备中心context>`；`kubectl get nodes`；`kubectl rollout status deploy/<关键服务> -n <命名空间>`
预期结果：节点 Ready 率 100%，关键 Deployment 可用副本数 ≥期望副本数，Pod 重启次数 ≤1 次/服务。

### 步骤 7：切换 DNS 与 VIP

命令：`dig <域名>`；`ip addr show`；`curl -s -o /dev/null -w "%{http_code}" https://<域名>/health`
预期结果：DNS 解析指向备中心 IP，TTL ≤300 秒生效，健康检查返回 HTTP 200，响应时间 ≤2 秒。

### 步骤 8：恢复应用写入并验证数据

命令：`mysql -e "SELECT COUNT(*) FROM <核心表>;"`；`redis-cli DBSIZE`；`curl https://<域名>/api/health`
预期结果：核心表行数与切换前快照偏差 ≤RPO 15 分钟内增量，Redis 键数偏差 ≤5%，API 返回 `status=ok`。

### 步骤 9：监控与告警切换

命令：`curl -s http://<PrometheusIP>:9090/-/ready`；Grafana 面板检查 MySQL/Redis/Kubernetes 面板数据刷新 ≤1 分钟。
预期结果：Prometheus `up=1`，关键指标无 `NoData` 超过 5 分钟，告警已恢复至备中心视角。

### 步骤 10：业务验收与切换关闭

操作：应用负责人执行冒烟用例 ≥20 条，运维主管签署切换完成单。
预期结果：用例通过率 100%，总耗时 ≤60 分钟（RTO 达标），切换记录归档至 `08-BKP备份与灾备/记录/`。

## 6 验证方法

- MySQL：执行 `SHOW REPLICA STATUS`，确认新主库 `Read_only=OFF`，随机抽查 5 个核心表行数与备库快照一致。
- Redis：`redis-cli INFO replication` 确认 `role:master`，执行 `SET dr:test ok` 与 `GET dr:test` 往返 ≤100 ms。
- Kubernetes：`kubectl get pods -A` 确认关键命名空间无 `CrashLoopBackOff`，可用副本率 100%。
- 业务：Grafana 查看 QPS、错误率 ≤0.1%、P95 延迟 ≤500 ms，持续观察 30 分钟无异常。

## 7 回滚/恢复方法

- 若切换后 30 分钟内发现备库数据错误（行数偏差 >5%），立即按步骤 3–7 反向操作，回切主中心。
- 若主中心在 24 小时内恢复且数据完好，运维主管批准后按本 SOP 逆序回切，MySQL 备库重新 `START REPLICA` 并追平延迟 ≤10 秒。
- 回切后保留备中心只读状态 24 小时，观察 Prometheus 复制延迟与 Grafana 面板无 `NoData` 后方可关闭。

## 8 异常处理

| 异常 | 处理方法 |
|---|---|
| 备库复制延迟 >60 秒 | 先追平 binlog，`Seconds_Behind_Master ≤10` 后再提升 |
| DNS 未生效 | 降低 TTL 至 60 秒并等待 5 分钟，仍未生效则改用 VIP 切换 |
| Pod 启动失败 | `kubectl logs <pod> --previous` 排查，必要时 `kubectl rollout undo deploy/<服务>` |
| Redis 数据丢失 >5% | 从最近 RDB/AOF 快照恢复，校验 `dbsize` 后再恢复写入 |

## 9 注意事项

- 切换期间禁止同时修改主、备两端数据，避免脑裂导致数据分叉。
- 演练须提前 3 天通知业务方，演练后 24 小时内输出报告并归档。
- 所有密码、VIP、域名信息存放于密码库，禁止在群聊明文传播。
- 切换计时 T0 至业务验收全程由专人记录，禁止边操作边改记录。

## 10 执行记录模板

| 字段 | 内容 |
|---|---|
| 执行日期 |  |
| 执行类型 | 演练 / 真实灾难 |
| 灾难开始时间 T0 |  |
| 切换完成时间 |  |
| 总耗时（分钟） |  |
| RPO 实际（分钟） |  |
| 执行人 |  |
| 审核人 |  |
| 结果 | 通过 / 不通过 |

## 11 相关 SOP 链接

- [OPS-BKP-007 异地备份](OPS-BKP-007-异地备份.md)
- [OPS-BKP-008 备份介质与保留周期管理](OPS-BKP-008-备份介质与保留周期管理.md)
- OPS-BKP-001 数据库全量备份
- OPS-DB-014 数据库数据恢复（归档于 04-DB数据库运维）
- OPS-K8S-001 Kubernetes 集群扩缩容与维护
