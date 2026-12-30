# OPS-SRV-110 Windows服务器上线初始化 SOP

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SRV-110 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 新服务器上线时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的
规范 Windows Server 2019/2022 新服务器上线前的初始化流程，包括系统、网络、安全、磁盘与监控的基线配置，确保服务器可直接交付业务使用。
统一主机名、时区、防火墙、补丁与账户标准，保障 MySQL 8.0、Redis 7、Docker 与 Kubernetes 1.29 业务在 Windows 节点上的稳定性。
执行后服务器应能通过 RDP/WinRM 远程管理，补丁为最新，防火墙开启，监控纳管，初始化耗时应 ≤ 2 小时。

## 2 适用范围
适用于 Windows Server 2019 与 Windows Server 2022 的物理机与虚拟机新装服务器。
适用于首次上线初始化、重装系统后重新上线、由测试环境转为生产环境的场景。
适用于 Web、数据库、文件与中间件服务器；不适用于 Linux 服务器（见 OPS-SRV-001）。

## 3 角色与职责
| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行初始化、补丁、防火墙、账户与监控配置并记录 |
| 运维主管 | 审核初始化清单，批准服务器上线 |
| 系统管理员 | 确认 IP、主机名、网关与 DNS 分配正确 |
| 安全负责人 | 确认防火墙规则、账户口令与 SMBv1 关闭 |
上线前须取得运维主管批准，初始化后须通过上线检查清单方可交付业务。

## 4 前置条件
已安装 Windows Server 2019/2022，执行 `Get-CimInstance Win32_OperatingSystem` 确认版本与位数为 64 位。
已分配固定 IP、子网掩码、网关与 DNS（如 8.8.8.8 与内网 DNS），网卡已启用。
已准备管理员账户与强口令（长度 ≥ 12 位，含大小写、数字与符号），并保存至密码库。
已准备最新 Windows Update 源、驱动包与常用软件包（PowerShell 7、PuTTY、WinSCP）。
已确认业务低峰期，初始化期间服务器不承载业务流量。

## 5 操作步骤
### 步骤 1：设置主机名与时区
操作：执行 `Rename-Computer -NewName SRV-XXX -Force`，时区设为 `Set-TimeZone -Id "China Standard Time"`，重启生效。
预期结果：重启后 `hostname` 输出为 `SRV-XXX`，`Get-TimeZone` 显示 `China Standard Time`，系统时间误差 ≤ 1 分钟。
### 步骤 2：配置 IP、DNS 与 NTP
操作：用 PowerShell 设置固定 IP 与 DNS，执行 `w32tm /config /syncfromflags:manual /manualpeerlist:"ntp.aliyun.com" /update` 与 `w32tm /resync`。
预期结果：`ipconfig /all` 显示固定 IP 与 DNS，`w32tm /query /status` 显示 `Source` 为 NTP，时钟偏差 ≤ 1 秒。
### 步骤 3：安装 Windows Update 补丁
操作：执行 `Install-WindowsUpdate -AcceptAll` 或通过 Server Manager 安装所有关键补丁，重启后复查。
预期结果：补丁安装成功率 100%，重启后 `Get-HotFix` 显示最新补丁，系统无待安装关键补丁。
### 步骤 4：配置磁盘与页面文件
操作：数据盘格式化为 NTFS，卷标为 `DATA`；页面文件设为系统盘 `C:`，初始 1.5 倍内存、最大 3 倍内存（上限 32 GB）。
预期结果：`Get-PSDrive` 显示磁盘可用空间 ≥ 20%，页面文件设置生效，`sysinfo` 显示页面文件大小正确。
### 步骤 5：开启防火墙与放行端口
操作：执行 `Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True`，放行 `3389`（RDP）、`5985/5986`（WinRM）、`80/443`（IIS）。
预期结果：`Get-NetFirewallProfile` 显示 `Enabled = True`，`Test-NetConnection -ComputerName 127.0.0.1 -Port 3389` 为 `True`。
### 步骤 6：配置账户与安全基线
操作：禁用 `Guest` 账户，启用 `Administrator` 强口令，关闭 SMBv1：`Set-SMBServerConfiguration -EnableSMB1Protocol $false`。
预期结果：`Get-LocalUser -Name Guest` 显示 `Enabled = False`，`Get-SmbServerConfiguration` 显示 `EnableSMB1Protocol = False`。
### 步骤 7：启用远程管理 WinRM 与 RDP
操作：执行 `Enable-PSRemoting -Force`，设置 RDP 仅允许管理员组，`Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 0`。
预期结果：`Get-Service WinRM` 为 `Running`，`Test-NetConnection -Port 5985` 为 `True`，RDP 登录成功。
### 步骤 8：安装常用软件与 PowerShell 7
操作：安装 PowerShell 7、PuTTY、WinSCP、Notepad++，执行 `winget list` 或 `Get-Command pwsh` 验证。
预期结果：`pwsh --version` 显示 7.x，常用软件可正常打开，安装耗时 ≤ 30 分钟。
### 步骤 9：安装监控 Agent 并纳管
操作：安装 Windows Exporter（Prometheus）或 Zabbix Agent，配置采集 `cpu/memory/disk`，在 Grafana 建面板。
预期结果：Prometheus `targets` 显示 `up = 1`，Grafana 面板数据延迟 < 1 分钟，告警阈值 CPU > 80%、内存 > 85%。
### 步骤 10：上线检查与交付
操作：逐项核对初始化清单（主机名、IP、时区、补丁、防火墙、账户、监控），执行 `sfc /scannow`。
预期结果：清单 10 项全部通过，`sfc /scannow` 显示 `Windows 资源保护未找到任何完整性冲突`，方可交付业务。

## 6 验证方法
执行 `hostname` 与 `Get-TimeZone`：主机名正确，时区为 `China Standard Time`。
执行 `ipconfig /all`：IP、网关、DNS 与分配一致，网卡为 `Media State: Media connected`。
执行 `Get-Service WinRM` 与 `Test-NetConnection -Port 3389`：均为 `Running`/`True`。
执行 `Get-NetFirewallProfile`：三类配置文件 `Enabled = True`。
执行 `Get-HotFix`：无待安装关键补丁，系统补丁为最新。
在 Prometheus/Grafana 查看监控：`up = 1`，CPU < 80%、内存 < 85%、磁盘可用 ≥ 20%。

## 7 回滚/恢复方法
若初始化失败，执行系统还原点恢复：`Get-ComputerRestorePoint` 后 `Restore-Computer -RestorePoint <ID>`，恢复时间 ≤ 30 分钟。
若 IP/主机名错误，重新执行步骤 1–2 修正，重启后复测 `ipconfig /all`。
若防火墙误封，执行 `Set-NetFirewallProfile -All -Enabled True` 后重新放行 `3389/5985/5986`。
若页面文件异常，重新执行步骤 4 设置，重启后验证。
回滚后执行上线检查清单，确认 10 项全部通过并记录。

## 8 异常处理
RDP 无法连接：检查防火墙 `3389` 放行、`fDenyTSConnections = 0`、服务 `TermService` 为 `Running`。
WinRM 连接失败：执行 `winrm quickconfig -q`，再 `Test-NetConnection -Port 5985` 复测。
补丁安装失败：执行 `DISM /Online /Cleanup-Image /RestoreHealth`，再重新安装补丁。
时钟偏差 > 1 分钟：执行 `w32tm /resync /force`，检查 NTP 源可达性 `ping ntp.aliyun.com`。
磁盘可用 < 20%：清理 `C:\Windows\Temp` 与 `C:\Windows\SoftwareDistribution`，必要时扩容磁盘。

## 9 注意事项
初始化前务必创建系统还原点：`Checkpoint-Computer -Description "Init-Before" -RestorePointType MODIFY_SETTINGS`。
管理员口令长度 ≥ 12 位且 90 天更换一次，保存至密码库，勿写在文档中。
生产服务器禁止启用 SMBv1，`EnableSMB1Protocol` 必须为 `False`。
防火墙默认入站拒绝，仅放行业务必需端口，`3389` 建议限制来源 IP 白名单。
初始化完成后须在 Grafana 建立专属面板，告警阈值 CPU > 80%、内存 > 85%、磁盘 < 20%。

## 10 执行记录模板
| 执行日期 | 服务器/IP | 系统版本 | 主机名 | IP | 补丁状态 | 防火墙 | 监控状态 | 执行人 | 审核人 |
|---|---|---|---|---|---|---|---|---|---|
| 2026-12-30 |  | Windows Server 2022 |  |  |  |  |  |  |  |
记录要求：每次上线填写一行，验证结果须写明 RDP、WinRM 与监控 `up` 状态。

## 11 相关 SOP 链接
- OPS-SRV-109 Windows IIS 配置与重启
- OPS-SRV-017 Swap 配置与调整
- OPS-SRV-018 磁盘 SMART 检测与硬盘故障处理
- DB-001 MySQL 8.0 安装与调优
- BKP-001 磁盘数据备份与恢复
