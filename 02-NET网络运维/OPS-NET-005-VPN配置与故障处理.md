# OPS-NET-005 VPN 配置与故障处理 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-NET-005 |
| 文档名称 | VPN 配置与故障处理 SOP |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用环境 | OpenVPN、WireGuard、IPsec、云厂商 VPN 网关、Linux Rocky 9 / Ubuntu 22.04、Windows Server 2019/2022 |

---

## 1. 目的

规范站点到站点（Site-to-Site）与远程接入（Remote Access）VPN 的新建、变更与故障处理，保障隧道建立成功率 100%、隧道延迟 ≤ 80 ms、丢包率 ≤ 1%，并确保 VPN 断开后业务自动切换至备用链路。

## 2. 适用范围

适用于公司总部与分支、云 VPC 与本地机房之间的 IPsec/WireGuard VPN，以及员工远程接入 OpenVPN/WireGuard；不包含防火墙规则变更（见 OPS-NET-002）与端口开放申请（见 OPS-NET-009）。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师（执行人） | 配置、测试 VPN 隧道，处理一般隧道故障 |
| 网络工程师 | 设计 VPN 拓扑，维护网关与密钥 |
| 运维主管（审核人） | 审批 VPN 变更，确认密钥保管 |
| 安全工程师 | 审核加密算法、密钥周期与访问策略 |

## 4. 前置条件

- **账号**：VPN 网关管理员账号、Linux `root`/`ops` 账号（sudo）、云厂商控制台账号。
- **工具**：`ping`、`ip route`、`ss`、`wg`、`openvpn`、`strongSwan`/`charon`、`tcpdump`、`curl`、云厂商 VPN 控制台。
- **备份**：变更前备份网关配置与证书/密钥（存放于加密保险柜，权限 600）。
- **变更单**：生产 VPN 变更须有变更单号；密钥更换须提前 7 天通知。
- **窗口**：非紧急变更在维护窗口执行；故障处理可随时执行并事后补单。

## 5. 操作步骤

### 步骤 1：确认拓扑与参数

- **目的**：明确两端公网 IP、内网网段、协议（IPsec/WireGuard/OpenVPN）、端口（UDP 500/4500、51820、1194）与加密算法（AES-256、SHA-256）。
- **预期结果**：参数表完整，两端网段无重叠，端口已在防火墙放行。

### 步骤 2：备份现有配置

- **命令**：

```bash
cp -a /etc/wireguard /backup/vpn/wg.$(date +%F)
cp -a /etc/ipsec.conf /etc/ipsec.secrets /backup/vpn/ipsec.$(date +%F)
```

- **预期结果**：备份文件存在且非空。

### 步骤 3：配置 WireGuard（示例）

- **命令**：

```bash
wg genkey | tee /etc/wireguard/server.key | wg pubkey > /etc/wireguard/server.pub
cat > /etc/wireguard/wg0.conf <<'EOF'
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = <服务端私钥>
[Peer]
PublicKey = <对端公钥>
AllowedIPs = 10.9.0.0/24
PersistentKeepalive = 25
EOF
systemctl enable --now wg-quick@wg0
```

- **预期结果**：`wg show` 显示接口 `wg0` 已启动，`ss -lntup | grep 51820` 监听正常。

### 步骤 4：配置 IPsec（strongSwan 示例）

- **操作**：编辑 `/etc/ipsec.conf`（conn 定义、左/右网段、IKEv2、AES256GCM16）与 `/etc/ipsec.secrets`（PSK）；执行 `ipsec reload`。
- **预期结果**：`ipsec status` 显示 `ESTABLISHED`，`ipsec statusall` 无报错。

### 步骤 5：配置 OpenVPN（远程接入）

- **命令**：

```bash
openvpn --config /etc/openvpn/server.conf --daemon
ss -lntup | grep 1194
```

- **预期结果**：服务端监听 UDP 1194；客户端连接后 `ifconfig tun0` 显示虚拟网卡，`ip route` 出现 `10.8.0.0/24 via tun0`。

### 步骤 6：验证隧道连通性

- **命令**：

```bash
ping -c 5 10.9.0.1
wg show wg0          # 检查 latest handshake ≤ 60 秒
ip route get 10.9.0.1
curl -sI --interface tun0 https://内网服务地址 | head -n 1
```

- **预期结果**：丢包率 ≤ 1%，延迟 ≤ 80 ms；`handshake` 在 60 秒内；`curl` 返回 200。

### 步骤 7：验证路由与防火墙

- **命令**：

```bash
ip route show table all | grep -E '10\.9\.0\.0|default'
iptables -L -n -v | grep -E '10\.9\.0\.0|ESTABLISHED'
nft list ruleset | grep -E '10\.9\.0\.0'
```

- **预期结果**：内网网段经 VPN 接口路由；防火墙放行对应网段与 ESTABLISHED 状态。

### 步骤 8：云厂商 VPN 网关配置

- **操作**：云控制台 → VPN 网关 → 新建 VPN 连接 → 填写对端网关 IP、内网网段、IKE 协商参数（AES-256、SHA-256、DH Group 14）、BGP 或静态路由 → 保存并等待状态变为“已连接”。
- **预期结果**：控制台显示连接状态“已连接”，`ping` 对端内网 IP 丢包率 ≤ 1%。

### 步骤 9：验证加密与密钥周期

- **命令**：

```bash
wg show wg0 | grep -E 'endpoint|allowed ips'
ipsec status | grep -E 'AES|SHA'
```

- **预期结果**：算法为 AES-256/SHA-256；密钥有效期 ≤ 90 天，到期前 7 天提醒更换。

### 步骤 10：故障处理

- **命令**：

```bash
wg show wg0
journalctl -u wg-quick@wg0 -n 30 --no-pager
ipsec statusall
tcpdump -i eth0 udp port 500 or 4500 -n -c 20
```

- **预期结果**：定位到握手过期、PSK 错误、端口未放行或路由缺失；修复后 `ping` 恢复，`handshake` 刷新。

## 6. 验证方法

1. `wg show` / `ipsec status` 显示隧道 ESTABLISHED，handshake ≤ 60 秒。
2. `ping` 对端内网 IP：丢包率 ≤ 1%，延迟 ≤ 80 ms。
3. `curl` 经 VPN 访问内网服务返回 200。
4. 云控制台 VPN 连接状态为“已连接”。

## 7. 回滚/恢复

1. 恢复步骤 2 备份的配置文件，`systemctl restart wg-quick@wg0` 或 `ipsec reload`。
2. 云厂商控制台将 VPN 连接删除并按备份参数重建。
3. 验证 `ping` 恢复、隧道状态 ESTABLISHED；回滚应在 15 分钟内完成。

## 8. 异常处理

| 异常现象 | 处理方法 |
|---|---|
| 隧道建立后立即断开 | 检查 PSK、私钥、AllowedIPs 与防火墙 ESTABLISHED |
| `handshake` 超过 60 秒 | 检查 NAT、UDP 51820 放行，重启 `wg-quick@wg0` |
| `ipsec status` 显示 `CONNECTING` | 检查 UDP 500/4500、IKE 参数与对端网关 IP |
| VPN 通但内网不通 | 检查 `ip route`、路由表与防火墙放行网段 |
| 客户端连上无流量 | 检查 `tun0` 路由与 DNS 服务器设置 |

## 9. 注意事项

- 私钥与 PSK 权限设为 600，存放于加密保险柜，禁止明文发邮件。
- 密钥与证书有效期 ≤ 90 天，到期前 7 天更换并双端同步。
- VPN 变更后至少保留 24 小时观察期，记录在案。
- 远程接入 VPN 须启用 MFA，空闲超时 ≤ 30 分钟自动断开。
- 禁止在业务高峰更换主 VPN 隧道，须保留备用隧道。

## 10. 执行记录模板

| 字段 | 内容 |
|---|---|
| 执行日期 | 2026-12-30 |
| 变更单号 | CHG-____ |
| VPN 类型/隧道名称 | |
| 两端 IP 与内网网段 | |
| 协议/端口/算法 | |
| 执行人 | |
| 验证结果（ping/handshake） | |
| 审核人签字 | |

## 11. 相关 SOP 链接

- [OPS-NET-002 防火墙规则新增、变更与审计](OPS-NET-002-防火墙规则新增、变更与审计.md)
- [OPS-NET-007 网络连通性故障排查](OPS-NET-007-网络连通性故障排查.md)
- [OPS-NET-008 交换机/路由器配置备份与恢复](OPS-NET-008-交换机-路由器配置备份与恢复.md)
- [OPS-NET-009 端口与服务开放申请](OPS-NET-009-端口与服务开放申请.md)
- [OPS-SEC-001 服务器安全加固基线](../10-SEC安全运维/OPS-SEC-001-服务器安全加固基线.md)
