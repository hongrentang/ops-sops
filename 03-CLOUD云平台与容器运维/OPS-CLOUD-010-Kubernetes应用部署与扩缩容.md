# OPS-CLOUD-010 Kubernetes应用部署与扩缩容 SOP
## 文档信息
| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-CLOUD-010 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用环境 | Kubernetes 1.29 / Rocky Linux 9 / Ubuntu 22.04 / Docker / MySQL 8.0 / Redis 7 |

## 1 目的
规范 Kubernetes 1.29 集群中应用的部署、升级、回滚与水平扩缩容流程，确保发布可重复、可追溯、可回滚。
所有生产发布须经审批，部署后可用性验证通过率 100%，回滚时间 ≤ 5 分钟。

## 2 适用范围
适用于 Kubernetes 1.29 集群中 Deployment、StatefulSet、DaemonSet、Job 与 CronJob 的部署与扩缩容。
适用于容器镜像基于 Docker 构建、运行于 containerd 的场景，含 MySQL 8.0、Redis 7 等有状态应用。
不适用于集群安装、节点扩容与网络插件变更，相关操作见 OPS-CLOUD-009 与节点管理 SOP。

## 3 角色与职责
| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 执行部署、扩缩容、验证与记录 |
| 运维主管 | 审批生产发布、确认回滚决策 |
| 应用负责人 | 提供镜像、YAML 清单与发布说明 |
| 测试工程师 | 完成发布后冒烟测试并签字 |

发布人须持有目标命名空间的 `edit` 权限，禁止直接使用 `cluster-admin` 执行日常发布。

## 4 前置条件
1. 镜像已构建并推送至 Harbor/ACR，执行 `docker images` 或 `crictl images` 确认镜像 tag 明确，禁止使用 `latest`。
2. YAML 清单已存放于 Git 仓库，执行 `kubectl apply --dry-run=client -f <文件>` 校验语法。
3. 目标命名空间、Service、Ingress、ConfigMap、Secret、PVC 已创建，执行 `kubectl get ns` 确认。
4. 已确认集群节点资源充足：`kubectl top nodes` 显示 CPU ≤ 80%、内存 ≤ 85%。
5. 发布窗口已审批：生产发布须在变更窗口内执行，窗口外发布须运维主管特批。

## 5 操作步骤
### 5.1 拉取并校验镜像
- 操作：`docker pull <仓库>/<镜像>:<tag>`；`docker inspect <镜像>` 查看架构与创建时间
- 预期结果：拉取成功，镜像 tag 与发布单一致，创建时间在 24 小时内。

### 5.2 部署或更新 Deployment
- 操作：`kubectl apply -f <deployment.yaml> -n <命名空间>`
- 预期结果：`deployment.apps/<名称> created` 或 `configured`，无 YAML 报错。

### 5.3 等待滚动更新完成
- 操作：`kubectl rollout status deployment/<名称> -n <命名空间> --timeout=300s`
- 预期结果：300 秒内返回 `successfully rolled out`，`READY` 等于期望副本数。

### 5.4 验证 Pod 与日志
- 操作：`kubectl get pods -n <命名空间> -l app=<名称>`；`kubectl logs -n <命名空间> <pod> --tail=50`
- 预期结果：全部 Pod 为 `Running` 且 Ready，日志无 `ERROR`、`FATAL`，重启次数 = 0。

### 5.5 验证 Service 与 Ingress 连通性
- 操作：`kubectl get svc,ingress -n <命名空间>`；`curl -I https://<域名>/health`
- 预期结果：Service ClusterIP 可达，健康检查返回 HTTP 200，响应时间 ≤ 2 秒。

### 5.6 手动扩缩容 Deployment
- 操作：`kubectl scale deployment/<名称> -n <命名空间> --replicas=<期望副本数>`
- 预期结果：`kubectl get deploy` 显示期望副本数与 `READY` 一致，扩容后 120 秒内新 Pod 全部 Ready。

### 5.7 配置 HPA 自动扩缩容
- 操作：`kubectl apply -f <hpa.yaml> -n <命名空间>`；`kubectl get hpa -n <命名空间>`
- 预期结果：HPA 目标 CPU 阈值 70%，最小副本 ≥ 2，最大副本按容量评估设定（建议 ≤ 20）。

### 5.8 验证 HPA 扩缩容行为
- 操作：制造压测流量后执行 `kubectl get hpa -n <命名空间> -w` 观察扩容；流量回落后观察缩容
- 预期结果：CPU 超过 70% 时 60 秒内扩容，低于 50% 时 180 秒后缩容，副本数在 min/max 范围内。

### 5.9 部署 StatefulSet（有状态应用）
- 操作：`kubectl apply -f <statefulset.yaml> -n <命名空间>`；`kubectl get sts -n <命名空间>`
- 预期结果：StatefulSet `READY` 等于期望副本数，PVC 均为 `Bound`，Pod 名称序号连续。

### 5.10 发布后冒烟测试与记录
- 操作：执行应用负责人提供的冒烟脚本，确认核心接口成功率 ≥ 99%；填写第 10 节记录
- 预期结果：冒烟全部通过，记录含镜像 tag、副本数、发布人与审核人。

## 6 验证方法
1. 执行 `kubectl rollout history deployment/<名称> -n <命名空间>`，确认最新 revision 为本次发布。
2. 在 Grafana 复查发布时段 Pod CPU、内存曲线，确认无异常尖峰（CPU ≤ 90%）。
3. 执行 `kubectl describe deployment/<名称> -n <命名空间>`，确认 `Conditions` 中 `Available` 为 `True`。

## 7 回滚/恢复方法
1. 立即回滚：`kubectl rollout undo deployment/<名称> -n <命名空间>`，等待 `rollout status` 成功。
2. 指定版本回滚：`kubectl rollout undo deployment/<名称> --to-revision=<revision号> -n <命名空间>`。
3. 扩缩容恢复：`kubectl scale deployment/<名称> --replicas=<原副本数> -n <命名空间>`。
4. StatefulSet 回滚：`kubectl rollout undo statefulset/<名称> -n <命名空间>`，确认 PVC 未被误删。

## 8 异常处理
| 异常现象 | 处理方法 | 升级阈值 |
| --- | --- | --- |
| 滚动更新超时 | 检查 `kubectl describe pod` 与镜像拉取状态 | 超过 300 秒 |
| ImagePullBackOff | 检查镜像仓库地址、tag 与拉取凭证 | 持续 5 分钟 |
| HPA 未扩容 | 检查 Metrics Server，执行 `kubectl top pods` | CPU > 85% 持续 3 分钟 |
| 新版本 Pod CrashLoopBackOff | `kubectl logs --previous` 定位，必要时回滚 | 重启 ≥ 3 次 |
| PVC Pending | 检查 StorageClass 与云盘配额 | 持续 10 分钟 |

## 9 注意事项
1. 生产发布禁止使用 `latest` tag，镜像 tag 须与 Git commit 一一对应。
2. 扩缩容前评估节点容量，单节点 Pod 数建议 ≤ 110，内存预留 ≥ 2 GB。
3. 发布窗口内禁止同时进行集群升级与大版本发布，间隔 ≥ 24 小时。
4. MySQL 8.0、Redis 7 等有状态应用扩缩容前须确认主从/哨兵拓扑，禁止直接删主节点。
5. 回滚后须重新执行第 6 节验证，确认可用性恢复后再关闭变更单。

## 10 执行记录模板
| 日期 | 发布人 | 应用/命名空间 | 镜像 Tag | 操作类型 | 副本数 | 结果 | 审核人 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 |  |  |  | 部署/扩容/缩容/回滚 |  | 成功/失败 |  |

## 11 相关 SOP 链接
- [OPS-CLOUD-009 Kubernetes集群日常巡检 SOP](./OPS-CLOUD-009-Kubernetes集群日常巡检.md)
- [OPS-CLOUD-011 Kubernetes Pod异常排查 SOP](./OPS-CLOUD-011-Kubernetes-Pod异常排查.md)
- [DB-014 MySQL数据库日常巡检 SOP](../04-DB数据库运维/DB-014-MySQL数据库日常巡检.md)
- [BKP-005 Kubernetes集群备份与恢复 SOP](../08-BKP备份与灾备/BKP-005-Kubernetes集群备份与恢复.md)
