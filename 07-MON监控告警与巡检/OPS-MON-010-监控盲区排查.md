# OPS-MON-010 监控盲区排查 SOP

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-MON-010 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 每月 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 存放目录 | 07-MON监控告警与巡检 |

## 1 目的

本 SOP 用于每月系统排查生产环境监控盲区，找出未被采集、未被告警、未被可视化的主机、中间件与业务指标，防止故障发生后无人知晓。

排查完成后应达到以下量化目标：

- Prometheus `up` 指标覆盖率 ≥ 99%，无 `up == 0` 持续超过 2 分钟的未登记目标。
- P1 级告警规则覆盖率 100%，告警触发到通知到达时间 ≤ 3 分钟。
- Grafana 核心面板无超过 5 分钟无数据的面板。
- 盲区清单闭环率 100%，遗留盲区须有负责人与修复期限。

## 2 适用范围

- 适用操作系统：Rocky Linux 9、Ubuntu 22.04 的物理机与虚拟机。
- 适用中间件：MySQL 8.0、Redis 7、Docker 24.x、Kubernetes 1.29。
- 适用监控组件：Prometheus、Grafana、Alertmanager、node_exporter、mysqld_exporter、redis_exporter、kube-state-metrics。
- 适用范围包括：生产、预生产环境；测试环境仅抽查。
- 不适用于监控平台首次部署与版本升级，分别见 OPS-MON-001、OPS-MON-002。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行排查、采集证据、补盲、填写执行记录 |
| 运维主管 | 审核盲区清单、批准 P1 告警规则变更、确认闭环 |
| DBA | 确认 MySQL 8.0 指标与慢查询、复制指标覆盖 |
| 应用负责人 | 确认业务指标、接口与队列指标覆盖 |
| 值班工程师 | 演练期间接收告警并记录到达时间 |

## 4 前置条件

- 已登录堡垒机或跳板机，具备生产主机 SSH（`ssh -l ops rocky-node` / Ubuntu 主机）只读权限。
- Prometheus、Grafana、Alertmanager 地址与登录账号可用，版本分别为 Prometheus 2.5x、Grafana 10.x。
- 已备好最新资产清单（IP、主机名、角色、责任人），清单更新时间 ≤ 7 天。
- 已确认当月无大规模变更窗口，演练停 exporter 时须提前通知值班。
- 准备好 `curl`、`promtool`、`kubectl`、`docker` 客户端，版本与生产一致。
- 准备盲区登记表，字段含：盲区类型、影响范围、发现时间、负责人、期限。

## 5 操作步骤

### 步骤 1：盘点资产与预期监控对象

- 操作：执行 `hostname -f; ip -brief addr; cat /etc/os-release | head -3`，导出资产清单，并执行 `kubectl get nodes -o wide` 与 `docker ps --format '{{.Names}} {{.Image}}'`。
- 预期结果：主机系统明确为 Rocky 9 或 Ubuntu 22.04；Kubernetes 1.29 节点状态均为 `Ready`；资产总数与清单一致，差异数记录在案。

### 步骤 2：检查 Prometheus Targets 存活状态

- 操作：访问 `http://<prometheus>:9090/targets`，并执行 `curl -s 'http://<prometheus>:9090/api/v1/query?query=up' | python3 -m json.tool | grep -c '"value"'`。
- 预期结果：所有 target 状态为 `UP`；`up` 序列数量 ≥ 资产清单目标数 × 95%；无 `DOWN` 超过 2 分钟。

### 步骤 3：检查 Exporter 进程与端口

- 操作：逐台执行 `systemctl status node_exporter mysqld_exporter redis_exporter --no-pager` 与 `ss -tlnp | grep -E '9100|9104|9121|9216'`。
- 预期结果：Exporter 服务均为 `active (running)`；端口 9100（node）、9104（MySQL）、9121（Redis）、9216（kube-state）均监听，重启次数 ≤ 1 次/周。

### 步骤 4：检查采集间隔、保留与数据新鲜度

- 操作：执行 `promtool check config /etc/prometheus/prometheus.yml`，并在 PromQL 执行 `time() - scrape_last_timestamp{job="node"}`。
- 预期结果：`scrape_interval` ≤ 30 秒、`scrape_timeout` ≤ 10 秒、数据保留 ≥ 15 天；`scrape_last_timestamp` 滞后 ≤ 60 秒。

### 步骤 5：检查告警规则与 Alertmanager 投递

- 操作：执行 `promtool check rules /etc/prometheus/rules/*.yml`，并在 Alertmanager 中查看 `amtool check-config` 结果与历史告警。
- 预期结果：规则全部 `SUCCESS`；P1 规则覆盖 CPU、内存、磁盘、MySQL 主从、Redis 内存、Pod 重启；`for` 持续时间 ≤ 5 分钟。

### 步骤 6：检查 Grafana 面板与数据源

- 操作：逐一打开核心 Dashboard，执行 `curl -s -u admin:<pwd> http://<grafana>:3000/api/datasources | grep -c prometheus`，确认数据源连通。
- 预期结果：核心面板在最近 5 分钟内有数据；无面板显示 `No data` 超过 10 分钟；数据源状态均为 `OK`。

### 步骤 7：抽查中间件关键指标

- 操作：在 Prometheus 执行：MySQL 查 `mysql_up`、`mysql_global_status_slow_queries`；Redis 查 `redis_up`、`redis_memory_used_bytes`；K8s 查 `kube_pod_status_ready`。
- 预期结果：MySQL 8.0 与 Redis 7 的 `up == 1`；Redis 内存使用率 ≤ 80%；`kube_pod_status_ready == 1` 占比 ≥ 99%。

### 步骤 8：模拟盲区验证告警链路

- 操作：在一台非核心节点执行 `systemctl stop node_exporter`，计时观察 `up{job="node",instance="<node>:9100"} == 0` 与告警到达时间，5 分钟后 `systemctl start node_exporter`。
- 预期结果：`up == 0` 在 ≤ 60 秒内出现；告警在 ≤ 3 分钟内到达值班手机；恢复后 2 分钟内 `up` 回到 1。

### 步骤 9：补盲、建规则与登记闭环

- 操作：对未采集目标补 `static_configs` 或 ServiceDiscovery 配置，执行 `promtool check config` 后重载 `systemctl reload prometheus`；新增告警规则并同步 Grafana 面板。
- 预期结果：补盲后 `up` 覆盖率 ≥ 99%；每项盲区均有负责人与修复期限，P1 盲区期限 ≤ 3 天、P2 ≤ 7 天。

## 6 验证方法

- 在 Prometheus 执行 `up == 0`，结果集为空或仅含已登记且在修复期内的目标。
- 执行 `curl -s 'http://<prometheus>:9090/-/ready'`，返回 `Prometheus is Ready.`。
- 随机抽取 3 台主机、2 个 MySQL 实例、2 个 Redis 实例复核 `up == 1`。
- Grafana 核心面板截图存档，确认最近 1 小时曲线无断档超过 5 分钟。
- Alertmanager 历史中确认模拟告警已触发并已恢复，通知到达时间 ≤ 3 分钟。

## 7 回滚/恢复方法

- 配置回滚：执行 `cp /etc/prometheus/prometheus.yml.bak.<date> /etc/prometheus/prometheus.yml && systemctl reload prometheus`，恢复前一版本配置。
- Exporter 回滚：执行 `systemctl start node_exporter mysqld_exporter redis_exporter`，确认端口恢复监听。
- 面板回滚：在 Grafana 中使用 Dashboard 历史版本恢复，保留版本号记录。
- 回滚后重新执行步骤 2、步骤 4 验证，`up` 覆盖率须 ≥ 99%。

## 8 异常处理

- 出现大量 `up == 0`：先查网络 `ping <prometheus-ip>` 与防火墙 `firewall-cmd --list-all`（Rocky 9）或 `ufw status`（Ubuntu 22.04），再查 Exporter 日志。
- 告警不达：检查 Alertmanager `systemctl status alertmanager` 与接收人配置，执行 `amtool alert send` 手动发送测试。
- 指标滞后 > 60 秒：检查 `scrape_interval` 与 Prometheus CPU/内存，必要时拆分 scrape job。
- 发现未登记主机：立即建 P1 盲区单，期限 ≤ 3 天，值班期间每小时跟进一次。

## 9 注意事项

- 排查只读操作为主，停 exporter 演练仅限非核心节点且须提前通知值班。
- 修改 Prometheus 配置前先备份并执行 `promtool check config`，禁止直接编辑后重载。
- 密码、Token 不得写入执行记录，Grafana 截图须遮挡敏感信息。
- 每月固定执行一次，月底前完成并由运维主管审核闭环。
- 盲区修复后须复测，不得仅凭配置变更判定已闭环。

## 10 执行记录模板

| 日期 | 执行人 | 主机/环境 | up 覆盖率 | 发现盲区数 | 已闭环数 | 遗留 P1 数 | 结论 | 审核人 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-30 |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- [OPS-MON-001 监控平台部署 SOP](OPS-MON-001-监控平台部署.md)
- [OPS-MON-002 告警规则管理 SOP](OPS-MON-002-告警规则管理.md)
- [OPS-MON-003 Grafana 面板巡检 SOP](OPS-MON-003-Grafana面板巡检.md)
- [OPS-MON-011 主机巡检 SOP](OPS-MON-011-主机巡检.md)
- [OPS-BKP-005 备份恢复演练 SOP](../08-BKP备份与灾备/OPS-BKP-005-备份恢复演练.md)
