# OPS-NET-006 带宽不足与流量突增处理 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-NET-006 |
| 文档名称 | 带宽不足与流量突增处理 SOP |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用环境 | Linux Rocky 9 / Ubuntu 22.04、云厂商带宽计费、交换机 CLI、Prometheus/Grafana、iperf3、vnStat、iftop |

---

## 1. 目的

规范出口带宽不足与流量突增（DDoS、业务洪峰、误配置）的定位与处置，保障出口利用率 ≤ 80%、业务延迟 ≤ 200 ms、丢包率 ≤ 1%，并在 30 分钟内完成降载或扩容。

## 2. 适用范围

适用于机房出口、云厂商公网带宽、服务器网卡带宽的不足与突增处理，包括流量分析、限速、CDN 卸载与带宽扩容；不包含 CDN 配置（见 OPS-NET-010）与连通性故障排查（见 OPS-NET-007）。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师（执行人） | 采集流量数据、定位 Top 源、执行限速与降载 |
| 网络工程师 | 扩容带宽、配置 QoS 与限速策略 |
| 运维主管（审核人） | 审批带宽扩容与临时限速，确认恢复 |
| 业务负责人 | 确认业务洪峰来源与降级方案 |

## 4. 前置条件

- **账号**：Linux `root`/`ops` 账号（sudo）、云厂商控制台账号、交换机管理员账号。
- **工具**：`vnstat`、`iftop`、`nload`、`ss`、`iperf3`、`tcpdump`、Grafana、云厂商流量监控。
- **备份**：记录扩容前带宽规格、当前利用率与 Top 5 流量源。
- **变更单**：带宽扩容与 QoS 变更须有变更单号；紧急限速可先行后补单。
- **窗口**：扩容在维护窗口执行；紧急限速可随时执行，30 分钟内评估效果。

## 5. 操作步骤

### 步骤 1：确认告警阈值

- **目的**：确认出口利用率是否持续超过 80%（5 分钟）或丢包率超过 1%。
- **命令**：

```bash
vnstat -i eth0
vnstat -h -i eth0
```

- **预期结果**：记录当前速率（Mbps）、峰值与利用率；利用率 ≥ 80% 持续 5 分钟触发处置。

### 步骤 2：查看实时流量

- **命令**：

```bash
nload -i eth0
iftop -i eth0 -n -t -s 5
```

- **预期结果**：识别 Top 5 流量源 IP 与端口；`iftop` 显示峰值速率，正常 ≤ 80% 带宽。

### 步骤 3：统计连接与协议分布

- **命令**：

```bash
ss -tn state established | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | sort -nr | head -10
ss -s
```

- **预期结果**：连接数 Top 10 源 IP；总连接数 ≤ 50000（普通服务器），异常突增需排查。

### 步骤 4：抓包确认流量类型

- **命令**：

```bash
tcpdump -i eth0 -nn -c 100 'tcp port 80 or tcp port 443'
tcpdump -i eth0 -nn -c 100 'udp port 53'
```

- **预期结果**：确认是 HTTP/HTTPS、DNS 洪泛还是 UDP 泛洪；记录源 IP 前缀。

### 步骤 5：定位应用日志

- **命令**：

```bash
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -nr | head -10
tail -f /var/log/nginx/access.log | grep -E 'GET|POST' | head -20
```

- **预期结果**：Top 10 请求源 IP 与请求路径；若为单个 IP 占流量 ≥ 30%，判定为异常源。

### 步骤 6：临时限速（iptables/nft）

- **命令**：

```bash
# 限制单源 IP 出站速率 10 Mbps（示例）
iptables -A OUTPUT -s <异常IP> -m limit --limit 10/mbit -j ACCEPT
# 或 nft
nft add rule inet filter output ip saddr <异常IP> limit rate 10 mbytes/minute drop
```

- **预期结果**：该源速率降至 ≤ 10 Mbps，出口利用率降至 ≤ 80%。

### 步骤 7：启用 CDN 与静态资源卸载

- **操作**：将静态资源域名切换至 CDN（见 OPS-NET-010），源站仅保留 API；刷新缓存后观察源站流量。
- **预期结果**：源站流量下降 ≥ 50%，出口利用率 ≤ 70%。

### 步骤 8：云厂商带宽扩容

- **操作**：云控制台 → ECS/带宽 → 变更带宽规格（如 10 Mbps → 100 Mbps）→ 确认生效；或开启弹性公网 IP（EIP）带宽峰值。
- **预期结果**：控制台显示新带宽，`iperf3 -c <对端> -t 30` 实测速率 ≥ 新带宽的 90%。

### 步骤 9：配置 QoS 限速

- **命令**：

```bash
tc qdisc add dev eth0 root handle 1: htb default 10
tc class add dev eth0 parent 1: classid 1:1 htb rate 100mbit ceil 100mbit
```

- **预期结果**：`tc -s qdisc show dev eth0` 显示队列正常，业务流量优先，突发流量被限速。

### 步骤 10：验证恢复

- **命令**：

```bash
vnstat -l -i eth0
ping -c 20 <目标IP> | tail -3
curl -sI https://业务域名 | head -n 1
```

- **预期结果**：出口利用率 ≤ 70%，`ping` 丢包率 ≤ 1%、延迟 ≤ 200 ms，`curl` 返回 200。

## 6. 验证方法

1. `vnstat -l` 显示出口速率 ≤ 带宽 70%。
2. `ping` 丢包率 ≤ 1%，延迟 ≤ 200 ms。
3. `curl` 返回 200，页面加载 ≤ 3 秒。
4. 云控制台带宽规格与实测 `iperf3` 速率一致（≥ 90%）。

## 7. 回滚/恢复

1. 删除临时限速规则：`iptables -D OUTPUT -s <异常IP> ...` 或 `nft delete rule ...`。
2. 恢复 QoS：`tc qdisc del dev eth0 root`。
3. 云带宽降回原规格；验证 `vnstat` 与 `ping` 恢复正常。

## 8. 异常处理

| 异常现象 | 处理方法 |
|---|---|
| 单 IP 流量占 ≥ 30% | 限速该 IP 至 10 Mbps，必要时封禁 |
| UDP 53 洪泛 | 防火墙限速 UDP 53 至 100 pps/IP |
| 业务洪峰流量正常 | 开启 CDN、扩容带宽、弹性扩容 |
| 限速后仍丢包 | 检查网卡协商速率 `ethtool eth0`，确认 ≥ 1000 Mbps |
| 云带宽已扩容仍慢 | 检查安全组、CDN 回源与服务器 CPU |

## 9. 注意事项

- 限速前记录原规则，限速后 30 分钟评估效果并记录。
- 扩容带宽须评估成本，临时扩容建议 7 天内降回。
- DDoS 攻击须同步联系云厂商高防与运营商清洗。
- 业务洪峰须提前做容量规划，避免重复扩容。
- 处置后至少保留 24 小时观察期，记录在案。

## 10. 执行记录模板

| 字段 | 内容 |
|---|---|
| 执行日期 | 2026-12-30 |
| 告警阈值/实际值 | |
| Top 流量源 IP | |
| 处置方法（限速/CDN/扩容） | |
| 扩容前 → 扩容后带宽 | |
| 执行人 | |
| 验证结果（vnstat/ping） | |
| 审核人签字 | |

## 11. 相关 SOP 链接

- [OPS-NET-001 网络日常巡检](OPS-NET-001-网络日常巡检.md)
- [OPS-NET-007 网络连通性故障排查](OPS-NET-007-网络连通性故障排查.md)
- [OPS-NET-010 CDN 配置与缓存刷新](OPS-NET-010-CDN配置与缓存刷新.md)
- [OPS-NET-002 防火墙规则新增、变更与审计](OPS-NET-002-防火墙规则新增、变更与审计.md)
- [OPS-MON-008 容量规划与扩容预警](../08-MON监控告警/OPS-MON-008-容量规划与扩容预警.md)
