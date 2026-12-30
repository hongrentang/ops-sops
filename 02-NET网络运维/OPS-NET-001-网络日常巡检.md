# OPS-NET-001 网络日常巡检 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-NET-001 |
| 文档名称 | 网络日常巡检 SOP |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每日 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用环境 | Rocky Linux 9 / CentOS Stream 9、Ubuntu 22.04、Windows Server 2019/2022、华为/华三/思科交换机与路由器、Nginx 负载均衡、云 SLB、Prometheus/Grafana |

---

## 1. 目的

每日对核心交换机、汇聚交换机、出口路由器/防火墙、负载均衡、DNS 与服务器网卡状态进行巡检，量化发现丢包、链路抖动、带宽饱和、端口错误、配置漂移与服务异常，在故障影响业务前完成告警与处置，保障网络可用性 ≥ 99.9%。

## 2. 适用范围

适用于生产办公网、服务器区、数据中心汇聚/接入层及云 VPC 网络的日常巡检；不包含防火墙规则变更（见 OPS-NET-002）、负载均衡变更（见 OPS-NET-003）与连通性故障深度排查（见 OPS-NET-007）。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师（执行人） | 按本 SOP 执行巡检，记录指标，处理一般异常并上报 |
| 网络工程师 | 处理链路、设备级异常，确认阈值告警处置 |
| 运维主管（审核人） | 复核巡检记录与异常闭环，审批重大处置 |

## 4. 前置条件

- **账号**：Linux `ops` 账号（sudo 权限）、设备只读账号（`view`/`monitor`）、Windows Server 管理员账号；堡垒机登录并记录会话。
- **工具**：SSH 客户端、PuTTY/SecureCRT、SNMP 客户端（`snmpwalk`）、`ip`/`ss`/`ethtool`/`ping`/`mtr`、`iperf3`、Prometheus/Grafana、交换机 Web/CLI。
- **备份**：巡检前确认前一日设备配置备份存在（见 OPS-NET-008），备份文件时间戳应在 24 小时内。
- **变更单**：当日无未登记变更时方可判定“配置漂移”；有变更时需核对变更单号。
- **窗口**：每日 09:00–10:00 执行；只读巡检不需维护窗口，任何写操作须另行走变更。

## 5. 操作步骤

巡检共 12 个检查项，每项含目的、命令/操作、预期结果；任一阈值超标须在记录中标注并按第 8 节处置。

### 步骤 1：核心/汇聚设备运行状态检查

- **目的**：确认设备无重启、无 CPU/内存过载、无风扇电源告警。
- **命令/操作**：

```bash
# 华为 VRP 示例（思科/华三命令见设备手册，含义相同）
display version
display device
display cpu-usage
display memory-usage
```

- **预期结果**：设备 UpTime 正常（无非计划重启）；CPU 利用率 < 80%（持续 5 分钟）；内存利用率 < 85%；风扇/电源状态均为 `Normal`。

### 步骤 2：接口状态与错误计数检查

- **目的**：发现端口 down、CRC/丢包/错误帧突增。
- **命令/操作**：

```bash
display interface brief
display interface GigabitEthernet0/0/1 | include "input|output|error|drop"
# Linux 网卡错误计数
ip -s link show eth0
ethtool eth0
```

- **预期结果**：所有业务端口 `up` 且协商速率/双工与规划一致（如 10G 全双工）；`inErrors/outErrors`、`CRC` 增量为 0 或 24 小时增量 < 100；丢包率 < 0.1%。

### 步骤 3：链路连通性与丢包检查

- **目的**：验证出口、上下游链路与关键服务器连通。
- **命令/操作**：

```bash
ping -c 100 -i 0.2 8.8.8.8
ping -c 100 -i 0.2 <核心交换机管理IP>
mtr --report-wide --report-cycles 20 <关键服务器IP>
```

- **预期结果**：丢包率 < 1%；RTT 平均值 < 50ms（同城）/ < 150ms（跨地域）；`mtr` 无单跳丢包 > 5%。

### 步骤 4：路由表与默认网关检查

- **目的**：确认路由未漂移、默认网关可达。
- **命令/操作**：

```bash
# Linux
ip route show
ip route get 8.8.8.8
# Windows Server (PowerShell)
Get-NetRoute -DestinationPrefix '0.0.0.0/0'
Test-NetConnection -ComputerName 8.8.8.8 -InformationLevel Detailed
```

- **预期结果**：默认路由指向规划网关；`ip route get` 的出口接口与规划一致；无重复/黑洞路由。

### 步骤 5：带宽利用率检查

- **目的**：发现出口/业务链路带宽饱和（阈值：>80% 告警，>90% 处理）。
- **命令/操作**：

```bash
# Linux 实时速率
sar -n DEV 1 5 | grep -E "eth0|IFACE"
# 或查看 Grafana: 接口 In/Out 速率面板，取 5 分钟均值
# iperf3 抽测（维护窗口外仅做只读速率查看，不做压测）
iperf3 -c <对端IP> -t 10
```

- **预期结果**：出口与核心上行 5 分钟均值利用率 < 80%；单接口峰值 < 90%；`iperf3` 实测速率 ≥ 线路速率的 70%。

### 步骤 6：ARP 表与 MAC 地址表检查

- **目的**：发现 ARP 欺骗、网关 MAC 跳变、端口 MAC 漂移。
- **命令/操作**：

```bash
ip neigh show | head -20
# 交换机
display arp interface GigabitEthernet0/0/1
display mac-address interface GigabitEthernet0/0/1
```

- **预期结果**：网关 IP 的 MAC 与昨日一致；无 `FAILED`/`INCOMPLETE` 状态超过 5 条；业务端口 MAC 数与规划一致。

### 步骤 7：DNS 解析检查

- **目的**：确认内网/公网 DNS 可用且解析正确。
- **命令/操作**：

```bash
dig @<内网DNS> www.example.com +short
dig @223.5.5.5 www.example.com +short
nslookup <关键域名> <内网DNS>
```

- **预期结果**：解析耗时 < 200ms；返回 IP 与 OPS-NET-004 记录一致；无 `SERVFAIL`/`NXDOMAIN`。

### 步骤 8：防火墙与负载均衡状态检查

- **目的**：确认防火墙 HA、SLB/Nginx 健康检查无异常。
- **命令/操作**：

```bash
# Linux firewalld
firewall-cmd --state
firewall-cmd --list-all
# Nginx 负载均衡
nginx -t && systemctl status nginx --no-pager
curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" http://<VIP>/
# 云 SLB：控制台查看监听器健康检查，全部后端为 healthy
```

- **预期结果**：防火墙 `running`，HA 为 `Active/Standby` 正常；Nginx 配置测试通过且服务 `active`；SLB 后端全部 `healthy`，无 `unhealthy`。

### 步骤 9：VPN 隧道状态检查

- **目的**：确认 VPN 隧道建立且流量正常。
- **命令/操作**：

```bash
# OpenVPN / WireGuard 示例
wg show
systemctl status wg-quick@wg0 --no-pager
# 或查看设备：display ipsec sa / display ike sa
```

- **预期结果**：隧道状态 `up`，握手时间 < 180s（WireGuard），无 `down` 告警。

### 步骤 10：系统日志与告警检查

- **目的**：发现链路 flap、配置变更、SNMP trap 告警。
- **命令/操作**：

```bash
journalctl -u NetworkManager --since "24 hours ago" --no-pager | grep -iE "down|up|link"
# 设备日志
display logbuffer | include "Link|Warning|Error"
# Grafana：查看当日网络告警面板，确认 P0/P1 告警已闭环
```

- **预期结果**：无非计划 `Link Down`；告警总数与已闭环数一致，未闭环 P0 告警为 0。

### 步骤 11：服务器网卡与队列检查（抽样 3 台核心服务器）

- **目的**：发现网卡队列丢包、协商速率异常。
- **命令/操作**：

```bash
ethtool eth0 | grep -E "Speed|Duplex|Link detected"
cat /proc/net/dev
ss -s
```

- **预期结果**：`Link detected: yes`，速率与交换机端口一致；`ss -s` 的 TCP `established` 数无异常突增（较昨日 ±50% 以内）。

### 步骤 12：汇总与记录

- **目的**：形成可追溯巡检记录并闭环异常。
- **命令/操作**：将 12 项结果填入第 10 节表格；超阈值项拍照/截图附 Grafana 链接，异常项按第 8 节建单跟踪。
- **预期结果**：记录完整，异常项有负责人与预计关闭时间。

## 6. 验证方法

- 随机抽查 3 台服务器 `ping` 网关与外网，丢包率 < 1%。
- 在 Grafana 核对巡检时段接口利用率曲线与记录一致。
- 审核人抽查 1 台设备 `display interface brief` 与记录一致。

## 7. 回滚/恢复方法

巡检为只读操作，一般无回滚。若步骤中误改配置：立即按 OPS-NET-008 从备份恢复配置，并执行 `save` 前双人复核；若误重启服务：`systemctl restart <服务>` 后复测连通性。

## 8. 异常处理

| 异常 | 处理 |
|---|---|
| 丢包率 ≥ 1% 或接口错误增量 > 100 | 按 OPS-NET-007 排查；确认链路/光模块，必要时更换端口 |
| 带宽利用率 > 80% 持续 5 分钟 | 记录峰值，按 OPS-NET-006 处理；>90% 立即升级 |
| CPU > 80% 或内存 > 85% 持续 5 分钟 | 查 `display cpu-usage` 进程，联系网络工程师 |
| 网关 MAC 跳变 | 怀疑 ARP 欺骗，查 OPS-NET-002 防火墙/端口安全，隔离端口 |
| DNS 解析失败 | 按 OPS-NET-004 故障处理 |
| SLB 后端 unhealthy | 检查后端服务器与健康检查路径，按 OPS-NET-003 处理 |

## 9. 注意事项

- 巡检全程只读，禁止在巡检中执行 `save`、改速率、改路由等写操作。
- 阈值判定以“持续 5 分钟”为准，单点尖峰仅记录不升级。
- 设备账号密码不得写入记录明文，记录中只写账号名。
- 巡检结果当日 12:00 前提交运维主管，未闭环异常须在交接班中说明。

## 10. 执行记录模板

| 执行人 | 执行时间 | 主机/设备 | 检查项数 | 结果（正常/异常） | 异常描述 | 审批人 |
|---|---|---|---|---|---|---|
|  | 2026-12-30 09:00 | 核心交换机 CORE-SW-01 | 12 |  |  |  |

## 11. 相关 SOP 链接

- OPS-NET-002 防火墙规则新增、变更与审计
- OPS-NET-003 负载均衡（LVS / Nginx / 云 SLB）配置与变更
- OPS-NET-004 DNS 解析新增、变更与故障处理
- OPS-NET-006 带宽不足与流量突增处理
- OPS-NET-007 网络连通性故障排查
- OPS-NET-008 交换机 / 路由器配置备份与恢复
- OPS-SRV-001 Linux 服务器日常巡检
- OPS-MON-001 监控体系日常巡检
