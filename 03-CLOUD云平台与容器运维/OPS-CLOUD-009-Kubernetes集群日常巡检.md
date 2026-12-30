# OPS-CLOUD-009 Kubernetes集群日常巡检 SOP
## 文档信息
| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-CLOUD-009 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每日 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用环境 | Kubernetes 1.29 / Rocky Linux 9 / Ubuntu 22.04 / Prometheus + Grafana |

## 1 目的
规范 Kubernetes 1.29 集群每日巡检流程，及时发现控制平面、节点、Pod、网络与存储异常，防止故障扩大为生产中断。
巡检结果需量化记录，异常项须在 30 分钟内闭环或升级处理。

## 2 适用范围
适用于生产与测试环境中基于 Kubernetes 1.29 的集群，含控制平面节点（master/control-plane）与工作节点（worker）。
适用于 Rocky Linux 9 与 Ubuntu 22.04 主机上的 kubelet、containerd、Calico/Cilium、CSI 插件等组件。
不适用于集群安装、升级与架构改造，相关操作见 OPS-CLOUD-010 及集群升级 SOP。

## 3 角色与职责
| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 执行每日巡检、记录结果、处理一般异常 |
| 运维主管 | 复核巡检报告、审批 P0 异常升级与处置 |
| 应用负责人 | 确认业务命名空间 Pod 异常与应用层告警 |
| 值班工程师 | 接收巡检告警并在 15 分钟内响应 |

巡检执行人须持有集群只读权限 `cluster-admin` 或等效只读角色，禁止在巡检中直接修改生产资源。

## 4 前置条件
1. 已能通过 SSH 登录堡垒机或跳板机，具备 `kubectl` 1.29 客户端，执行 `kubectl version --client` 验证版本。
2. 已配置好 kubeconfig，执行 `kubectl cluster-info` 可正常返回控制平面地址。
3. Prometheus 与 Grafana 可访问，确认 Grafana 巡检面板数据延迟小于 5 分钟。
4. 已准备巡检记录表（见第 10 节），并确认上一日巡检报告已归档。
5. 巡检时段为工作日 09:00–10:00，节假日由值班工程师在 10:00 前完成。

## 5 操作步骤
### 5.1 检查集群版本与控制平面状态
- 操作：`kubectl get componentstatuses`；`kubectl get --raw='/readyz?verbose'`
- 预期结果：所有控制平面组件状态为 `Healthy`，readyz 检查全部返回 `ok`，版本为 v1.29.x。

### 5.2 检查节点状态与资源水位
- 操作：`kubectl get nodes -o wide`；`kubectl top nodes`
- 预期结果：所有节点均为 `Ready`，未出现 `NotReady`、`Pressure`、`DiskPressure`、`MemoryPressure`；CPU 使用率 ≤ 80%，内存使用率 ≤ 85%。

### 5.3 检查系统命名空间 Pod 状态
- 操作：`kubectl get pods -n kube-system -o wide`
- 预期结果：coredns、kube-proxy、containerd 相关 DaemonSet Pod 全部 `Running`，重启次数 ≤ 3，Ready 全部为真。

### 5.4 检查全部业务命名空间 Pod
- 操作：`kubectl get pods -A | grep -v 'Running\|Completed'`
- 预期结果：无 `Pending`、`CrashLoopBackOff`、`ImagePullBackOff`、`Evicted` 等异常 Pod；异常数应为 0。

### 5.5 检查 Deployment 与 StatefulSet 可用副本
- 操作：`kubectl get deploy,sts -A`；`kubectl get hpa -A`
- 预期结果：所有 Deployment 的 `READY` 等于 `UP-TO-DATE` 且等于期望副本数；HPA 目标 CPU ≤ 80%。

### 5.6 检查节点主机资源
- 操作：登录节点执行 `df -h`、`free -m`、`uptime`
- 预期结果：根分区使用率 ≤ 85%，内存可用 ≥ 2 GB，负载（1 分钟）≤ CPU 核数 × 1.5。

### 5.7 检查网络与存储状态
- 操作：`kubectl get svc -A | grep LoadBalancer`；`kubectl get pv,pvc -A`；`kubectl get events -A --sort-by=.lastTimestamp | tail -20`
- 预期结果：LoadBalancer 有 External-IP，PVC 均为 `Bound`，最近 1 小时无 Warning 级别事件超过 10 条。

### 5.8 检查 Prometheus 与 Grafana 指标
- 操作：在 Grafana 打开集群总览面板，确认 `kube_node_status_condition`、`kube_pod_status_phase` 曲线正常
- 预期结果：集群 CPU ≤ 80%、内存 ≤ 85%、Pod 失败数 = 0，面板数据延迟 ≤ 5 分钟。

### 5.9 检查证书与 etcd 健康
- 操作：`kubectl get secret -n kube-system | grep -i cert`；`sudo -i` 后执行 `etcdctl endpoint health`（按集群 etcd 部署方式）
- 预期结果：证书剩余有效期 ≥ 30 天；etcd 全部成员返回 `is healthy: true`，延迟 ≤ 100 ms。

### 5.10 记录与归档巡检结果
- 操作：填写第 10 节执行记录模板，异常项填写处理人；将报告存入巡检目录并通知运维主管
- 预期结果：记录完整，异常项有编号与跟踪人，归档成功。

## 6 验证方法
1. 复查 `kubectl get nodes` 与 `kubectl get pods -A`，确认无新增异常。
2. 在 Grafana 复查巡检时段指标曲线，确认 CPU、内存、Pod 失败数与记录一致。
33. 检查巡检记录表中每项指标均有数值、阈值判定与结论。

## 7 回滚/恢复方法
巡检本身为只读操作，无需回滚。若巡检中误操作修改了资源，按以下方法恢复：
1. 使用 `kubectl rollout undo deployment/<名称> -n <命名空间>` 回滚 Deployment。
2. 使用 `kubectl patch` 恢复被误改的字段，或从 Git 仓库重新 `kubectl apply -f`。
3. 若节点被误 cordon，执行 `kubectl uncordon <节点名>` 恢复调度。

## 8 异常处理
| 异常现象 | 处理方法 | 升级阈值 |
| --- | --- | --- |
| 节点 NotReady | 检查 kubelet 与 containerd，执行 `systemctl status kubelet containerd` | 超过 10 分钟未恢复 |
| Pod CrashLoopBackOff | 执行 `kubectl logs -n <ns> <pod> --previous` 排查 | 重启 ≥ 5 次 |
| 磁盘使用率 > 85% | 清理容器日志与镜像，保留最近 7 天数据 | 使用率 > 90% |
| etcd 成员不健康 | 检查 etcd 日志与磁盘，重启 etcd 服务 | 延迟 > 200 ms |
| 证书剩余 < 30 天 | 按证书续期 SOP 提前续期 | 剩余 < 7 天 |

## 9 注意事项
1. 巡检只读优先，禁止在巡检时执行 `kubectl delete`、`apply` 等写操作。
2. 阈值判定以量化值为准，不得以"看起来正常"代替数据记录。
3. 巡检报告须当日 12:00 前提交运维主管，逾期视为未巡检。
4. 节假日与重大发布当日须加做一次巡检，重点关注发布命名空间。
5. 巡检中发现 P0 异常（控制平面不可用、节点大面积 NotReady）须立即电话通知运维主管。

## 10 执行记录模板
| 日期 | 巡检人 | 节点 Ready 数/总数 | 异常 Pod 数 | CPU 峰值 | 内存峰值 | etcd 健康 | 结论 | 异常编号 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 |  |  |  |  |  |  |  |  |

## 11 相关 SOP 链接
- [OPS-CLOUD-010 Kubernetes应用部署与扩缩容 SOP](./OPS-CLOUD-010-Kubernetes应用部署与扩缩容.md)
- [OPS-CLOUD-011 Kubernetes Pod异常排查 SOP](./OPS-CLOUD-011-Kubernetes-Pod异常排查.md)
- [OPS-CLOUD-008 Kubernetes集群扩容与节点管理 SOP](./OPS-CLOUD-008-Kubernetes集群扩容与节点管理.md)
- [DB-014 MySQL数据库日常巡检 SOP](../04-DB数据库运维/DB-014-MySQL数据库日常巡检.md)
