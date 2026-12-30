# OPS-CLOUD-012 Kubernetes集群升级 SOP

| 项目 | 内容 |
|---|---|
| 编号 | OPS-CLOUD-012 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

本文档规定 Kubernetes 集群从当前版本（基线 1.29）升级到目标小版本的标准流程，覆盖控制平面、节点、插件与应用的升级顺序和回滚方法。
通过分批升级、灰度验证和快照备份，降低升级导致服务中断、调度异常与数据丢失的风险。
适用于生产与预发集群的计划内升级，目标是将不可用时间控制在 15 分钟以内，核心服务可用率保持在 99.9% 以上。

## 2 适用范围

- 适用对象：基于 kubeadm / RKE2 部署的 Kubernetes 1.29 集群，含 Rocky 9 与 Ubuntu 22.04 节点。
- 适用组件：kube-apiserver、kube-controller-manager、kube-scheduler、etcd、kubelet、kubectl、CoreDNS、CSI 与 Ingress 控制器。
- 适用环境：生产集群、预发集群；单跳升级（小版本 +1），禁止跨两个小版本直接升级。
- 不适用范围：Kubernetes 大版本跨度升级（如 1.29 → 1.31）、云厂商托管集群控制台一键升级的内部操作细节。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行升级、备份、验证与回滚，记录全过程。 |
| 运维主管 | 审批升级窗口与版本，确认回滚决策。 |
| 应用负责人 | 确认应用兼容性，负责应用级验证与发布。 |
| DBA / 中间件负责人 | 确认 MySQL 8.0、Redis 7 等有状态服务在升级窗口内稳定。 |

## 4 前置条件

- 已确认目标版本发布说明，兼容矩阵与当前插件版本匹配，etcd 版本与目标 Kubernetes 版本兼容。
- 已完成 etcd 快照备份与 `kubectl get nodes` 全量节点 Ready，异常节点数 ≤ 0。
- 已冻结变更：升级窗口内暂停发布与扩缩容，Prometheus/Grafana 监控面板可访问，告警通道正常。
- 已准备回滚包：旧版本 kubeadm/kubelet 二进制、镜像与 etcd 快照，存放于各节点 `/opt/k8s-backup/<日期>/`。
- 已在预发集群完成同版本演练，演练问题清单已关闭 ≥ 95%。

## 5 操作步骤

按“备份 → 控制平面 → Worker → 插件 → 应用验证”顺序执行，单节点升级期间其余节点保持 Ready。
**步骤 1：检查集群状态与版本。**
命令：`kubectl get nodes -o wide`、`kubeadm version`、`kubectl get pods -A | grep -v Running`；预期：全部节点 Ready，异常 Pod ≤ 2 个且已记录。
**步骤 2：备份 etcd 快照。**
命令：`ETCDCTL_API=3 etcdctl snapshot save /opt/k8s-backup/<日期>/etcd.db`；预期：快照文件大小 ≥ 1 MB，`snapshot status` 显示成员数与目标一致。
**步骤 3：升级 kubeadm。**
命令：`apt-get install -y kubeadm=<目标版本>`（Ubuntu）或 `dnf install -y kubeadm-<目标版本>`（Rocky 9）；预期：`kubeadm version` 显示目标版本。
**步骤 4：升级控制平面。**
命令：`kubeadm upgrade apply -y <目标版本> --etcd-upgrade=false`；预期：apiserver、controller-manager、scheduler Pod 均为 Running，重启次数 ≤ 1。
**步骤 5：升级 kubelet 与 kubectl。**
命令：`apt/dnf install -y kubelet kubectl=<目标版本>` 后 `systemctl restart kubelet`；预期：`kubectl version` 与节点 kubelet 版本一致，差值 ≤ 0 个小版本。
**步骤 6：逐个升级 Worker 节点。**
操作：为节点打污点 `kubectl cordon <node>` 并 `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data`，升级 kubelet 后 `kubectl uncordon <node>`；预期：单节点停机 ≤ 15 分钟，Pod 全部重新调度成功率 ≥ 99%。
**步骤 7：升级 CoreDNS 与 CSI/Ingress 插件。**
命令：`kubectl apply -f coredns-<目标版本>.yaml` 及 CSI/Ingress Helm Chart 升级；预期：`kubectl get pods -n kube-system` 全部 Running，DNS 解析成功率 ≥ 99.9%。
**步骤 8：升级有状态服务。**
操作：滚动重启 MySQL 8.0 与 Redis 7 的 StatefulSet，执行 `kubectl rollout status`；预期：主从切换 ≤ 1 次，延迟 P99 ≤ 100 ms，数据校验无丢失。
**步骤 9：验证应用与网络。**
命令：`kubectl get pods -A`、`curl -I <应用入口>`、Prometheus 中 `up` 指标；预期：核心接口 HTTP 200 率 ≥ 99.9%，CPU/内存使用率 ≤ 80%。
**步骤 10：清理与归档。**
操作：删除旧版本镜像与临时文件，归档升级日志至 `/var/log/k8s-upgrade/<日期>/`；预期：磁盘使用率 ≤ 85%，日志保留 ≥ 30 天。

## 6 验证方法

- 执行 `kubectl cluster-info` 与 `kubectl get nodes`，确认 API Server 可达、节点全部 Ready。
- 在 Grafana 查看升级窗口 CPU、内存、网络与 Pod 重启曲线，异常峰值需有合理解释。
- 执行应用冒烟：登录、查询、写入、缓存读写各 ≥ 1 次，成功率 100%。
- 检查 etcd 健康：`etcdctl endpoint health`，全部成员 healthy，延迟 ≤ 50 ms。
- 检查证书有效期：`kubeadm certs check-expiration`，剩余天数 ≥ 30 天。
- 检查节点磁盘与 inode 使用率 ≤ 85%，避免升级后空间不足。

## 7 回滚/恢复方法

- 控制平面回滚：`kubeadm upgrade apply` 失败时，恢复 etcd 快照并将 kubeadm/kubelet 降级到旧版本，重启 kubelet。
- 节点回滚：将节点 cordon，恢复旧 kubelet 二进制并 `systemctl restart kubelet`，uncordon 后观察 10 分钟。
- 插件回滚：使用 Helm `rollback <release> <revision>` 或重新 apply 旧版 YAML，验证 Pod Running。
- 回滚后重新执行第 6 章全部验证，核心服务可用率恢复至 ≥ 99.9% 后方可关闭事件。

## 8 异常处理

| 异常现象 | 阈值/判定 | 处理方法 |
|---|---|---|
| apiserver Pod CrashLoopBackOff | 重启 ≥ 3 次 | 查看日志，恢复 etcd 快照或回滚控制平面。 |
| 节点 NotReady | 超过 10 分钟 | 检查 kubelet 日志与磁盘，磁盘 ≥ 90% 时清理后重启。 |
| Pod 调度失败 | Pending ≥ 5 分钟 | 检查污点、亲和性与资源配额，必要时扩容节点。 |
| DNS 解析失败 | 成功率 < 99% | 回滚 CoreDNS，检查 kube-dns Service。 |

## 9 注意事项

- 严格单跳升级，禁止跳过小版本；升级前务必完成 etcd 快照并校验可恢复性。
- 升级窗口避开业务高峰（建议 02:00–04:00），并提前通知应用负责人与值班人员。
- 升级期间保持 Prometheus/Grafana 告警开启，CPU/内存阈值告警线设为 85%。
- 有状态服务升级需先备份 MySQL 8.0 数据与 Redis 7 RDB/AOF，避免数据不一致。
- 所有命令与输出截图/日志留存，执行记录于当日 24:00 前补录完毕。
- 升级后 24 小时内保持观察，Pod 重启率 > 1%/小时需复盘。
- 升级记录需同步至变更管理单，变更单关闭率 100%。

## 10 执行记录模板

| 日期 | 执行人 | 集群 | 起始版本 | 目标版本 | 结果 | 备注 |
|---|---|---|---|---|---|---|
| 2026-12-30 |  |  | 1.29.x | 1.29.y | 成功/失败 |  |
|  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- [OPS-CLOUD-013 容器镜像仓库管理与清理 SOP](OPS-CLOUD-013-容器镜像仓库管理与清理.md)
- [OPS-CLOUD-014 云资源成本巡检与闲置资源清理 SOP](OPS-CLOUD-014-云资源成本巡检与闲置资源清理.md)
- [DB-014 MySQL 主从复制配置 SOP](../04-DB数据库运维/DB-014-MySQL主从复制配置.md)（示例引用，按实际编号调整）
- [BKP-005 数据库备份与恢复 SOP](../08-BKP备份与灾备/BKP-005-数据库备份与恢复.md)（示例引用，按实际编号调整）
