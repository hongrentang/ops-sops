# OPS-SEC-004 漏洞扫描与补丁修复 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SEC-004 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每周 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

规范生产环境主机、容器与中间件的漏洞扫描与补丁修复流程，降低已知漏洞被利用的风险。
统一扫描工具、风险分级与补丁窗口管理，确保高危漏洞在 SLA 时限内修复并留有可追溯记录。
适用于 Rocky Linux 9、Ubuntu 22.04、MySQL 8.0、Redis 7、Docker、Kubernetes 1.29 及 Prometheus/Grafana 环境。

## 2 适用范围

- Rocky Linux 9 与 Ubuntu 22.04 主机补丁（内核、OpenSSL、glibc 等）。
- MySQL 8.0、Redis 7、Docker 引擎、Kubernetes 1.29 组件与容器镜像漏洞。
- Prometheus、Grafana 及节点 Agent（node_exporter、kubelet）相关组件。
- 生产、预生产与测试环境；核心生产主机每周扫描一次。
- 不含业务应用层代码审计与渗透测试，相关工作见 OPS-SEC-005。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行扫描、升级补丁、验证服务与记录结果 |
| 运维主管 | 审核高危清单、批准补丁窗口与回滚决策 |
| 安全工程师 | 维护扫描规则、确认误报与出具风险评级 |
| DBA / 平台工程师 | 配合 MySQL、Redis、Kubernetes 组件升级与重启 |

## 4 前置条件

- 补丁窗口已确认，核心系统停机窗口不少于 60 分钟，变更单已审批。
- 已完成备份：MySQL 全备、Redis RDB 快照、镜像导出与 K8s etcd 快照。
- 扫描账号具备 sudo 权限，OpenVAS 不低于 22 版、Trivy 不低于 0.55 版。
- Prometheus 告警通道与 Grafana 仪表盘可正常访问，回滚介质已准备。

## 5 操作步骤

**步骤 1：确认系统与组件基线。** 执行 `cat /etc/os-release; uname -r; docker --version; kubectl version --short`。
预期结果：系统为 Rocky 9 或 Ubuntu 22.04，内核、Docker、K8s 版本记录完整。

**步骤 2：更新漏洞库并扫描主机。** Rocky 9 执行 `dnf update -y --security --refresh`；Ubuntu 22.04 执行 `apt update && apt list --upgradable`。
预期结果：Critical/High 清单生成，单批扫描耗时不超过 45 分钟。

**步骤 3：扫描容器镜像与工作负载。** 执行 `trivy image --severity HIGH,CRITICAL --exit-code 1 <镜像:tag>` 与 `trivy k8s --report summary --severity HIGH,CRITICAL`。
预期结果：镜像 Critical 为 0 或已建工单，High 较上周下降 ≥10%。

**步骤 4：核查 MySQL 与 Redis 版本。** 执行 `mysql -e "SELECT VERSION();"` 与 `redis-cli INFO server | grep redis_version`。
预期结果：MySQL 8.0.x、Redis 7.x 已确认，低于安全基线者列入升级清单。

**步骤 5：分级并确认误报。** 按 CVSS ≥9.0 为 Critical、7.0–8.9 为 High、4.0–6.9 为 Medium 逐项核对 CVE 与业务影响。
预期结果：误报率 ≤5%，Critical ≤72 小时、High ≤7 天修复。

**步骤 6：预生产验证补丁。** 执行 `dnf upgrade -y`（或 `apt upgrade -y`），再执行 `systemctl status mysqld redis docker kubelet`。
预期结果：四项服务均为 active，重启耗时 ≤15 分钟。

**步骤 7：生产窗口升级主机补丁。** 执行 `dnf update -y --security`（Ubuntu 用 `apt upgrade -y --only-upgrade <高危包>`），随后 `reboot && uname -r`。
预期结果：新内核生效，SSH 在 15 分钟内恢复。

**步骤 8：升级镜像并滚动更新。** 执行 `docker pull <镜像:新tag>` 与 `kubectl rollout restart deployment/<名称>`，再 `kubectl rollout status deployment/<名称> --timeout=300s`。
预期结果：Pod Ready 率 100%，5 分钟内完成，无 CrashLoopBackOff。

**步骤 9：复扫验证与监控确认。** 执行 `trivy image --severity HIGH,CRITICAL <镜像:新tag>` 与 `curl -s http://localhost:9090/-/ready`。
预期结果：复扫 Critical 为 0、High ≤3，Prometheus 为 ready，Grafana 指标刷新。

## 6 验证方法

- 复扫结果：Critical 为 0、High ≤3，并与基线对比有下降记录。
- 服务验证：`systemctl is-active mysqld redis docker kubelet` 均为 active。
- 业务验证：登录、查单、下单等核心流程抽测 ≥5 项全部通过。
- 监控验证：Prometheus Target Up 率 100%，Grafana 漏洞面板 15 分钟内更新。

## 7 回滚/恢复方法

- 主机回滚：Rocky 9 执行 `dnf downgrade <包名>-<旧版本>`；Ubuntu 执行 `apt install <包名>=<旧版本>`，重启验证。
- 镜像回滚：执行 `kubectl rollout undo deployment/<名称>` 或部署旧 tag，观察 30 分钟。
- 数据库回滚：MySQL 恢复全备并校验行数；Redis 恢复 RDB，`redis-cli DBSIZE` 偏差 ≤0.1%。
- 回滚后 30 分钟内复扫，确认漏洞状态并更新变更单。

## 8 异常处理

- 扫描超时（>45 分钟）：单批不超过 20 台主机，失败主机单独重试 2 次。
- 升级后服务失败：查看 `journalctl -u <服务> --since "10 min ago"` 定位端口、配置或依赖错误。
- 补丁导致业务异常：立即回滚旧版本，观察 30 分钟无异常后再重新评估。
- 发现 0day 或供应链漏洞：升级为 P0，1 小时内通知运维主管并启动 OPS-SEC-005。

## 9 注意事项

- 升级前必须备份，禁止在工作日 9:00–18:00 直接升级核心主机。
- 内核升级后须确认新内核生效，旧内核保留至少 2 个版本。
- 生产镜像使用不可变 tag，禁止用 `latest` 部署。
- 扫描报告与补丁记录保留 ≥180 天，每月汇总未修复 High 清单。

## 10 执行记录模板

| 字段 | 内容 |
|---|---|
| 执行日期 |  |
| 执行人 |  |
| 扫描范围 |  |
| Critical/High（修复前） |  |
| Critical/High（修复后） |  |
| 补丁版本 |  |
| 回滚验证 |  |

## 11 相关 SOP 链接

- [OPS-SEC-005 入侵事件处理](OPS-SEC-005-入侵事件处理.md)
- [OPS-SEC-006 病毒与木马查杀](OPS-SEC-006-病毒与木马查杀.md)
- [DB-014 数据库备份与恢复](../04-DB数据库运维/DB-014-数据库备份与恢复.md)
