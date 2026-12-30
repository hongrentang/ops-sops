# OPS-MON-002 告警规则新增与调整 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-MON-002 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Prometheus Alertmanager、Zabbix 触发器、Grafana Alerting、钉钉/企业微信/电话网关 |

## 1 目的

规范告警规则的定义、评审、发布与下线流程，保证告警准确（少误报）、及时（不漏报）、可定位，避免规则堆积与告警疲劳。

## 2 适用范围

适用于 Prometheus `rules/*.yml`、Zabbix 触发器、Grafana Alerting 规则的新增、阈值调整、级别变更与下线。不含告警响应流程（OPS-MON-003）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 编写规则、测试、发布 |
| 运维主管 | 评审阈值与级别，审批发布 |
| 业务负责人 | 确认业务指标阈值（如可用率、响应时间） |

## 4 前置条件

- 账号：Prometheus 配置目录写权限、Grafana Admin、Zabbix Admin。
- 工具：`promtool`、Grafana / Zabbix Web、文本编辑器。
- 备份：发布前备份 `rules/` 与 `alertmanager.yml`（`cp -a` 到 `/backup/prometheus/<日期>/`），并备份 Zabbix 模板导出。
- 变更单：OPS-REL-001 变更单；窗口：工作日 10:00–16:00，避开发版与业务高峰；双人复核发布。

## 5 操作步骤

### 5.1 明确告警目的与指标

- 目的：先定指标再写规则。
- 操作：记录指标名、数据源、阈值依据（如磁盘 >80% 告警、>90% 处理；CPU/内存持续 >85% 5 分钟）。
- 预期结果：形成《告警需求》：指标、阈值、持续时间、级别（P0/P1/P2）、处理 SOP 链接。

### 5.2 编写 Prometheus 规则（示例）

- 目的：定义触发条件。
- 操作：编辑 `/etc/prometheus/rules/host.yml`：

```yaml
- alert: HostDiskUsageHigh
  expr: 100 - (node_filesystem_avail_bytes{mountpoint="/"} * 100 / node_filesystem_size_bytes{mountpoint="/"}) > 80
  for: 5m
  labels: { severity: warning }
  annotations:
    summary: "{{ $labels.instance }} 磁盘使用率 >80%"
    runbook: "OPS-SRV-004"
```

- 预期结果：`for: 5m` 避免抖动误报；含 `runbook` 定位链接。

### 5.3 校验规则语法

- 目的：发布前拦截错误。
- 操作：

```bash
promtool check rules /etc/prometheus/rules/*.yml
promtool check config /etc/prometheus/prometheus.yml
```

- 预期结果：`SUCCESS`，无错误。

### 5.4 在预发环境验证

- 目的：验证触发与恢复。
- 操作：预发 Prometheus 加载规则，注入测试指标（如 `curl -X POST` 测试或临时调低阈值），观察 `http://<prom>:9090/alerts`。
- 预期结果：5 分钟内 `firing`，指标恢复后 `resolved`。

### 5.5 配置 Zabbix 触发器（备选）

- 目的：Zabbix 环境用触发器实现同等规则。
- 操作：Zabbix Web → Data collection → Triggers → Create trigger，表达式如 `{Template:Host:system.cpu.util[,,iowait].avg(5m)}>85`，设 Severity 与 `for` 持续时间。
- 预期结果：触发器状态 `Enabled`，测试数据可触发。

### 5.6 配置告警路由（Alertmanager）

- 目的：告警发到正确人。
- 操作：编辑 `/etc/prometheus/alertmanager.yml` 的 `route` / `receivers`，按 `severity` 路由：critical → 电话+短信，warning → 企业微信。

```yaml
route:
  group_by: [alertname, severity]
  receiver: default-receiver
  routes:
    - match: { severity: critical }
      receiver: phone-receiver
```

- 预期结果：`amtool check-config` 通过；`promtool` 校验通过。

### 5.7 发布到生产

- 目的：使规则生效。
- 操作：双人复核后 `systemctl reload prometheus`（规则重载不重启）或 `systemctl reload alertmanager`；Zabbix 在 Web 保存即可。

```bash
systemctl reload prometheus
curl -s http://127.0.0.1:9090/api/v1/rules | grep -c HostDiskUsageHigh
```

- 预期结果：Rules 页可见新规则，状态 `inactive`。

### 5.8 端到端测试告警

- 目的：验证从触发到人手。
- 操作：临时触发一条 warning 告警，确认 5 分钟内收到企业微信/短信，值班人确认收到后关闭。
- 预期结果：全链路 <10 分钟送达。

### 5.9 调整已有规则

- 目的：阈值变更走同流程。
- 操作：改 `expr` / `for` / `severity`，重复 5.3–5.8；记录变更前后值。
- 预期结果：误报率下降、漏报为 0（以一周数据评估）。

### 5.10 下线规则

- 目的：清理废弃规则。
- 操作：先禁用 7 天观察无告警，再删除文件并 `reload`；Zabbix 触发器先 `Disable` 7 天再删除。
- 预期结果：规则数与基线台账一致。

## 6 验证方法

1. `promtool check rules` 与 `amtool check-config` 均 `SUCCESS`；
2. Prometheus Rules 页、Zabbix Triggers 页可见新规则；
3. 测试告警已送达且可恢复。

## 7 回滚/恢复方法

```bash
cp -a /backup/prometheus/<日期>/rules/*.yml /etc/prometheus/rules/
systemctl reload prometheus
```

Zabbix：从备份导入模板/触发器配置。回滚后复测 Rules 页。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 规则不触发 | 查指标名与 `for`，用 `promtool query instant` 验证表达式 |
| 误报频繁 | 增加 `for` 持续时间或调阈值，复用 5.9 |
| 告警收不到 | 查 Alertmanager `receivers` 与网关，按 OPS-MON-003 |
| reload 失败 | 查 `journalctl -u prometheus`，恢复备份配置 |

## 9 注意事项

- 阈值量化并评审：磁盘 >80% 告警、>90% 处理；CPU/内存持续 >85% 5 分钟；
- 每条告警必须有 `runbook` 与处理 SOP；
- 发布前备份、走变更单、双人复核；禁止直接改生产唯一副本。

## 10 执行记录模板

| 执行人 | 执行时间 | 主机/系统 | 规则编号/名称 | 变更类型（新增/调整/下线） | 结果 | 异常 | 审批人 |
|---|---|---|---|---|---|---|---|
|  | 2026-12-30 10:00 |  |  |  |  |  |  |

## 11 相关 SOP 链接

- OPS-MON-001 监控体系日常巡检
- OPS-MON-003 告警分级与值班响应
- OPS-MON-004 Prometheus + Grafana 部署与维护
- OPS-MON-005 Zabbix 部署与维护
- OPS-REL-001 变更申请与审批流程
