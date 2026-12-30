# OPS-MID-008 中间件版本升级 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-MID-008 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

规范中间件（MySQL、Redis、Elasticsearch、Docker、Kubernetes 等）版本升级流程，保障升级后服务可用性 ≥ 99.9% 且回滚时间 ≤ 30 分钟。
通过备份、灰度、验证三重保障，避免因版本不兼容导致数据丢失或服务中断。
本 SOP 适用于 Rocky 9 与 Ubuntu 22.04 上的中间件小版本与大版本升级，覆盖 MySQL 8.0、Redis 7、Elasticsearch 8.x、Docker 24+、Kubernetes 1.29。

## 2 适用范围

- 适用系统：Rocky 9、Ubuntu 22.04，中间件版本 MySQL 8.0.x、Redis 7.x、Elasticsearch 8.x、Docker 24+、Kubernetes 1.29。
- 适用服务：MySQL 主从集群、Redis 单机/哨兵/集群、Elasticsearch 集群、Docker 宿主机、Kubernetes 控制平面与工作节点。
- 适用场景：按需小版本升级（如 8.0.35 → 8.0.36）、大版本升级（如 Redis 6 → 7）、安全补丁升级、Kubernetes 1.28 → 1.29。
- 不适用场景：中间件首次安装部署、架构改造（如 MySQL 单机改主从）、应用代码升级（见应用发布 SOP）。
- 升级范围：单节点先行验证 → 灰度 1 台 → 全量推广，升级窗口建议 2 小时，P1 事件需运维主管审批。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行备份、升级、验证与回滚操作，记录升级全过程 |
| 运维主管 | 审批升级计划与回滚决策，审核升级后验证结果 |
| DBA / 中间件负责人 | 确认版本兼容性、SQL/协议兼容性与数据完整性 |
| 应用负责人 | 确认应用连接驱动版本兼容（如 MySQL Connector/J、Redis client） |

## 4 前置条件

- 已获得目标服务器 SSH 权限（root 或 sudo），并确认可访问中间件管理端口（MySQL 3306、Redis 6379、ES 9200、K8s 6443）。
- 已确认当前版本：`mysql --version`、`redis-server --version`、`curl -s http://localhost:9200`、`docker --version`、`kubectl version`。
- 已准备升级包并校验 MD5/SHA256，升级包存放于 `/opt/packages/`，大小与官网一致。
- 已完成全量备份并验证可恢复：MySQL `mysqldump` / `xtrabackup`，Redis `BGSAVE`，ES 快照，K8s etcd 快照。
- 已通知应用负责人与 DBA 升级窗口（建议凌晨 02:00–04:00），并冻结发布 2 小时。
- 已确认磁盘空间充足：`df -h` 可用空间 ≥ 升级包大小 × 3，内存可用 ≥ 4 GB。

## 5 操作步骤

### 步骤 1：确认版本与兼容性

- 操作：执行 `mysql --version`、`redis-server --version`、`docker --version`、`kubectl version --output=yaml` 并对照官方兼容矩阵。
- 预期结果：当前版本与目标版本差距 ≤ 1 个大版本，应用驱动版本兼容，确认无 `DEPRECATED` 功能影响。

### 步骤 2：全量备份并验证

- 操作：MySQL 执行 `xtrabackup --backup --target-dir=/backup/$(date +%F)`；Redis 执行 `redis-cli BGSAVE`；ES 执行 `POST /_snapshot/<repo>/<snap>?wait_for_completion=true`。
- 预期结果：备份文件大小 ≥ 原数据量 × 0.8，备份校验通过（如 `xtrabackup --prepare` 成功），备份耗时记录在案。

### 步骤 3：灰度升级单节点（先行验证）

- 操作：在灰度节点执行升级，如 MySQL：`yum install -y mysql-community-server-8.0.36` 或 `apt install -y mysql-server=8.0.36`；Redis：`yum install -y redis-7.2`。
- 预期结果：安装成功无报错，服务状态为 `active (running)`，版本命令输出目标版本，启动耗时 ≤ 120 秒。

### 步骤 4：验证灰度节点功能

- 操作：MySQL 执行 `SELECT VERSION(); SHOW SLAVE STATUS\G`；Redis 执行 `redis-cli INFO server | grep redis_version`；ES 执行 `curl -s http://localhost:9200/_cluster/health?pretty`。
- 预期结果：版本正确，主从复制 `Slave_IO_Running: Yes`，Redis `PING` 返回 `PONG`，ES 状态为 `green`，响应时间 ≤ 500 ms。

### 步骤 5：全量升级其余节点

- 操作：按顺序升级从库 → 主库（或 Redis 从节点 → 主节点），每台升级后等待 5 分钟观察日志与连接数。
- 预期结果：每台节点升级后服务正常，复制延迟 ≤ 1 秒，连接数恢复至基线（±10%），无 ERROR 日志新增。

### 步骤 6：Kubernetes 升级控制平面

- 操作：执行 `kubeadm upgrade plan` 确认目标版本 1.29，然后 `kubeadm upgrade apply v1.29.x`，再升级 `kubelet` 与 `kubectl`。
- 预期结果：`kubectl get nodes` 全部状态为 `Ready`，API Server 健康检查返回 200，Pod 数量与升级前一致。

### 步骤 7：验证应用连通性与性能

- 操作：执行应用健康检查 `curl -s http://localhost:8080/health`，并在 Grafana 中查看 CPU、内存、QPS 曲线。
- 预期结果：健康检查返回 `200`，QPS 恢复至基线 ±10%，CPU ≤ 80%、内存可用 ≥ 2 GB，持续 30 分钟无异常。

### 步骤 8：验证数据完整性

- 操作：MySQL 执行 `SELECT COUNT(*) FROM <核心表>` 与升级前对比；Redis 执行 `DBSIZE` 对比；ES 执行 `GET _cat/indices?h=index,docs.count` 对比。
- 预期结果：数据量差异 ≤ 0.1%，核心表行数与升级前一致，ES 文档数差异 ≤ 100 条。

### 步骤 9：清理旧版本并记录

- 操作：执行 `yum remove -y <旧包>` 或 `apt autoremove -y`，保留备份 7 天，并将升级结果填入第 10 节模板。
- 预期结果：旧版本包已清理，磁盘占用恢复至升级前 ±5%，备份文件保留完整，记录归档至运维台账。

### 步骤 10：升级后观察与复盘

- 操作：升级后 24 小时内每日执行健康检查，填写观察记录；若发现异常，按步骤 7 回滚方法处理。
- 预期结果：24 小时内无 P1/P0 告警，服务可用性 ≥ 99.9%，复盘结论经运维主管签字确认。

## 6 验证方法

- 重新执行版本命令（`mysql --version`、`redis-server --version` 等），确认全部节点为目标版本。
- 执行 `systemctl status <service>`，确认所有服务状态为 `active (running)` 且运行时间 ≥ 30 分钟。
- 在 Grafana 中查看升级后 1 小时指标曲线，确认 CPU、内存、QPS、复制延迟均在基线 ±10% 内。
- 由 DBA 与应用负责人复核数据完整性与接口连通性，确认无误后关闭升级工单。

## 7 回滚/恢复方法

- MySQL 回滚：停止服务 `systemctl stop mysqld`，恢复备份 `xtrabackup --prepare --target-dir=/backup/<date>` 后 `xtrabackup --copy-back`，再 `systemctl start mysqld`。
- Redis 回滚：`systemctl stop redis`，恢复 `dump.rdb` 备份文件后 `systemctl start redis`，执行 `redis-cli PING` 确认 `PONG`。
- Elasticsearch 回滚：恢复快照 `POST /_snapshot/<repo>/<snap>/_restore?wait_for_completion=true`，确认集群状态为 green。
- Kubernetes 回滚：`kubeadm upgrade` 无原生回滚，需按官方流程降级 `kubelet` 并恢复 etcd 快照，`kubectl get nodes` 全部 Ready 后再恢复流量。
- Docker 回滚：卸载新版 `yum remove docker-ce` 后安装旧版包，`docker --version` 确认后重启 `systemctl restart docker`。

## 8 异常处理

| 异常现象 | 处理方法 |
|---|---|
| 升级后服务启动失败 | 查看 `journalctl -u <service>`，按日志修复配置或回滚至旧版本 |
| 主从复制延迟 >10 秒 | 检查 `SHOW SLAVE STATUS`，必要时重置主从并重新全量同步 |
| Redis 升级后连接失败 | 检查 `redis-cli INFO` 与客户端版本，升级客户端驱动后重试 |
| ES 集群状态为 red | 执行 `POST /_cluster/reroute?retry_failed=true`，必要时恢复快照 |
| K8s 节点 NotReady | 检查 `kubelet` 日志，重启 `systemctl restart kubelet` 后复查 |

## 9 注意事项

- 升级前务必完成全量备份并验证可恢复，禁止跳过备份直接升级生产。
- 大版本升级前需在预发布环境验证至少 24 小时，确认兼容性后再上生产。
- 升级窗口内冻结发布，升级后 30 分钟内禁止执行批量写入任务。
- 升级包校验 MD5/SHA256，禁止使用来源不明的安装包。
- 所有升级操作均需记录命令原文、版本与时间，便于回滚与审计。

## 10 执行记录模板

| 升级日期 | 中间件 | 旧版本 | 新版本 | 备份位置 | 升级结果 | 执行人 |
|---|---|---|---|---|---|---|
| 2026-12-30 |  |  |  |  |  |  |
|  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- [OPS-MID-005 Elasticsearch日常巡检与磁盘满处理](OPS-MID-005-Elasticsearch日常巡检与磁盘满处理.md)
- [OPS-MID-006 应用日志集中查看与异常定位](OPS-MID-006-应用日志集中查看与异常定位.md)
- [OPS-MID-007 应用服务端口占用与进程僵死处理](OPS-MID-007-应用服务端口占用与进程僵死处理.md)
- [DB-014 MySQL 主从切换与故障恢复](../04-DB数据库运维/DB-014-MySQL主从切换与故障恢复.md)
- [BKP-005 备份恢复演练](../08-BKP备份与灾备/BKP-005-备份恢复演练.md)
