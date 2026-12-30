# OPS-NET-009 端口与服务开放申请 SOP

| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-NET-009 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

本规程规范业务系统新增或变更网络端口、协议与服务开放的申请、审批、配置、验证与到期回收流程，降低未授权端口暴露、扫描风险与业务中断概率。

所有生产端口开放须经审批，临时开放最长不超过 30 天，到期自动回收，端口扫描命中未审批端口时触发 P1 告警。

适用于 Rocky Linux 9 / Ubuntu 22.04 服务器防火墙（firewalld / iptables / nftables）、云安全组、Kubernetes 1.29 NetworkPolicy、Docker 服务端口映射及边界防火墙。

适用于 MySQL 8.0（3306）、Redis 7（6379）、Prometheus（9090）、Grafana（3000）、Nginx（80/443）、SSH（22）等常见服务端口。

不适用于交换机 VLAN 配置（见 OPS-NET-008）、CDN 回源端口（见 OPS-NET-010）与数据库版本升级（见 OPS-DB-014）。

| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 编写申请、执行配置、验证连通性、到期回收 |
| 运维主管 | 审批端口开放，审核有效期与源地址范围 |
| 网络安全工程师 | 审核源 IP、协议与风险等级，复核扫描结果 |
| 业务负责人 | 提出端口需求，确认服务可用并验收 |

申请人须为业务系统负责人或其授权人，申请单须包含源地址、目的地址、端口、协议与有效期 5 项必填字段。

1. 已确认源系统 IP 与目的系统 IP 归属，IP 清单更新时间不超过 7 天。
2. 运维跳板机 Rocky 9 / Ubuntu 22.04 已安装 `nmap`、`ss`、`firewall-cmd`、`iptables`、`nft`。
3. 防火墙与安全组当前规则已导出，导出文件存放于 `/data/netbackup/firewall-20261230.txt`。
4. 已确认 Prometheus / Grafana 端口监控面板正常，`port_scan` 告警规则启用。
5. 已确认申请端口不与现有服务冲突，冲突检查命令返回结果为 0 条。

**步骤 1：提交端口开放申请单。**

在运维工单系统填写：申请编号、业务系统、源 IP 段、目的 IP、端口、协议（TCP/UDP）、开放理由、有效期。

预期结果：申请单字段完整率 100%，有效期最长 30 天（长期开放须注明理由并经运维主管特批），提交后 4 小时内进入审批。

**步骤 2：安全工程师审核源地址范围。**

```bash
# 检查源段是否包含 0.0.0.0/0 等过宽范围
grep -E "0\.0\.0\.0/0|::/0" /data/netbackup/firewall-20261230.txt
```

预期结果：除经批准外，源地址不含 `0.0.0.0/0`，单条规则源段不超过 /24，审核结论为通过或退回。

**步骤 3：运维主管终审并编号。**

审批通过后分配编号，格式为 `PORT-20261230-001`，有效期写入工单，超期自动关闭标记。

预期结果：编号唯一，审批时长不超过 24 小时，工单状态变更为“已批准”。

**步骤 4：备份当前防火墙规则。**

```bash
# Rocky 9 / firewalld
firewall-cmd --list-all > /data/netbackup/firewall-20261230.txt
# Ubuntu 22.04 / nftables
nft list ruleset > /data/netbackup/nft-20261230.txt
```

预期结果：备份文件行数不少于当前规则条目数，文件大小不低于 1 KB，SHA256 已记录。

**步骤 5：配置服务器防火墙放行。**

```bash
# Rocky 9 示例：放行 3306 仅限源段 172.16.10.0/24
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="172.16.10.0/24" service name="mysql" accept'
firewall-cmd --reload
# Ubuntu 22.04 示例：nftables
nft add rule inet filter input tcp dport 3306 ip saddr 172.16.10.0/24 accept
```

预期结果：`firewall-cmd --list-rich-rules` 可见新规则，`ss -tlnp` 显示服务监听，配置生效时长不超过 5 分钟。

**步骤 6：配置云安全组或 Kubernetes NetworkPolicy。**

```yaml
# Kubernetes 1.29 NetworkPolicy 示例
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-mysql-3306
spec:
  podSelector:
    matchLabels: { app: mysql }
  ingress:
  - from:
    - ipBlock: { cidr: 172.16.10.0/24 }
    ports: [{ protocol: TCP, port: 3306 }]
```

预期结果：`kubectl get networkpolicy allow-mysql-3306 -o yaml` 可见规则，策略生效时长不超过 10 分钟。

**步骤 7：验证端口连通性。**

```bash
nmap -Pn -p 3306 --open 172.16.10.20
ss -tlnp | grep 3306
curl -v telnet://172.16.10.20:3306
```

预期结果：`nmap` 返回 `3306/tcp open`，`ss` 显示监听进程，连接延迟不超过 100 ms，丢包率 0%。

**步骤 8：验证非授权源被拦截。**

```bash
nmap -Pn -p 3306 --open 172.16.99.99
```

预期结果：非授权源 `nmap` 返回 `filtered`，连接超时时长不超过 3 秒，证明白名单生效。

**步骤 9：登记 Prometheus / Grafana 监控。**

在 Grafana 面板新增端口状态看板，指标 `port_open_status` 每 60 秒采集一次，异常阈值 1 次触发告警。

预期结果：面板显示端口状态为绿色，采集延迟不超过 120 秒，告警规则测试通过。

**步骤 10：到期回收与关闭工单。**

到期前 3 天发送提醒，执行人删除规则并复测：

```bash
firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="172.16.10.0/24" service name="mysql" accept'
firewall-cmd --reload
```

预期结果：规则删除成功，`nmap` 复测返回 `filtered`，工单状态变更为“已关闭”，回收时长不超过 30 分钟。

1. 从授权源 `nmap -p <端口>` 返回 `open`，从非授权源返回 `filtered`，双向验证一致率 100%。
2. 检查 `ss -tlnp` 监听地址与申请目的 IP 一致，偏差 0 条。
3. Grafana 面板 `port_open_status` 连续 10 分钟为绿色，无抖动。
4. 抽查 1 份已关闭工单，防火墙规则已删除，`nmap` 复测通过。
5. 检查有效期超 30 天的规则数，长期规则须有特批记录，缺失数 0 条。

## 7 回滚/恢复方法

1. 停止新增流量，记录当前防火墙规则快照。
2. 执行 `firewall-cmd --reload` 前备份文件恢复，或执行 `nft -f /data/netbackup/nft-20261230.txt`。
3. 删除新增规则：`firewall-cmd --permanent --remove-service=<服务名>`。
4. 复测端口：授权源 `nmap` 返回 `open`，非授权源返回 `filtered`。
5. 恢复时长目标不超过 15 分钟，业务负责人验收后关闭回滚单。

## 8 异常处理

| 异常现象 | 处理方法 | 阈值/时限 |
| --- | --- | --- |
| 规则生效后仍不通 | 检查服务监听与安全组双层规则，`ss -tlnp` | 10 分钟内定位 |
| 源段过宽被退回 | 收窄至 /24 以内并重新提交 | 24 小时内 |
| 到期未回收 | 自动告警，执行人 2 小时内删除规则 | 2 小时内 |
| 扫描发现未审批端口 | 冻结端口，24 小时内补申请或关闭 | 24 小时内 |
| NetworkPolicy 冲突 | 检查 `kubectl describe networkpolicy` 优先级 | 15 分钟内 |

## 9 注意事项

1. 禁止以 `0.0.0.0/0` 开放 MySQL 3306、Redis 6379、Prometheus 9090 等管理端口。
2. 临时开放最长 30 天，长期开放须每 90 天复审 1 次。
3. 配置变更前必须备份规则，备份文件保留 90 天。
4. Docker 端口映射须同步配置宿主机防火墙，`docker ps` 端口与防火墙规则一致。
5. 变更窗口外禁止直接改防火墙，紧急变更须在 4 小时内补工单。

## 10 执行记录模板

| 申请编号 | 业务系统 | 源 IP 段 | 目的 IP | 端口/协议 | 有效期 | 执行人 | 审核人 | 结果 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PORT-20261230-001 | 订单系统 | 172.16.10.0/24 | 172.16.10.20 | 3306/TCP | 2026-12-30 至 2027-01-29 | 张三 | 李四 | 成功 |

## 11 相关 SOP 链接

- [OPS-NET-008 交换机/路由器配置备份与恢复](OPS-NET-008-交换机路由器配置备份与恢复.md)
- [OPS-NET-010 CDN 配置与缓存刷新](OPS-NET-010-CDN配置与缓存刷新.md)
- [OPS-DB-014 数据库版本升级](../04-DB数据库运维/OPS-DB-014-数据库版本升级.md)
- [OPS-DB-001 MySQL 主从复制配置](../04-DB数据库运维/OPS-DB-001-MySQL主从复制配置.md)
