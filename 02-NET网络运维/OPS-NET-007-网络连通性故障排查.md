# OPS-NET-007 网络连通性故障排查 SOP（Ping / 路由 / 端口）

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-NET-007 |
| 文档名称 | 网络连通性故障排查 SOP（Ping / 路由 / 端口） |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用环境 | Linux Rocky 9 / Ubuntu 22.04、Windows Server 2019/2022、华为/华三/思科交换机、云 VPC、Nginx/负载均衡 |

---

## 1. 目的

规范网络不通、延迟高、端口不通的排查流程，按“本机网卡 → 路由 → 网关 → 对端 → 防火墙 → 服务进程”逐层定位，保障故障定位时间 ≤ 30 分钟、恢复时间 ≤ 60 分钟。

## 2. 适用范围

适用于服务器、办公终端与云主机之间的 Ping 不通、路由缺失、端口不通、DNS 解析失败、HTTP 超时等连通性故障；不包含 DNS 变更（见 OPS-NET-004）、VPN 隧道故障（见 OPS-NET-005）与带宽不足（见 OPS-NET-006）。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师（执行人） | 按本 SOP 逐层排查并记录结果 |
| 网络工程师 | 处理交换机/路由器/网关级故障 |
| 运维主管（审核人） | 确认恢复并审批重大处置 |
| 业务负责人 | 确认业务影响范围与恢复标准 |

## 4. 前置条件

- **账号**：Linux `root`/`ops` 账号（sudo）、Windows 管理员账号、交换机管理员账号。
- **工具**：`ping`、`mtr`、`traceroute`、`ip route`、`ss`、`netstat`、`curl`、`telnet`/`nc`、`dig`、`nslookup`、`tcpdump`、`ethtool`。
- **备份**：记录故障前路由表与网卡状态：`ip route > /backup/route.$(date +%F)`。
- **变更单**：非紧急修复须有变更单号；紧急修复可先行后补单。
- **窗口**：故障处理可随时执行，修复后 30 分钟内评估。

## 5. 操作步骤

### 步骤 1：确认故障现象与范围

- **目的**：明确是单机、单网段还是全网不通，记录时间、影响服务与业务。
- **预期结果**：故障范围明确，业务影响等级（P0/P1/P2）判定。

### 步骤 2：检查本机网卡与 IP

- **命令**：

```bash
ip addr show
ip link show
ethtool eth0 | grep -E 'Speed|Link detected'
```

- **预期结果**：网卡 `UP`，IP 配置正确，`Link detected: yes`，协商速率 ≥ 1000 Mbps。

### 步骤 3：Ping 本机与网关

- **命令**：

```bash
ping -c 5 127.0.0.1
ping -c 5 <网关IP>
ping -c 5 8.8.8.8
```

- **预期结果**：本机与网关丢包率 0%，延迟 ≤ 5 ms；外网 IP 丢包率 ≤ 1%，延迟 ≤ 100 ms。

### 步骤 4：检查路由表

- **命令**：

```bash
ip route show
ip route get <目标IP>
route -n   # 旧版
```

- **预期结果**：默认路由 `default via <网关>` 存在；目标 IP 经正确网关转发；无重复或错误路由。

### 步骤 5：逐跳追踪

- **命令**：

```bash
mtr -n -c 10 <目标IP>
traceroute -n -m 20 <目标IP>
```

- **预期结果**：每跳丢包率 ≤ 1%，延迟 ≤ 100 ms；若某跳后无响应，故障在该跳之后设备。

### 步骤 6：检查端口监听与连通

- **命令**：

```bash
ss -lntup | grep -E ':80|:443|:22|:3306'
nc -vz -w 3 <目标IP> <端口>
curl -v --connect-timeout 5 https://<目标IP> | head -20
```

- **预期结果**：服务端口 `LISTEN` 且进程正常；`nc` 显示 `succeeded`；`curl` 返回 200，连接耗时 ≤ 3 秒。

### 步骤 7：检查防火墙与安全组

- **命令**：

```bash
iptables -L -n -v | head -30
nft list ruleset | head -50
# 云安全组：控制台查看入方向放行端口与源网段
```

- **预期结果**：相关端口放行且源网段正确；安全组状态为“允许”。

### 步骤 8：检查 DNS 解析

- **命令**：

```bash
dig <域名> A +short
nslookup <域名> 223.5.5.5
cat /etc/resolv.conf
```

- **预期结果**：返回正确 IP；`/etc/resolv.conf` DNS 服务器可达，解析耗时 ≤ 200 ms。

### 步骤 9：抓包确认流量

- **命令**：

```bash
tcpdump -i eth0 -nn -c 20 'host <目标IP> and tcp port <端口>'
```

- **预期结果**：能看到 SYN 与 SYN-ACK；若只有 SYN 无回复，故障在对端或防火墙。

### 步骤 10：Windows 端排查

- **命令**：

```powershell
Test-NetConnection -ComputerName <目标IP> -Port <端口>
ipconfig /all
route print -4
```

- **预期结果**：`TcpTestSucceeded : True`；网关与 DNS 配置正确；路由表无异常。

## 6. 验证方法

1. `ping` 目标：丢包率 ≤ 1%，延迟 ≤ 100 ms。
2. `mtr` 全跳丢包率 ≤ 1%。
3. `nc -vz` 端口连通，`curl` 返回 200。
4. `ss -lntup` 显示服务监听，防火墙放行正确。

## 7. 回滚/恢复

1. 恢复原路由：`ip route add default via <原网关>` 或导入备份路由表。
2. 恢复网卡：`ip link set eth0 up`，`dhclient eth0` 或静态 IP 配置。
3. 恢复防火墙：`iptables-restore < /backup/iptables.rules`。
4. 验证 `ping`、`nc`、`curl` 全部恢复；回滚应在 15 分钟内完成。

## 8. 异常处理

| 异常现象 | 处理方法 |
|---|---|
| Ping 网关不通 | 检查网卡、线缆、交换机端口状态 `display interface` |
| Ping 外网不通但网关通 | 检查默认路由、NAT 与出口防火墙 |
| 端口不通但 Ping 通 | 检查服务进程、防火墙与安全组 |
| `mtr` 某跳丢包 100% | 联系运营商/上级设备，切换备用链路 |
| DNS 解析失败 | 按 OPS-NET-004 切换备用 DNS 服务器 |
| 仅 Windows 不通 | 检查 Windows 防火墙与代理设置 |

## 9. 注意事项

- 排查顺序不可颠倒：先本机、再网关、再路由、再端口、再防火墙。
- 每次修复后必须重新验证，禁止凭经验判定恢复。
- 抓包时记录接口与过滤条件，避免误判。
- 生产环境禁止随意删除默认路由，操作前备份 `ip route`。
- 故障后 24 小时内完成复盘并更新知识库。

## 10. 执行记录模板

| 字段 | 内容 |
|---|---|
| 执行日期 | 2026-12-30 |
| 故障现象/影响范围 | |
| 排查层次（网卡/路由/端口/防火墙） | |
| 定位结果 | |
| 修复方法 | |
| 执行人 | |
| 验证结果（ping/nc/curl） | |
| 审核人签字 | |

## 11. 相关 SOP 链接

- [OPS-NET-004 DNS 解析新增、变更与故障处理](OPS-NET-004-DNS解析新增变更与故障处理.md)
- [OPS-NET-005 VPN 配置与故障处理](OPS-NET-005-VPN配置与故障处理.md)
- [OPS-NET-006 带宽不足与流量突增处理](OPS-NET-006-带宽不足与流量突增处理.md)
- [OPS-NET-002 防火墙规则新增、变更与审计](OPS-NET-002-防火墙规则新增、变更与审计.md)
- [OPS-NET-001 网络日常巡检](OPS-NET-001-网络日常巡检.md)
