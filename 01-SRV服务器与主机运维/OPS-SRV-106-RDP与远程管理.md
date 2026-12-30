# OPS-SRV-106 Windows 远程桌面（RDP）与远程管理配置 SOP

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-SRV-106 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Windows Server 2019 / 2022 |

---

## 1 目的

规范 Windows Server 远程桌面（RDP）与 WinRM/PowerShell 远程管理的开启、端口、防火墙与账号配置，保障安全远程运维。

## 2 适用范围

- 适用 RDP（3389）、WinRM（5985/5986）与 SMB 远程管理。
- 适用服务器上线初始化与远程故障修复。
- 不含 VPN 配置，见 OPS-NET-005；不含堡垒机，见 OPS-SEC-002。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 配置 RDP/WinRM、防火墙与账号 |
| 运维主管 | 审批远程端口与来源 IP 白名单 |
| 安全管理员 | 审计远程登录日志与策略 |
| 业务负责人 | 确认远程访问需求 |

## 4 前置条件

1. 已确认服务器 IP、网卡与防火墙状态。
2. 已准备管理员账号与强密码。
3. 已确认来源 IP 白名单（办公网/VPN 出口）。
4. 变更窗口已确认，生产变更需审批。

## 5 操作步骤

### 步骤 1：确认当前 RDP 状态

```powershell
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections
Get-NetTCPConnection -State Listen -LocalPort 3389
```

预期结果：fDenyTSConnections 为 0 表示已启用，3389 端口监听。

### 步骤 2：启用远程桌面

```powershell
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 0
# 或 GUI：系统属性 > 远程 > 允许远程连接到此计算机
```

预期结果：远程桌面已启用。

### 步骤 3：配置防火墙放行 RDP

```powershell
New-NetFirewallRule -DisplayName "RDP-Allow-3389" -Direction Inbound -Protocol TCP -LocalPort 3389 -Action Allow -RemoteAddress 192.168.1.0/24
Get-NetFirewallRule -DisplayName "RDP-Allow-3389" | Select-Object DisplayName, Enabled, Action
```

预期结果：仅白名单来源 IP 可访问 3389。

### 步骤 4：修改 RDP 端口（可选）

```powershell
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" -Name PortNumber -Value 3390
# 同步修改防火墙规则并重启 TermService
Restart-Service -Name TermService -Force
```

预期结果：新端口监听，旧端口关闭。

### 步骤 5：启用 WinRM

```powershell
Enable-PSRemoting -Force
Set-Service -Name WinRM -StartupType Automatic
Start-Service -Name WinRM
winrm enumerate winrm/config/listener
```

预期结果：WinRM 服务 Running，监听器已创建。

### 步骤 6：配置 WinRM 防火墙

```powershell
New-NetFirewallRule -DisplayName "WinRM-5985" -Direction Inbound -Protocol TCP -LocalPort 5985 -Action Allow -RemoteAddress 192.168.1.0/24
Get-NetFirewallRule -Name "*WinRM*" | Select-Object DisplayName, Enabled
```

预期结果：5985 端口仅白名单可访问。

### 步骤 7：测试远程登录

```powershell
Test-NetConnection -ComputerName 192.168.1.10 -Port 3389
Test-WSMan -ComputerName 192.168.1.10
mstsc /v:192.168.1.10
```

预期结果：RDP 与 WinRM 连通性测试通过。

### 步骤 8：配置远程桌面用户组

```powershell
Add-LocalGroupMember -Group "Remote Desktop Users" -Member "ops_zhangsan"
Get-LocalGroupMember -Group "Remote Desktop Users"
```

预期结果：远程用户组包含授权账号。

### 步骤 9：验证登录与会话

```powershell
qwinsta  # 查看活动会话
query user
Get-EventLog -LogName Security -Newest 10 | Select-Object EventID, TimeGenerated
```

预期结果：登录成功，安全日志记录 EventID 4624。

### 步骤 10：记录执行结果

```powershell
Get-NetFirewallRule -DisplayName "RDP-Allow-3389" | Export-Csv "C:\Ops\Record\rdp_$(Get-Date -Format yyyyMMdd).csv" -NoTypeInformation
```

预期结果：执行记录模板已填写。

## 6 验证方法

1. 从白名单 IP 实测 RDP 与 WinRM 登录。
2. 从非白名单 IP 验证无法连接。
3. 检查远程用户组与防火墙规则。
4. 查看安全日志登录记录。

## 7 回滚 / 恢复

```powershell
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 1
Remove-NetFirewallRule -DisplayName "RDP-Allow-3389"
Disable-PSRemoting -Force
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| RDP 连接超时 | 检查防火墙、3389 端口与 TermService |
| 登录后黑屏 | 检查显卡驱动与 RDP 协议版本 |
| WinRM 401 错误 | 检查凭据、TrustedHosts 与证书 |
| 端口修改未生效 | 重启 TermService 并检查注册表 |

## 9 注意事项

1. 生产环境优先使用堡垒机或 VPN，不直接暴露公网 3389。
2. 远程账号启用密码复杂度与锁定策略。
3. 定期审计远程登录日志，异常 IP 立即封禁。
4. 修改端口后同步更新台账与防火墙文档。

## 10 执行记录模板

| 日期 | 服务器 | RDP 端口 | WinRM | 来源白名单 | 操作人 | 审核人 | 验证 |
|---|---|---|---|---|---|---|---|
| 2026-12-30 | SRV-WIN-01 | 3389 | 5985 | 192.168.1.0/24 | 运维工程师 | 运维主管 | 通过 |

## 11 相关 SOP 链接

- [OPS-SRV-102 Windows 用户、组与权限管理](./OPS-SRV-102-用户组与权限管理.md)
- [OPS-SRV-104 Windows 服务启停与自启动配置](./OPS-SRV-104-服务启停与自启动.md)
- [OPS-SRV-110 Windows 服务器上线初始化](./OPS-SRV-110-服务器上线初始化.md)
- [OPS-SEC-002 堡垒机使用与权限管理](../运维SOP目录.md)
