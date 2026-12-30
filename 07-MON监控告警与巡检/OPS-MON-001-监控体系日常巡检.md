# OPS-MON-001 监控体系日常巡检 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-MON-001 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每日 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Prometheus + Grafana、Zabbix、ELK/Loki、node_exporter、mysqld_exporter、blackbox_exporter |

## 1 目的

每日对监控体系本身（采集、存储、展示、告警链路）进行巡检，确保监控数据真实、完整、及时，发现采集中断、磁盘、规则失效等问题后及时处理，避免“业务故障无人知”的监控盲区。

## 2 适用范围

适用于所有生产环境监控节点：Prometheus/Zabbix Server、Grafana、Exporters、日志采集 Agent、告警接收端（电话/短信/企业微信/钉钉）。不含告警规则新建（见 OPS-MON-002）与告警响应（见 OPS-MON-003）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师（执行） | 执行巡检、记录结果、处理 P1 以下异常 |
| 运维主管 | 审核巡检记录、确认 P0 异常升级 |
| 值班工程师 | 接收巡检发现的告警并按 OPS-MON-003 响应 |

## 4 前置条件

- 账号：监控服务器 root / sudo；Grafana Admin；Zabbix Admin；Prometheus/Zabbix 业务只读账号。
- 工具：SSH、curl、Grafana / Zabbix Web、Prometheus Targets 页。
- 备份：巡检只读，不改配置；如需重启服务须先备份配置文件并有变更单。
- 变更单：重启或调参须有 OPS-REL-001 变更单；执行窗口：工作日 09:00–11:00 或值班窗口，避开业务高峰。
- 双人复核：重启 Prometheus/Zabbix Server 须双人复核。

## 5 操作步骤

> 巡检类：共 12 个检查项，每项含目的、命令、预期结果；异常阈值量化，磁盘 >80% 告警、>90% 立即处理，CPU/内存持续 >85% 5 分钟记异常。

### 5.1 检查 Prometheus / Zabbix Server 存活

- 目的：确认监控核心进程存活。
- 操作（Linux Rocky/CentOS Stream 9 / Ubuntu 22.04）：

```bash
systemctl status prometheus zabbix-server --no-pager
curl -s http://127.0.0.1:9090/-/healthy
curl -s http://127.0.0.1:10051/status   # Zabbix trapper 端口
ss -tlnp | egrep ':(9090|9093|10050|10051|3000)\b'
```

- 预期结果：服务均为 `active (running)`，healthy 返回 `Prometheus is Healthy`，端口全部监听。

### 5.2 检查 Targets 采集状态

- 目的：确认所有 Exporter 上线，无 down。
- 操作：打开 `http://<prom>:9090/targets`；或命令行：

```bash
curl -s 'http://127.0.0.1:9090/api/v1/targets?state=active' | grep -o '"health":"[^"]*"' | sort | uniq -c
```

- 预期结果：`up` 全部为 `up`；`down` 目标为 0；任一 down 立即按 5.9 处理。

### 5.3 检查采集延迟与数据新鲜度

- 目的：确认 scrape 未超时、数据未过期。
- 操作：

```bash
curl -s 'http://127.0.0.1:9090/api/v1/query?query=probe_success' | head -c 500
# Grafana 中查：time() - scrape_last_success_timestamp{job="node"} 应 < 60s
```

- 预期结果：`scrape_duration_seconds` 平均 <5s，`scrape_last_success_timestamp` 滞后 <60s。

### 5.4 检查 Prometheus 数据目录磁盘

- 目的：防止 TSDB 磁盘满导致采集停止。
- 操作：

```bash
df -h /var/lib/prometheus /data/prometheus
du -sh /var/lib/prometheus/* | sort -h | tail
```

- 预期结果：磁盘使用率 <80%；>80% 告警并清理/扩容（>90% 立即处理）；TSDB 块增长趋势正常。

### 5.5 检查主机 CPU / 内存 / 磁盘 / 负载

- 目的：监控节点自身性能不拖垮采集。
- 操作：

```bash
uptime; free -h; df -h; vmstat 1 3
curl -s 'http://127.0.0.1:9090/api/v1/query?query=node_memory_MemAvailable_bytes/node_memory_MemTotal_bytes*100'
```

- 预期结果：内存可用 >20%；负载（1 分钟）< CPU 核数 ×0.7；CPU/内存持续 >85% 达 5 分钟记异常。

### 5.6 检查 Grafana 服务与数据源

- 目的：确认面板可打开、数据源连通。
- 操作：

```bash
systemctl status grafana-server --no-pager
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3000/api/health
```

- 预期结果：HTTP 200，`database: ok`；随机打开 2 个核心面板数据刷新正常。

### 5.7 检查告警规则加载

- 目的：确认 Alertmanager 与规则文件生效。
- 操作：

```bash
curl -s http://127.0.0.1:9090/api/v1/rules | grep -o '"name":"[^"]*"' | sort -u
curl -s http://127.0.0.1:9093/api/v2/alerts | head -c 300
promtool check rules /etc/prometheus/rules/*.yml
```

- 预期结果：规则数与基线一致，无 `promtool` 错误；Alertmanager `/-/healthy` 正常。

### 5.8 检查 Zabbix 主机与触发器（若使用 Zabbix）

- 目的：确认 Zabbix Agent 在线、触发器未失效。
- 操作：登录 Zabbix Web → Monitoring → Latest data，抽查 3 台核心主机；或：

```bash
zabbix_agentd -t agent.ping; systemctl status zabbix-agent2 --no-pager
```

- 预期结果：Agent 返回 1；无主机长时间 `unavailable`。

### 5.9 处理采集 down 目标

- 目的：恢复断采。
- 操作：`journalctl -u node_exporter -n 50 --no-pager`；`systemctl restart node_exporter`（须双人复核）；再查 Targets 页。
- 预期结果：目标在 2 分钟内恢复 `up`。

### 5.10 检查日志采集 Agent（Filebeat / Vector / Promtail）

- 目的：确认日志链路未中断。
- 操作：

```bash
systemctl status filebeat promtail --no-pager
journalctl -u filebeat -n 30 --no-pager
```

- 预期结果：服务运行，日志有持续上报，ES/Loki 最近 5 分钟有数据。

### 5.11 检查告警接收链路

- 目的：确保告警能到达人。
- 操作：在 Grafana/Alertmanager 测试告警或 Zabbix 发送测试短信/邮件，确认值班手机收到。
- 预期结果：5 分钟内收到测试告警。

### 5.12 检查备份与保留期

- 目的：确认监控数据与配置有备份。
- 操作：`ls -lh /backup/prometheus/ /backup/zabbix/ | tail`；查看最近备份时间与保留策略。
- 预期结果：最近备份 <24 小时，保留 ≥30 天。

## 6 验证方法

1. 重新执行 5.1–5.8 关键命令，全部符合预期；
2. Grafana 核心面板（主机总览、MySQL、Redis、Nginx）数据刷新时间 <2 分钟；
3. 抽查 1 条告警规则在 Prometheus Rules 页状态为 `firing/inactive` 正常。

## 7 回滚/恢复方法

巡检一般只读；如误重启服务：`systemctl start <服务名>` 并确认端口恢复；如误改配置：从 `/backup/` 恢复配置后 `systemctl restart`，并用 `promtool check config` 验证。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| Targets down | 5.9 重启 Exporter，仍 down 按 OPS-INC-004 排查 |
| 磁盘 >90% | 清理旧 TSDB 块 / 扩容，按 OPS-SRV-004 |
| 告警收不到 | 检查 Alertmanager 接收器与网关，按 OPS-MON-002/003 |
| Grafana 500 | 查 `journalctl -u grafana-server`，重启并复核 |

## 9 注意事项

- 巡检只读优先，重启/改配置须先备份、走变更单、双人复核；
- 阈值量化：磁盘 >80% 告警、>90% 立即处理；CPU/内存持续 >85% 5 分钟记异常；
- 巡检结果当日归档，异常项次日复查。

## 10 执行记录模板

| 执行人 | 执行时间 | 主机/系统 | 检查项 | 结果（正常/异常） | 异常描述 | 审批人 |
|---|---|---|---|---|---|---|
|  | 2026-12-30 09:00 |  | 12 项 |  |  |  |

## 11 相关 SOP 链接

- OPS-MON-002 告警规则新增与调整
- OPS-MON-003 告警分级与值班响应
- OPS-MON-004 Prometheus + Grafana 部署与维护
- OPS-MON-005 Zabbix 部署与维护
- OPS-SRV-001 Linux 服务器日常巡检
- OPS-INC-004 故障定位通用方法
