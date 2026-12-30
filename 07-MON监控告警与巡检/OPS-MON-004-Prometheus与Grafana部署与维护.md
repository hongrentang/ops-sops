# OPS-MON-004 Prometheus + Grafana 部署与维护 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-MON-004 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Prometheus 2.5x、Grafana 10/11、Alertmanager、node_exporter、mysqld_exporter、blackbox_exporter、Linux Rocky/CentOS Stream 9 / Ubuntu 22.04 |

## 1 目的

规范 Prometheus + Grafana 的部署、升级、备份与日常维护，保证采集、存储、展示与告警链路稳定可用。

## 2 适用范围

适用于新建监控节点、版本升级、磁盘扩容、TSDB 保留期调整、Grafana 面板与数据源维护。不含告警规则定义（OPS-MON-002）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 部署、升级、备份、维护 |
| 运维主管 | 审批升级与扩容变更 |
| DBA / 应用负责人 | 提供 MySQL/Redis 等 Exporter 账号 |

## 4 前置条件

- 账号：root / sudo；Grafana Admin；MySQL 监控只读账号（如 `prometheus@'%'` 仅 SELECT）。
- 工具：`promtool`、`amtool`、curl、Git（面板与规则版本管理）。
- 备份：升级前备份 `/etc/prometheus`、`/var/lib/prometheus`（或快照）、Grafana 数据库与面板 JSON；保留 ≥30 天。
- 变更单：OPS-REL-001；窗口：工作日 10:00–16:00，避开业务高峰；升级与重启双人复核。

## 5 操作步骤

### 5.1 准备主机与目录

- 目的：部署前置就绪。
- 操作（Rocky/CentOS Stream 9）：

```bash
dnf install -y tar gzip
mkdir -p /etc/prometheus/rules /var/lib/prometheus /backup/prometheus
useradd -M -s /sbin/nologin prometheus
chown -R prometheus:prometheus /var/lib/prometheus /etc/prometheus
```

- 预期结果：目录与用户就绪，磁盘剩余 >50GB。

### 5.2 安装 Prometheus

- 目的：部署核心采集器。
- 操作：下载官方发布包（示例 v2.55.0），解压安装：

```bash
curl -LO https://github.com/prometheus/prometheus/releases/download/v2.55.0/prometheus-2.55.0.linux-amd64.tar.gz
tar xzf prometheus-2.55.0.linux-amd64.tar.gz
cp prometheus-2.55.0.linux-amd64/prometheus /usr/local/bin/
cp prometheus-2.55.0.linux-amd64/promtool /usr/local/bin/
```

- 预期结果：`prometheus --version` 显示 2.55.0。

### 5.3 编写 prometheus.yml

- 目的：定义 scrape 与告警。
- 操作：编写 `/etc/prometheus/prometheus.yml`（示例）：

```yaml
global: { scrape_interval: 15s, evaluation_interval: 15s }
alerting:
  alertmanagers: [ { static_configs: [ { targets: [ '127.0.0.1:9093' ] } ] } ]
rule_files: [ "/etc/prometheus/rules/*.yml" ]
scrape_configs:
  - job_name: prometheus
    static_configs: [ { targets: [ '127.0.0.1:9090' ] } ]
  - job_name: node
    static_configs: [ { targets: [ '10.0.0.11:9100' ] } ]
```

- 预期结果：`promtool check config /etc/prometheus/prometheus.yml` 为 `SUCCESS`。

### 5.4 创建 systemd 服务并启动

- 目的：开机自启、守护运行。
- 操作：创建 `/etc/systemd/system/prometheus.service`（`ExecStart=/usr/local/bin/prometheus --config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/var/lib/prometheus --storage.tsdb.retention.time=30d`），然后：

```bash
systemctl daemon-reload
systemctl enable --now prometheus
curl -s http://127.0.0.1:9090/-/healthy
```

- 预期结果：`Prometheus is Healthy`，Targets 页可见。

### 5.5 部署 node_exporter 与 Exporters

- 目的：采集主机与中间件指标。
- 操作：各被监控主机安装 node_exporter（9100）、mysqld_exporter（9104）、blackbox_exporter（9115），按 5.4 方式建服务；Prometheus 中新增对应 `job_name`。
- 预期结果：所有目标 `up`，`up` 指标为 1。

### 5.6 部署 Alertmanager

- 目的：告警路由与通知。
- 操作：安装 alertmanager 二进制，配置 `/etc/prometheus/alertmanager.yml`（receiver 指向企业微信/短信网关），建服务监听 9093。
- 预期结果：`amtool check-config` 通过，`/-/healthy` 正常。

### 5.7 部署 Grafana

- 目的：可视化与面板。
- 操作（Rocky）：

```bash
dnf install -y grafana   # 官方仓库
systemctl enable --now grafana-server
curl -s http://127.0.0.1:3000/api/health
```

- 预期结果：HTTP 200；添加 Prometheus 数据源，导入核心面板（主机总览、MySQL、Redis、Nginx）。

### 5.8 配置 TSDB 保留与磁盘

- 目的：防止磁盘满。
- 操作：按数据量设置保留期（默认 30d），磁盘 >80% 告警、>90% 扩容；定期 `du -sh /var/lib/prometheus` 观察增长。
- 预期结果：保留期与磁盘阈值写入 OPS-MON-002 告警规则。

### 5.9 升级 Prometheus / Grafana

- 目的：打补丁与新功能。
- 操作：备份配置与数据 → 停服务 → 替换二进制/包 → `promtool check config` → 启动 → 验证 Targets 与面板。
- 预期结果：版本升级成功，数据无丢失，采集恢复 <5 分钟。

### 5.10 备份与恢复验证

- 目的：保证可恢复。
- 操作：`tar czf /backup/prometheus/$(date +%F).tar.gz /etc/prometheus /var/lib/prometheus`；每月在预发恢复一次验证。
- 预期结果：备份 <24 小时，恢复演练通过。

## 6 验证方法

1. `curl http://127.0.0.1:9090/-/healthy` 与 Grafana `/api/health` 均正常；
2. Targets 全部 `up`，Grafana 面板数据刷新 <2 分钟；
3. 触发一条测试告警，Alertmanager 送达。

## 7 回滚/恢复方法

```bash
systemctl stop prometheus
cp -a /backup/prometheus/<日期>/etc/prometheus/* /etc/prometheus/
systemctl start prometheus
```

升级回滚：恢复旧二进制与旧配置，`systemctl start prometheus` 后验证。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| Targets down | 查 Exporter 服务与防火墙，按 OPS-MON-001 5.9 |
| 磁盘 >90% | 缩短保留期或扩容，按 OPS-SRV-004 |
| 配置加载失败 | `promtool check config` 定位，恢复备份 |
| Grafana 500 | `journalctl -u grafana-server`，重启并复核 |

## 9 注意事项

- 升级前备份、走变更单、双人复核；保留期与磁盘阈值量化（>80% 告警、>90% 处理）；
- Exporter 账号最小权限；面板 JSON 入 Git 版本管理；
- scrape_interval 不小于 15s，避免采集过载。

## 10 执行记录模板

| 执行人 | 执行时间 | 主机/系统 | 操作类型（部署/升级/维护） | 版本 | 结果 | 异常 | 审批人 |
|---|---|---|---|---|---|---|---|
|  | 2026-12-30 10:00 |  |  |  |  |  |  |

## 11 相关 SOP 链接

- OPS-MON-001 监控体系日常巡检
- OPS-MON-002 告警规则新增与调整
- OPS-MON-003 告警分级与值班响应
- OPS-MON-006 日志采集（ELK / Loki）配置
- OPS-REL-001 变更申请与审批流程
