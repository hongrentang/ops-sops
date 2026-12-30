# OPS-CLOUD-011 Kubernetes Pod异常排查 SOP
## 文档信息
| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-CLOUD-011 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用环境 | Kubernetes 1.29 / Rocky Linux 9 / Ubuntu 22.04 / Docker / Prometheus + Grafana |

## 1 目的
规范 Kubernetes 1.29 集群中 Pod 异常的定位与处理流程，缩短 MTTR（平均修复时间）。
P0 级 Pod 异常（核心服务不可用）定位时间目标 ≤ 15 分钟，修复时间 ≤ 30 分钟。

## 2 适用范围
适用于 Kubernetes 1.29 集群中所有命名空间的 Pod 异常排查，含 Pending、CrashLoopBackOff、ImagePullBackOff、OOMKilled、Evicted、ContainerCreating、Terminating 挂起等状态。
适用于 Rocky Linux 9 与 Ubuntu 22.04 节点上 containerd 运行的容器，含 MySQL 8.0、Redis 7 等有状态 Pod。
不适用于集群控制平面故障与节点硬件故障，相关操作见 OPS-CLOUD-009 与节点管理 SOP。

## 3 角色与职责
| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 执行排查、记录证据、实施修复 |
| 运维主管 | 确认根因结论、审批重启与删 Pod 操作 |
| 应用负责人 | 提供应用日志、配置与发布记录 |
| 值班工程师 | 接收告警并在 5 分钟内启动排查 |

排查人须持有目标命名空间的 `get`、`logs`、`exec` 权限，删 Pod 前须经运维主管确认。

## 4 前置条件
1. 已通过 SSH 登录堡垒机，`kubectl` 1.29 客户端可用，执行 `kubectl cluster-info` 验证连通。
2. 已明确异常 Pod 的命名空间、名称、状态与告警时间，执行 `kubectl get events -A --sort-by=.lastTimestamp | tail -20` 初步定位。
3. 已准备 Grafana 面板，可查看目标 Pod 的 CPU、内存与重启曲线。
4. 已确认最近 1 小时是否有发布、扩缩容或节点维护，执行 `kubectl rollout history` 核对。
5. 具备节点 SSH 权限，可在节点上执行 `crictl ps`、`journalctl -u kubelet` 等命令。

## 5 操作步骤
### 5.1 确认 Pod 状态与事件
- 操作：`kubectl get pod -n <命名空间> <pod名> -o wide`；`kubectl describe pod -n <命名空间> <pod名>`
- 预期结果：明确 STATUS、RESTARTS、节点、IP 与最近 20 条 Events，重点关注 Warning 级别事件。

### 5.2 查看容器日志与上一次日志
- 操作：`kubectl logs -n <命名空间> <pod名> --tail=100`；`kubectl logs -n <命名空间> <pod名> --previous --tail=100`
- 预期结果：日志中定位 ERROR、OOM、exit code 等关键字；`--previous` 日志显示上次退出原因。

### 5.3 判断退出码与终止原因
- 操作：`kubectl get pod -n <命名空间> <pod名> -o jsonpath='{.status.containerStatuses[0].lastState.terminated}'`
- 预期结果：`exitCode` 为 137 提示 OOMKilled；`reason: OOMKilled` 时检查内存 limit；`exitCode` 为 1 检查应用日志。

### 5.4 检查资源配额与 Limit
- 操作：`kubectl describe pod -n <命名空间> <pod名> | grep -A 10 'Limits:'`；`kubectl top pod -n <命名空间> <pod名>`
- 预期结果：CPU、内存 requests/limits 已设置，实际用量 ≤ limit × 90%，未因 requests 过低被驱逐。

### 5.5 检查镜像拉取状态
- 操作：`kubectl describe pod -n <命名空间> <pod名> | grep -i image`；`kubectl get events -n <命名空间> --field-selector involvedObject.name=<pod名>`
- 预期结果：镜像地址、tag 与发布单一致，拉取凭证 Secret 存在且未过期。

### 5.6 检查调度与存储条件
- 操作：`kubectl describe pod -n <命名空间> <pod名> | grep -A 20 'Events:'`；`kubectl get pvc -n <命名空间>`
- 预期结果：无 `FailedScheduling`（资源不足）、PVC 为 `Bound`，节点污点与容忍设置匹配。

### 5.7 检查节点与 kubelet 健康
- 操作：登录节点执行 `systemctl status kubelet containerd`；`crictl ps -a | grep <pod名>`；`journalctl -u kubelet --since '30 minutes ago'`
- 预期结果：kubelet 与 containerd 均为 `active (running)`，容器状态正常，kubelet 日志无错误。

### 5.8 检查网络与 Service 连通性
- 操作：`kubectl exec -n <命名空间> <pod名> -- curl -I http://localhost:<端口>/health`；`kubectl get endpoints -n <命名空间> <svc名>`
- 预期结果：健康检查返回 HTTP 200，Endpoints 中包含目标 Pod IP，响应时间 ≤ 2 秒。

### 5.9 实施修复并观察恢复
- 操作：按根因执行修复（调大内存 limit、更换镜像、重启 Pod：`kubectl delete pod -n <命名空间> <pod名> --grace-period=30`）
- 预期结果：新 Pod 120 秒内 `Running` 且 Ready，重启次数 ≤ 1，日志无 ERROR。

### 5.10 记录根因与预防措施
- 操作：填写第 10 节记录，注明根因分类、修复方法与预防措施；通知应用负责人与运维主管
- 预期结果：记录完整，根因明确，预防措施有负责人与截止日期。

## 6 验证方法
1. 复查 `kubectl get pod -n <命名空间> <pod名>`，确认状态 `Running`、Ready 为真、重启次数符合预期。
2. 在 Grafana 复查修复后 10 分钟内 Pod CPU、内存曲线，确认无再次 OOM 或 CrashLoop。
3. 执行核心接口冒烟测试，成功率 ≥ 99%，响应时间 ≤ 2 秒。

## 7 回滚/恢复方法
1. 若修复导致服务不可用，立即回滚 Deployment：`kubectl rollout undo deployment/<名称> -n <命名空间>`。
2. 若内存 limit 调整不当，恢复原值：`kubectl patch deployment/<名称> -n <命名空间> -p '{"spec":{"template":{"spec":{"containers":[{"name":"<容器名>","resources":{"limits":{"memory":"<原值>"}}}]}}}}'`。
3. 若误删 Pod，等待控制器自动重建；StatefulSet 误删后按序号重建并确认 PVC 绑定。
4. 若节点异常，执行 `kubectl cordon <节点名>` 隔离后 `kubectl drain <节点名> --ignore-daemonsets` 排空，再修复节点。

## 8 异常处理
| 异常现象 | 根因方向 | 处理方法 | 升级阈值 |
| --- | --- | --- | --- |
| CrashLoopBackOff | 应用启动失败、配置错误 | 查看 `--previous` 日志，修正配置后重启 | 重启 ≥ 5 次 |
| OOMKilled（137） | 内存 limit 过低 | 调大内存 limit 20% 后滚动更新 | 24 小时内 ≥ 3 次 |
| ImagePullBackOff | 镜像或凭证问题 | 检查 tag、Secret、仓库连通性 | 持续 5 分钟 |
| Pending | 资源不足、PVC 未绑定 | 扩容节点或修复 PVC | 持续 10 分钟 |
| Evicted | 节点磁盘/内存压力 | 清理节点后重新调度 | 节点 ≥ 2 个受影响 |
| Terminating 挂起 | finalizer 或优雅退出超时 | 检查 finalizer，必要时删 Pod 并设 grace-period=0 | 持续 5 分钟 |

## 9 注意事项
1. 删 Pod 前须确认控制器类型，Deployment/StatefulSet 删 Pod 会自动重建，裸 Pod 删后不可恢复。
2. 排查时优先只读命令，`kubectl exec` 写操作须经运维主管批准。
3. OOMKilled 修复时内存 limit 每次只调大 20%，避免掩盖内存泄漏问题。
4. MySQL 8.0、Redis 7 Pod 排查时注意主从状态，禁止在未确认主节点时直接删主 Pod。
5. 每次排查保留 `describe`、`logs`、`events` 证据，归档至故障单，保留 ≥ 30 天。

## 10 执行记录模板
| 日期 | 排查人 | 命名空间/Pod | 异常状态 | 根因 | 修复方法 | 恢复时间 | 审核人 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 |  |  |  |  |  |  |  |

## 11 相关 SOP 链接
- [OPS-CLOUD-009 Kubernetes集群日常巡检 SOP](./OPS-CLOUD-009-Kubernetes集群日常巡检.md)
- [OPS-CLOUD-010 Kubernetes应用部署与扩缩容 SOP](./OPS-CLOUD-010-Kubernetes应用部署与扩缩容.md)
- [DB-014 MySQL数据库日常巡检 SOP](../04-DB数据库运维/DB-014-MySQL数据库日常巡检.md)
- [BKP-005 Kubernetes集群备份与恢复 SOP](../08-BKP备份与灾备/BKP-005-Kubernetes集群备份与恢复.md)
