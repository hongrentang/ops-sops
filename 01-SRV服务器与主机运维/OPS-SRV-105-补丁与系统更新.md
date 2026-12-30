# OPS-SRV-105 Windows 补丁与系统更新 SOP

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-SRV-105 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每月 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Windows Server 2019 / 2022 |

---

## 1 目的

规范 Windows Server 安全补丁与系统更新的评估、安装、重启与验证流程，消除已知漏洞，保障系统安全与稳定性。

## 2 适用范围

- 适用 Windows Server 2019/2022 累积更新、安全补丁与功能更新。
- 适用每月例行补丁与安全公告紧急补丁。
- 不含驱动更新与第三方软件升级。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 评估补丁、安装、重启与验证 |
| 运维主管 | 审批补丁窗口与回滚方案 |
| 安全管理员 | 提供漏洞公告与优先级 |
| 业务负责人 | 确认业务停机窗口 |

## 4 前置条件

1. 已完成系统备份与虚拟机快照。
2. 已确认补丁 KB 号、发布时间与已知问题。
3. 维护窗口已审批，业务已通知。
4. 已准备回滚介质（安装介质或还原点）。

## 5 操作步骤

### 步骤 1：查看已安装补丁基线

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 15 HotFixID, InstalledOn, Description
wmic qfe list brief /format:list
```

预期结果：已安装补丁清单已导出归档。

### 步骤 2：创建系统还原点

```powershell
Checkpoint-Computer -Description "Patch-2026-12-30" -RestorePointType "APPLICATION_INSTALL"
# 或 CMD
wbadmin start systemstatebackup -backupTarget:E:
```

预期结果：还原点或系统状态备份创建成功。

### 步骤 3：检查待安装更新

```powershell
# PowerShellGet / PSWindowsUpdate（需预装模块）
Get-WindowsUpdate -Verbose
# GUI 方式：设置 > Windows 更新 > 检查更新
```

预期结果：待安装更新清单明确，区分关键与可选。

### 步骤 4：安装补丁

```powershell
# 使用 PSWindowsUpdate 模块
Install-WindowsUpdate -AcceptAll -AutoReboot:$false -Verbose
# 或使用 Windows Update GUI 安装
wuauclt /detectnow
```

预期结果：补丁安装进度 100%，无报错。

### 步骤 5：重启服务器

```powershell
Restart-Computer -Force
# 重启后自动登录验证
```

预期结果：系统正常启动，登录无异常。

### 步骤 6：验证补丁安装结果

```powershell
Get-HotFix -Id KB5065421 | Select-Object HotFixID, InstalledOn
Get-ComputerInfo | Select-Object WindowsVersion, OsBuildNumber
```

预期结果：目标 KB 已安装，系统版本/Build 号已更新。

### 步骤 7：验证业务与服务

```powershell
Get-Service | Where-Object {$_.Status -eq 'Running'} | Measure-Object
Test-NetConnection -ComputerName localhost -Port 80
Get-EventLog -LogName System -Newest 10 | Select-Object EntryType, EventID, Source
```

预期结果：关键服务运行，业务端口监听，系统日志无红色错误。

### 步骤 8：检查驱动与硬件兼容性

```powershell
Get-PnpDevice -Status Error | Select-Object FriendlyName, InstanceId
Get-CimInstance Win32_PnPSignedDriver | Select-Object DeviceName, DriverVersion
```

预期结果：无驱动错误设备。

### 步骤 9：记录补丁信息

```powershell
Get-HotFix | Export-Csv "C:\Ops\Record\hotfix_$(Get-Date -Format yyyyMMdd).csv" -NoTypeInformation
```

预期结果：补丁清单已归档。

### 步骤 10：更新资产台账

```powershell
# 在资产台账中登记 KB 号、安装时间与验证人
```

预期结果：执行记录模板已填写并归档。

## 6 验证方法

1. 核对目标 KB 已安装且 Build 号符合预期。
2. 重启后系统与业务功能测试通过。
3. 事件日志无补丁相关错误。
4. 运维主管复核并签字。

## 7 回滚 / 恢复

```powershell
# 卸载补丁（需重启）
wusa /uninstall /kb:KB5065421 /quiet /norestart
# 恢复还原点
Get-ComputerRestorePoint | Select-Object Description, SequenceNumber
# GUI：控制面板 > 系统还原
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 补丁安装失败 0x80070002 | 检查磁盘空间、系统保留分区与 SFC |
| 重启后蓝屏 | 进入安全模式卸载补丁或恢复备份 |
| 更新后服务启动失败 | 检查依赖、驱动与事件日志 |
| 下载缓慢 | 使用 WSUS 或手动下载 KB 安装包 |

## 9 注意事项

1. 功能更新（大版本）须在测试环境验证 7 天后上生产。
2. 补丁安装前暂停杀毒实时监控可能导致冲突，安装后恢复。
3. 紧急安全补丁可缩短窗口，仍需备份。
4. 补丁记录保留 1 年。

## 10 执行记录模板

| 日期 | 服务器 | KB 号 | 类型 | 重启 | 验证结果 | 操作人 | 审核人 |
|---|---|---|---|---|---|---|---|
| 2026-12-30 | SRV-WIN-01 | KB5065421 | 累积更新 | 是 | 通过 | 运维工程师 | 运维主管 |

## 11 相关 SOP 链接

- [OPS-SRV-101 Windows 服务器日常巡检](./OPS-SRV-101-日常巡检.md)
- [OPS-SRV-104 Windows 服务启停与自启动配置](./OPS-SRV-104-服务启停与自启动.md)
- [OPS-SEC-004 漏洞扫描与补丁修复](../运维SOP目录.md)
- [OPS-BKP-002 服务器文件备份](../运维SOP目录.md)
