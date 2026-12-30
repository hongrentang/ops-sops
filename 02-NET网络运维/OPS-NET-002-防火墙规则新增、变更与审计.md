# OPS-NET-002 防火墙规则新增、变更与审计 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-NET-002 |
| 文档名称 | 防火墙规则新增、变更与审计 SOP |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用环境 | Rocky Linux 9 / CentOS Stream 9 firewalld、Ubuntu 22.04 UFW/iptables、Windows Server 2019/2022 防火墙、华为/深信服防火墙、云安全组 |

---

## 1. 目的

规范防火墙与安全组规则的新增、变更、删除与审计流程，避免“放通 0.0.0.0/0 到管理端口”、规则遮蔽、重复规则与过期规则导致的越权访问与业务中断，确保每条规则有来源、有到期时间、有验证记录。

## 2. 适用范围

适用于主机防火墙（firewalld/UFW/iptables/Windows Defender Firewall）、网络防火墙与云安全组（阿里云/腾讯云安全组）规则的增删改；不包含交换机端口安全与 ACL 的设备级配置（见 OPS-NET-008）。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| 申请人（业务/运维） | 填写规则用途、源/目的/端口、到期时间 |
| 运维工程师（执行人） | 按审批单执行变更，验证并记录 |
| 运维主管（审核人） | 审批规则，复核验证结果 |
| 安全负责人 | 审计过期与高危规则（0.0.0.0/0 放通管理端口） |

## 4. 前置条件

- **账号**：firewalld 管理账号（sudo）、防火墙管理员账号、云平台 RAM 账号。
- **工具**：`firewall-cmd`、`iptables -L -n -v`、`ufw`、`netsh advfirewall`（Windows PowerShell）、云控制台。
- **备份**：变更前导出当前规则：`firewall-cmd --list-all > /root/fw-backup-$(date +%F).txt`；网络防火墙 `display firewall` 保存。
- **变更单**：含源 IP/网段、目的、端口、协议、用途、有效期；维护窗口内执行，管理端口变更须双人复核。
- **窗口**：默认维护窗口 22:00–06:00；紧急变更须运维主管批准并在 30 分钟内验证。

## 5. 操作步骤

### 步骤 1：确认需求与审批

- **目的**：防止无审批放通规则。
- **命令/操作**：核对变更单字段完整：源、目的、端口、协议（TCP/UDP）、用途、到期日；管理端口（22/3389/3306/6379）源必须是单 IP 或 /32，不允许 0.0.0.0/0。
- **预期结果**：审批状态为已批准，有唯一变更单号。

### 步骤 2：备份当前规则

- **目的**：为回滚提供基准。
- **命令/操作**：

```bash
firewall-cmd --list-all --permanent > /root/fw-backup-$(date +%F_%H%M).txt
iptables-save > /root/iptables-backup-$(date +%F_%H%M).txt
# Windows PowerShell
Export-NetFirewallRule -PolicyStore PersistentStore -File "C:\Ops\fw-backup-$(Get-Date -Format yyyyMMdd_HHmm).xml"
```

- **预期结果**：备份文件存在且非空，记录文件名与校验和 `md5sum`。

### 步骤 3：新增 firewalld 规则（Rocky/CentOS Stream 9）

- **目的**：按审批放通指定端口。
- **命令/操作**：

```bash
# 放通 8080/tcp 仅限源网段 10.10.0.0/24（运行时 + 永久）
firewall-cmd --permanent --zone=public --add-port=8080/tcp --source=10.10.0.0/24
firewall-cmd --zone=public --add-port=8080/tcp --source=10.10.0.0/24
firewall-cmd --reload
firewall-cmd --list-all
```

- **预期结果**：`--list-all` 中出现 `8080/tcp (sources: 10.10.0.0/24)`；`--reload` 返回 `success`。

### 步骤 4：新增 UFW 规则（Ubuntu 22.04）

- **目的**：Ubuntu 主机放通端口并默认拒绝入站。
- **命令/操作**：

```bash
ufw allow from 10.10.0.0/24 to any port 8080 proto tcp comment "OPS-NET-002 变更单号"
ufw --force enable
ufw status numbered
```

- **预期结果**：`ufw status` 显示 `Status: active`，规则带注释与编号。

### 步骤 5：新增 Windows Server 防火墙规则

- **目的**：Windows 主机放通端口。
- **命令/操作**：

```powershell
New-NetFirewallRule -DisplayName "Allow 8080 from 10.10.0.0/24" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8080 -RemoteAddress 10.10.0.0/24
Get-NetFirewallRule -DisplayName "Allow 8080*"
```

- **预期结果**：规则 `Enabled: True`，`Action: Allow`。

### 步骤 6：新增云安全组规则

- **目的**：云主机放通端口。
- **命令/操作**：云控制台 → 安全组 → 入方向 → 添加规则：协议 TCP、端口 8080、源 10.10.0.0/24、描述填变更单号与到期日；保存后查看规则列表确认生效（通常 10 秒内）。
- **预期结果**：规则状态为“已生效”，描述包含到期日。

### 步骤 7：检查规则遮蔽与重复

- **目的**：避免新规则被更宽泛规则遮蔽或重复。
- **命令/操作**：

```bash
firewall-cmd --list-all
iptables -L INPUT -n -v --line-numbers
ufw status numbered
```

- **预期结果**：无重复相同规则；无 `0.0.0.0/0` 放通管理端口；DROP 在 ACCEPT 之后。

### 步骤 8：验证连通性

- **目的**：确认放通生效且未误伤。
- **命令/操作**：

```bash
# 从源网段主机验证
nc -vz <目标IP> 8080
curl -s -o /dev/null -w "%{http_code}\n" http://<目标IP>:8080/
# 从未放通网段验证应失败
nc -vz <目标IP> 8080  # 预期 timeout
```

- **预期结果**：放通源 `Connected`；未放通源超时；SSH 22 仍可登录（防锁死）。

### 步骤 9：设置到期与审计标记

- **目的**：防止规则永久残留。
- **命令/操作**：在变更单与资产台账登记到期日；到期前 3 天提醒；审计脚本每周导出规则并比对到期日：

```bash
firewall-cmd --list-all > /tmp/fw-audit-$(date +%F).txt
grep -E "22/tcp|3389/tcp|3306/tcp|6379/tcp" /tmp/fw-audit-$(date +%F).txt
```

- **预期结果**：管理端口规则源均为单 IP 或 /32；过期规则已删除并记录。

### 步骤 10：变更后复核与记录

- **目的**：双人复核与归档。
- **命令/操作**：执行人提交验证截图/输出，审核人复核后填写第 10 节表格；规则导出文件归档至 `02-NET网络运维/审计/`。
- **预期结果**：记录完整，审批人签字（电子审批）。

## 6. 验证方法

- 从放通源与未放通源分别测试端口（步骤 8）。
- `firewall-cmd --list-all` / `ufw status numbered` 输出与变更单一致。
- 随机抽查一条规则的源、端口、协议与审批单一致。

## 7. 回滚/恢复方法

- **firewalld**：`firewall-cmd --permanent --zone=public --remove-port=8080/tcp --source=10.10.0.0/24` 后 `firewall-cmd --reload`；或恢复备份：`firewall-cmd --runtime-to-permanent` 前先用备份文件比对。
- **UFW**：`ufw delete <编号>` 或 `ufw reset` 后重建基线规则。
- **Windows**：`Remove-NetFirewallRule -DisplayName "Allow 8080*"`。
- **云安全组**：控制台删除该规则或恢复备份截图。
- 回滚后重复步骤 8 验证，SSH/业务端口恢复正常。

## 8. 异常处理

| 异常 | 处理 |
|---|---|
| 误锁 SSH（22 被 DROP） | 本地控制台或带外管理删除规则；或 `firewall-cmd --zone=public --remove-service=ssh` 后重连 |
| 规则不生效 | 检查 `--reload`、zone 归属、iptables 与 firewalld 共存冲突；`systemctl status firewalld` |
| 放通后仍不通 | 按 OPS-NET-007 查路由/端口监听 `ss -tlnp` |
| 发现 0.0.0.0/0 管理端口 | 立即收紧为单 IP，建安全事件单 |

## 9. 注意事项

- 任何放通管理端口（22/3389/3306/6379）前必须双人复核，源不得为 0.0.0.0/0。
- 变更前先开第二条管理通道（如堡垒机第二会话）防锁死。
- 临时规则默认有效期 ≤ 7 天，到期自动提醒删除。
- 禁止在生产高峰期（09:00–18:00）执行防火墙变更，除非紧急单。

## 10. 执行记录模板

| 执行人 | 执行时间 | 主机/设备 | 变更单号 | 规则（源/端口/协议） | 结果（正常/异常） | 异常描述 | 审批人 |
|---|---|---|---|---|---|---|---|
|  | 2026-12-30 22:10 | app-01 / fw-01 | CHG-20261230-001 | 10.10.0.0/24:8080/tcp |  |  |  |

## 11. 相关 SOP 链接

- OPS-NET-001 网络日常巡检
- OPS-NET-003 负载均衡（LVS / Nginx / 云 SLB）配置与变更
- OPS-NET-009 端口与服务开放申请
- OPS-NET-008 交换机 / 路由器配置备份与恢复
- OPS-SRV-009 Linux 防火墙（firewalld / iptables）配置
- OPS-SEC-001 服务器安全加固基线
- OPS-REL-001 变更申请与审批流程
