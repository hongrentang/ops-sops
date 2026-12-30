# OPS-SEC-001 服务器安全加固基线 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SEC-001 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 上线时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Rocky Linux 9 / CentOS Stream 9、Ubuntu 22.04 LTS、Windows Server 2019 / 2022 |

> 本 SOP 覆盖上线加固；运行期基线复查见 OPS-SEC-007、OPS-SEC-004。加固前必须备份、留维护窗口，危险操作须双人复核。

---

## 1 目的

在服务器上线前统一执行账号、SSH、防火墙、内核、审计与服务基线加固，消除默认口令、弱权限、多余服务与未审计登录等风险，使基线检查通过率 ≥ 95%（P0 项 100%），并形成可复查、可回滚的加固记录。

## 2 适用范围

- 新建 / 重装的 Rocky 9、CentOS Stream 9、Ubuntu 22.04 主机（物理机、云 ECS/CVM），以及 Windows Server 2019/2022 主机。
- 不适用于：已生产运行且未停机窗口的存量主机（先按 OPS-REL-001 申请变更）、数据库专用主机仅做账号与端口加固（结合 OPS-DB-006）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师（执行人） | 按步骤加固、记录命令输出与截图 |
| 运维主管（审核人） | 复核 P0 项、批准回滚、签署执行记录 |
| 安全工程师（复核人） | 抽查基线扫描结果、确认例外项期限 |
| 业务负责人 | 确认业务端口与账号白名单 |

## 4 前置条件

- **账号**：Linux `root` 或 `sudo` 免密账号；Windows 本地管理员。加固后 root 直登与密码 SSH 须关闭。
- **工具**：`ssh`、`firewalld` / `iptables`（Rocky）、`ufw`（Ubuntu）、`auditd`、`sshd`、`Windows Defender Firewall`、`PowerShell 5.1+`；基线工具可选 `Lynis`（`dnf install lynis` / `apt install lynis`）、`CIS Benchmark` 扫描器。
- **备份**：`/etc/ssh/sshd_config`、`/etc/pam.d/*`、`firewalld` 规则、`sysctl.conf` 备份至 `/root/sec-backup/$(date +%F)`；Windows 导出防火墙规则 `netsh advfirewall export`。
- **变更单**：OPS-REL-001 变更单编号必填；维护窗口 ≥ 2 小时；双人复核：执行人 + 审核人。
- **网络**：堡垒机（OPS-SEC-002）就绪，确认新 SSH 端口（默认 2222）与业务端口可达后再关 22。

## 5 操作步骤

### 步骤 1：备份与快照

- **目的**：加固失败可一键回滚。
- **操作**：

```bash
mkdir -p /root/sec-backup/$(date +%F)
cp -a /etc/ssh/sshd_config /etc/sysctl.conf /root/sec-backup/$(date +%F)/
firewall-cmd --list-all > /root/sec-backup/$(date +%F)/firewall.txt   # Rocky
ufw status verbose > /root/sec-backup/$(date +%F)/ufw.txt             # Ubuntu
```

- **预期结果**：备份目录含原配置；云主机已建快照。

### 步骤 2：账号与口令基线

- **目的**：消除默认/弱口令与长期未过期账号。
- **操作**：

```bash
passwd -S root; chage -l root; useradd -m -s /bin/bash opsadmin
passwd -d nobody 2>/dev/null; grep -E '^[^:]*:[^!*]' /etc/shadow | cut -d: -f1
chage -M 90 -W 7 -I 7 root opsadmin   # 90 天过期，提前 7 天提醒
```

Windows：

```powershell
Set-LocalUser -Name Administrator -PasswordNeverExpires $false
net user Administrator /expire:90
```

- **预期结果**：无空口令账号；`chage -l` 显示过期天数 ≤ 90。

### 步骤 3：SSH 加固

- **目的**：仅密钥登录、禁 root 直登、改端口、限登录源。
- **操作**（Rocky/Ubuntu，编辑 `/etc/ssh/sshd_config` 后）：

```bash
sed -i 's/^#\?Port .*/Port 2222/; s/^#\?PermitRootLogin .*/PermitRootLogin no/; \
        s/^#\?PasswordAuthentication .*/PasswordAuthentication no/; \
        s/^#\?PubkeyAuthentication .*/PubkeyAuthentication yes/; \
        s/^#\?MaxAuthTries .*/MaxAuthTries 4/; s/^#\?LoginGraceTime .*/LoginGraceTime 60/' /etc/ssh/sshd_config
sshd -t && systemctl reload sshd   # Ubuntu: sudo systemctl reload ssh
```

- **预期结果**：`sshd -t` 无报错；新终端以密钥经 2222 登录成功，密码登录失败。

### 步骤 4：防火墙最小开放

- **目的**：仅开放业务必需端口。
- **操作**：

```bash
# Rocky / CentOS Stream 9
firewall-cmd --permanent --add-service=ssh   # 先放行 2222 再改
firewall-cmd --permanent --add-port=2222/tcp --add-port=80/tcp --add-port=443/tcp
firewall-cmd --permanent --remove-service=ssh  # 移除 22
firewall-cmd --reload && firewall-cmd --list-all

# Ubuntu
sudo ufw allow 2222/tcp && sudo ufw allow 80,443/tcp && sudo ufw --force enable
```

Windows：

```powershell
Get-NetFirewallRule | Where-Object {$_.Enabled -eq 'True'} | Export-Csv C:\sec-backup\fw.csv
New-NetFirewallRule -DisplayName 'SSH-2222' -Direction Inbound -Protocol TCP -LocalPort 2222 -Action Allow
```

- **预期结果**：仅白名单端口 `INPUT ACCEPT`，其余 DROP；`ss -tlnp` 与规则一致。

### 步骤 5：内核参数与文件权限

- **目的**：防 IP 欺骗、SYN 洪水，收紧敏感文件权限。
- **操作**：

```bash
cat >> /etc/sysctl.d/99-sec.conf <<'EOF'
net.ipv4.conf.all.rp_filter = 1
net.ipv4.tcp_syncookies = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1
kernel.randomize_va_space = 2
fs.suid_dumpable = 0
EOF
sysctl --system
chmod 600 /etc/shadow /etc/gshadow; chmod 644 /etc/passwd /etc/group
find / -xdev -perm -4000 -ls > /root/sec-backup/$(date +%F)/suid.txt  # SUID 清单
```

- **预期结果**：`sysctl net.ipv4.tcp_syncookies` 返回 1；SUID 清单仅含系统自带项。

### 步骤 6：审计与日志

- **目的**：登录、提权、文件变更可追溯。
- **操作**：

```bash
systemctl enable --now auditd
augenrules --load
ausearch -m USER_LOGIN,USER_AUTH -i | tail -20   # 验证
# journald 保留 30 天
sed -i 's/^#\?MaxRetentionSec .*/MaxRetentionSec=2592000/' /etc/systemd/journald.conf
systemctl restart systemd-journald
```

Windows：`auditpol /set /subcategory:"Logon" /success:enable /failure:enable`；事件日志保留 ≥ 90 天。

- **预期结果**：`ausearch` 有登录记录；`/var/log` 轮转正常。

### 步骤 7：关闭多余服务

- **目的**：减少攻击面。
- **操作**：

```bash
systemctl disable --now cups bluetooth avahi-daemon 2>/dev/null; systemctl list-unit-files --state=enabled
# 仅保留业务必需服务；Windows: Get-Service | Where-Object StartType -eq Automatic
```

- **预期结果**：`enabled` 服务仅含业务必需项。

### 步骤 8：自动更新与基线扫描验证

- **目的**：上线即达标。
- **操作**：

```bash
dnf install -y lynis && lynis audit system --quick > /root/sec-baseline-$(date +%F).txt  # Rocky
# Ubuntu: sudo apt install -y lynis && sudo lynis audit system --quick
grep -E 'Hardening index|Tests performed' /root/sec-baseline-*.txt
```

- **预期结果**：Lynis 加固指数 ≥ 75；P0 风险项 0；记录扫描报告路径。

## 6 验证方法

- 新开终端密钥登录 2222 成功、22 与密码登录失败。
- `firewall-cmd --list-all` / `ufw status` 仅白名单端口；`ss -tlnp` 无意外监听。
- `chage -l` 过期 ≤ 90 天；`ausearch -m USER_LOGIN` 有记录。
- Lynis 报告 P0 项清零；Windows 用 `Get-NetFirewallRule` 与 `auditpol /get` 复核。

## 7 回滚/恢复方法

```bash
cp -a /root/sec-backup/$(date +%F)/sshd_config /etc/ssh/sshd_config
firewall-cmd --complete-reload   # 恢复 firewall.txt 中的规则后 reload
sysctl --system; systemctl reload sshd
```

Windows：`netsh advfirewall import C:\sec-backup\fw.xml`。回滚后重新验证 22 端口可达并通知审核人。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 改 SSH 后无法登录 | 用控制台 / 堡垒机恢复备份 `sshd_config`，先放行 22 再 reload |
| 防火墙误锁 | `firewall-cmd --complete-reload` 或控制台恢复备份规则 |
| Lynis 指数 < 75 | 逐项修复 warnings，重点查口令、SUID、服务 |
| 服务重启失败 | `journalctl -u <service> -n 50 --no-pager` 定位，恢复备份配置 |

## 9 注意事项

- 改 SSH 端口与关密码登录前，必须用第二终端验证新方式登录成功再关旧方式。
- 禁止在生产高峰加固；加固后 24 小时内业务方确认端口与账号无误。
- 例外项（如需保留 telnet）须书面审批并设到期日 ≤ 30 天。
- 密码、密钥不得写入执行记录正文，仅记保管位置。

## 10 执行记录模板

| 执行人 | 时间 | 主机 | 变更单 | 结果 | 异常 | 审批 |
|---|---|---|---|---|---|---|
|  | 2026-12-30 |  |  | ☐ 通过 ☐ 未通过 |  | 运维主管： |

## 11 相关 SOP 链接

- OPS-SEC-002 堡垒机使用与权限管理
- OPS-SEC-003 账号口令管理与定期更换
- OPS-SEC-004 漏洞扫描与补丁修复
- OPS-SEC-007 安全日志审计
- OPS-SRV-009 防火墙配置、OPS-REL-001 变更申请
