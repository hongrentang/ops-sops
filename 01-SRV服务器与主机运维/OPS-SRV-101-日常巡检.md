# OPS-SRV-101 Windows 服务器日常巡检 SOP

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-SRV-101 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每日 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Windows Server 2019 / 2022 |

---

## 1 目的

规范 Windows Server 2019/2022 生产服务器的每日巡检工作，提前发现磁盘、CPU、内存、服务、网络、事件日志等异常，降低故障发生概率，保障业务连续运行。

## 2 适用范围

- 适用所有生产、测试 Windows Server 2019/2022 物理机与虚拟机。
- 适用于巡检人员、值班运维及运维主管。
- 不含 Linux 服务器巡检，见 OPS-SRV-001；不含补丁安装，见 OPS-SRV-105。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行巡检、记录数据、处理一般异常并上报 |
| 运维主管 | 复核巡检结果、审批异常处理与升级 |
| 系统管理员 | 负责巡检工具、账号与监控平台维护 |
| 业务负责人 | 确认业务影响，配合验证业务可用性 |

## 4 前置条件

1. 已取得域管理员或本地管理员权限的巡检账号。
2. 可通过 RDP、WinRM 或 PowerShell 远程登录服务器。
3. 已准备 PowerShell 5.1+（2019）或 PowerShell 7（2022 推荐）。
4. 已确认巡检记录模板与上一日记录可查。
5. 巡检时段避开业务高峰，原则上在工作日上午 9:00 前完成。

## 5 操作步骤

### 步骤 1：确认系统版本与运行时间

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber, BiosBIOSVersion
Get-Uptime  # 若无此模块可用系统启动时间替代
net statistics workstation
```

预期结果：显示 Windows Server 2019/2022 版本；系统无非计划重启迹象。

### 步骤 2：检查磁盘空间

```powershell
Get-PSDrive -PSProvider FileSystem | Select-Object Name, @{N="已用GB";E={[math]::Round(($_.Used/1GB),2)}}, @{N="可用GB";E={[math]::Round(($_.Free/1GB),2)}}, @{N="可用%";E={[math]::Round(($_.Free/($_.Used+$_.Free)*100),1)}}
```

预期结果：各卷可用空间均大于 20%，C 盘大于 15GB。

### 步骤 3：检查 CPU 与内存占用

```powershell
Get-CimInstance Win32_Processor | Select-Object Name, LoadPercentage
Get-Counter '\Processor(_Total)\% Processor Time','\Memory\% Committed Bytes In Use' -SampleInterval 1 -MaxSamples 3
```

预期结果：CPU 平均占用低于 80%，内存提交率低于 85%，无持续峰值。

### 步骤 4：检查关键服务状态

```powershell
Get-Service | Where-Object {$_.Status -eq 'Running'} | Select-Object Name, DisplayName, Status
Get-Service -Name WinRM, Spooler, W32Time, Dnscache | Select-Object Name, Status, StartType
```

预期结果：关键服务均为 Running；异常服务须记录并重启。

### 步骤 5：检查网络连通性

```powershell
Test-NetConnection -ComputerName 8.8.8.8 -Port 53
ping -n 4 8.8.8.8
ipconfig /all
```

预期结果：延迟小于 100ms，无丢包；网卡 IP、DNS 与台账一致。

### 步骤 6：查看系统与应用事件日志

```powershell
Get-EventLog -LogName System -Newest 20 | Select-Object TimeGenerated, EntryType, Source, EventID, Message
Get-EventLog -LogName Application -Newest 20 | Select-Object TimeGenerated, EntryType, Source, EventID
```

预期结果：无未处理红色错误（Error），重点关注 EventID 41、6008、7031。

### 步骤 7：检查补丁与重启待办

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10 HotFixID, InstalledOn, Description
# 检查待重启标志
Test-Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired"
```

预期结果：近 30 天补丁已安装；无待重启标志或已安排重启窗口。

### 步骤 8：检查 IIS / 数据库等业务端口

```powershell
Get-NetTCPConnection -State Listen | Select-Object LocalAddress, LocalPort, OwningProcess | Sort-Object LocalPort
netstat -ano | findstr "LISTENING"
```

预期结果：80、443、1433、3306 等业务端口按台账监听。

### 步骤 9：检查计划任务与备份状态

```powershell
Get-ScheduledTask | Where-Object {$_.State -ne 'Disabled'} | Select-Object TaskName, State
Get-WinEvent -LogName 'Microsoft-Windows-TaskScheduler/Operational' -MaxEvents 5
```

预期结果：备份、清理等计划任务为 Ready/Running，无连续失败。

### 步骤 10：记录巡检结果

```powershell
# 将结果写入巡检表并归档至 D:\Ops\Patrol\2026-12-30\
New-Item -ItemType Directory -Force -Path "D:\Ops\Patrol\2026-12-30"
```

预期结果：执行记录模板已填写，异常项已编号并跟踪。

## 6 验证方法

1. 逐项核对 CPU、内存、磁盘阈值与上日数据无异常突变。
2. 随机抽查 3 台服务器业务端口与服务状态。
3. 确认事件日志 Error 已清零或已建工单。
4. 运维主管抽查记录完整性并签字确认。

## 7 回滚 / 恢复

巡检为只读操作，一般无回滚；若误重启服务，按原 StartType 恢复：

```powershell
Set-Service -Name Spooler -StartupType Automatic
Start-Service -Name Spooler
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 磁盘可用低于 20% | 执行 OPS-SRV-103 清理或扩容 |
| CPU/内存持续高于 85% | 执行 OPS-SRV-108 排查 |
| 服务停止 | 重启服务并查看事件日志 |
| 网络丢包 | 检查网卡、交换机与 DNS |
| 待重启标志存在 | 安排维护窗口重启并验证 |

## 9 注意事项

1. 巡检过程禁止修改生产配置，变更须走 OPS-REL-001。
2. 密码、令牌不得写入巡检记录。
3. 巡检数据保留 180 天，异常记录保留 1 年。
4. 发现 P0 级故障立即升级至运维主管与值班负责人。

## 10 执行记录模板

| 日期 | 服务器 | 操作人 | CPU% | 内存% | 磁盘可用% | 服务状态 | 事件日志 | 异常 | 处理结果 |
|---|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | SRV-WIN-01 | 运维工程师 |  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- [OPS-SRV-102 Windows 用户、组与权限管理](./OPS-SRV-102-用户组与权限管理.md)
- [OPS-SRV-103 Windows 磁盘扩容与磁盘管理](./OPS-SRV-103-磁盘扩容与管理.md)
- [OPS-SRV-105 Windows 补丁与系统更新](./OPS-SRV-105-补丁与系统更新.md)
- [OPS-SRV-107 Windows 事件日志查看与清理](./OPS-SRV-107-事件日志查看与清理.md)
- [OPS-SRV-108 Windows 性能高占用排查](./OPS-SRV-108-性能高占用排查.md)
- [OPS-MON-001 监控体系日常巡检](../运维SOP目录.md)
