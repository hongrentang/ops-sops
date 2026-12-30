# OPS-MON-009 业务可用性监控配置 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-MON-009 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | blackbox_exporter、Prometheus + Grafana、ELK/Loki、Alertmanager |

## 1 目的

除主机指标外，监控业务本身是否可用：HTTP 接口、登录、支付、关键页面、DNS、TLS 证书。核心业务可用率目标 ≥99.9%（月不可用 <43 分钟），接口响应 P95 <2s，证书到期前 30 天告警，避免“主机绿、业务死”。

## 2 适用范围

适用于核心业务接口、页面、DNS、证书、消息队列消费的可用性探测配置与告警。不含业务逻辑测试与压测（见 OPS-REL-002）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师（执行） | 配置探测、告警与面板 |
| 运维主管 | 审核核心接口清单与 SLA 阈值 |
| 应用负责人 | 提供接口清单、期望状态码与业务判定标准 |

## 4 前置条件

- 账号：Prometheus/Grafana Admin；blackbox_exporter 节点 sudo；测试账号（只读）。
- 工具：blackbox_exporter、curl、Prometheus API、Grafana、ELK/Loki。
- 备份：改配置前备份 `/etc/prometheus/blackbox.yml` 与规则文件。
- 变更单：生产探测新增须走 OPS-REL-001；执行窗口：工作日 10:00–16:00。
- 双人复核：核心接口（登录、支付）探测变更双人复核。

## 5 操作步骤

### 5.1 列出核心业务接口清单

- 操作：与应用负责人确认：登录、首页、支付、搜索、下单等接口，记录 URL、期望状态码（200/302）、期望响应体关键字、SLA（99.9%）。
- 预期结果：清单 ≥5 个核心接口，每项有判定标准，无“感觉可用”项。

### 5.2 部署 blackbox_exporter

- 操作：

```bash
systemctl status blackbox_exporter --no-pager
ss -tlnp | grep 9115
curl -s 'http://127.0.0.1:9115/probe/http?target=https://example.com&module=http_2xx'
```

- 预期结果：服务运行，端口 9115 监听；探测返回 `probe_success 1`。

### 5.3 配置探测模块（blackbox.yml）

- 操作：`http_2xx` 设 `timeout: 10s`、`valid_status_codes: [200, 302]`；`tls` 模块探测证书；`icmp` 探测主机存活。

```yaml
modules:
  http_2xx:
    prober: http
    timeout: 10s
    http:
      valid_status_codes: [200, 302]
  http_tls:
    prober: http
    http:
      tls_config: { insecure_skip_verify: false }
```

- 预期结果：`blackbox_exporter --config.file=... --config.test` 通过。

### 5.4 在 Prometheus 配置探测任务

- 操作：`prometheus.yml` 加 `job_name: blackbox`，`metrics_path: /probe/http`，`params: {module: [http_2xx]}`，`targets` 列核心 URL，`scrape_interval: 30s`。

```bash
promtool check config /etc/prometheus/prometheus.yml
systemctl restart prometheus
curl -s 'http://127.0.0.1:9090/api/v1/query?query=probe_success{job="blackbox"}'
```

- 预期结果：Targets 页 blackbox 全部 `up`；`probe_success` 均为 1。

### 5.5 配置可用率与延迟告警

- 操作：规则文件：

```yaml
- alert: BusinessDown
  expr: probe_success{job="blackbox"} == 0
  for: 1m
- alert: BusinessSlow
  expr: probe_duration_seconds{job="blackbox"} > 2
  for: 3m
```

- 预期结果：`promtool check rules` 通过；可用率 `avg_over_time(probe_success[30d])*100` ≥99.9%。

### 5.6 配置证书与 DNS 监控

- 操作：证书到期天数 <30 天告警；DNS 解析：

```bash
curl -s 'http://127.0.0.1:9090/api/v1/query?query=probe_ssl_earliest_cert_expiry'
dig +short example.com; nslookup example.com
```

- 预期结果：证书剩余 ≥30 天；DNS 解析 <100ms 且结果与预期一致。

### 5.7 配置业务日志关联（ELK / Loki）

- 操作：关键业务错误在 Kibana/Loki 告警：`{level="error", service="order"}` 5 分钟 >20 条告警；LogQL：

```logql
sum(rate({service="order", level="error"}[5m])) > 0.1
```

- 预期结果：业务错误告警 5 分钟内到达值班；Grafana 面板可见。

### 5.8 构建可用性面板

- 操作：Grafana 面板含：可用率（30 天）、P95 延迟、探测状态、证书剩余天数；刷新间隔 30s。
- 预期结果：面板数据 <1 分钟更新，核心接口全绿。

### 5.9 故障注入验证

- 操作：临时停 Nginx 或改接口返回 500，1 分钟内应触发 BusinessDown 告警并到达值班；恢复后告警自动 resolved。
- 预期结果：告警延迟 ≤1 分钟；恢复后 2 分钟内 resolved。

### 5.10 定期复核清单

- 操作：每月复核接口清单是否新增/下线，探测间隔是否仍 30s；下线接口及时删除探测。
- 预期结果：清单与实际接口一致，僵尸探测为 0。

## 6 验证方法

1. 重执行 5.4、5.5：`probe_success` 全 1，规则加载正常；
2. 5.9 故障注入：告警 ≤1 分钟到达，恢复后 resolved；
3. Grafana 可用率面板 30 天 ≥99.9%。

## 7 回滚/恢复方法

恢复备份 `blackbox.yml` 与 `prometheus.yml` 后 `systemctl restart prometheus blackbox_exporter`；误配导致全量告警时先注释规则再重载：`kill -HUP $(pidof prometheus)`。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 探测间歇失败 | 查网络、证书、接口 5xx，按 OPS-INC-004 排查 |
| 延迟 >2s | 查接口与 CDN，降级为 P1 告警并跟进 |
| 证书 <30 天 | 提前续期，按 OPS-SEC-003 流程 |
| 告警未达 | 查 Alertmanager 接收器（OPS-MON-003） |

## 9 注意事项

- 探测间隔核心接口 30s、普通接口 60s，避免压垮业务；
- 阈值量化：可用率 ≥99.9%、P95 <2s、证书 ≥30 天、探测失败持续 1 分钟告警；
- 探测用只读测试账号，禁止写操作探测（下单/支付）。

## 10 执行记录模板

| 执行人 | 执行时间 | 接口/模块 | 可用率 | P95 延迟 | 证书剩余 | 结果 | 审批人 |
|---|---|---|---|---|---|---|---|
|  | 2026-12-30 11:00 |  | ≥99.9% | <2s | ≥30 天 | 正常/异常 |  |

## 11 相关 SOP 链接

- OPS-MON-001 监控体系日常巡检
- OPS-MON-002 告警规则新增与调整
- OPS-MON-003 告警分级与值班响应
- OPS-MON-004 Prometheus + Grafana 部署与维护
- OPS-MON-006 日志采集（ELK / Loki）配置
- OPS-INC-007 业务中断应急
