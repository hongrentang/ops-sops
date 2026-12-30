# OPS-SRV-103 Windows 磁盘扩容与磁盘管理 SOP

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-SRV-103 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Windows Server 2019 / 2022 |

---

## 1 目的

规范 Windows Server 磁盘扩容、分区扩展、卷管理与磁盘故障处理流程，确保扩容后文件系统、业务数据与服务正常运行。

## 2 适用范围

- 适用物理机、虚拟机（VMware/Hyper-V/云主机）磁盘扩容与在线扩展。
- 适用基本磁盘与 GPT 磁盘；动态磁盘扩容需另行评估。
- 不含 SAN 存储阵列扩容，须由存储工程师配合。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行扩容、扩展卷、验证业务 |
| 运维主管 | 审批扩容方案与维护窗口 |
| 存储/虚拟化工程师 | 扩容虚拟磁盘或阵列容量 |
| 业务负责人 | 确认业务停机与恢复要求 |

## 4 前置条件

1. 已完成数据备份并验证可恢复。
2. 已确认虚拟机/阵列已扩容且系统识别未分配空间。
3. 已确认卷类型（基本/GPT、NTFS/ReFS）与文件系统。
4. 变更窗口已审批，业务已通知。

## 5 操作步骤

### 步骤 1：查看磁盘与卷现状

```powershell
Get-Disk | Select-Object Number, FriendlyName, @{N="大小GB";E={[math]::Round($_.Size/1GB,1)}}, PartitionStyle, HealthStatus
Get-Volume | Select-Object DriveLetter, FileSystemLabel, FileSystem, @{N="大小GB";E={[math]::Round($_.Size/1GB,1)}}, @{N="可用GB";E={[math]::Round($_.SizeRemaining/1GB,1)}}
Get-Partition -DiskNumber 0
```

预期结果：磁盘健康状态 Healthy，未分配空间已显示。

### 步骤 2：确认未分配空间位置

```powershell
Get-Disk -Number 0 | Get-Partition | Format-Table DiskNumber, PartitionNumber, DriveLetter, Type, @{N="大小GB";E={[math]::Round($_.Size/1GB,1)}}
```

预期结果：未分配空间紧邻待扩展卷右侧。

### 步骤 3：扩展现有卷（在线）

```powershell
# 扩展 D 盘（分区号 3），按需调整
Resize-Partition -DiskNumber 0 -PartitionNumber 3 -Size ((Get-Partition -DiskNumber 0 -PartitionNumber 3).Size + 20GB)
# 或使用磁盘管理 GUI 右键“扩展卷”
```

预期结果：卷大小增加，文件系统自动扩展，无需重启。

### 步骤 4：新建未分配空间为新卷

```powershell
New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter E -AssignMbrSignature
Format-Volume -DriveLetter E -FileSystem NTFS -NewFileSystemLabel "Data" -Confirm:$false
```

预期结果：新卷 E 格式化为 NTFS，可正常读写。

### 步骤 5：检查文件系统错误

```powershell
chkdsk D: /scan
# 或
Optimize-Volume -DriveLetter D -Defrag -Verbose
```

预期结果：无文件系统错误，碎片率低于 20%。

### 步骤 6：处理 GPT 保留空间

```powershell
# 若扩展受 GPT 保留区限制，先查看分区类型
Get-Partition -DiskNumber 0 | Select-Object Type, @{N="偏移MB";E={[math]::Round($_.Offset/1MB,1)}}
# 必要时在磁盘管理中移动系统保留分区
```

预期结果：保留分区位置调整后卷可正常扩展。

### 步骤 7：验证磁盘性能

```powershell
Get-CimInstance Win32_PerfFormattedData_PerfDisk_LogicalDisk | Where-Object {$_.Name -match '^[A-Z]:$'} | Select-Object Name, PercentDiskTime, AvgDiskQueueLength
```

预期结果：磁盘繁忙率低于 80%，队列长度小于 2。

### 步骤 8：验证业务数据

```powershell
Get-ChildItem "D:\Data" | Select-Object -First 5 Name, Length, LastWriteTime
Test-Path "D:\Data\关键文件.dat"
```

预期结果：业务文件完整，应用可正常读写。

### 步骤 9：更新资产台账

```powershell
Get-Disk | Export-Csv "C:\Ops\Record\disk_$(Get-Date -Format yyyyMMdd).csv" -NoTypeInformation
```

预期结果：台账已更新磁盘大小与卷信息。

### 步骤 10：记录执行结果

```powershell
Get-Volume -DriveLetter D | Select-Object DriveLetter, Size, SizeRemaining
```

预期结果：执行记录模板已填写，验证截图已归档。

## 6 验证方法

1. 确认卷大小、可用空间与扩容目标一致。
2. 执行 chkdsk /scan 无错误。
3. 业务应用读写测试通过。
4. 巡检磁盘健康状态为 Healthy。

## 7 回滚 / 恢复

- 在线扩展一般不可直接缩小卷；回滚需在备份环境恢复快照或重新格式化。
- 若误格式化，立即停止写入并使用数据恢复工具，必要时从备份恢复。

```powershell
# 恢复备份后重新挂载卷
Get-Volume | Select-Object DriveLetter, FileSystemLabel
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 扩展按钮灰色 | 未分配空间不在右侧，考虑新建卷或移动分区 |
| 扩展后空间未增加 | 检查未分配空间、GPT 保留区与磁盘类型 |
| 磁盘状态 Unknown | 检查阵列、虚拟机与驱动，执行 `Update-Disk` |
| 卷损坏 | chkdsk /f 修复，仍异常则恢复备份 |

## 9 注意事项

1. 扩容前务必备份，格式化操作不可逆。
2. 动态磁盘转基本磁盘前评估风险，不建议生产使用动态磁盘。
3. ReFS 卷扩展需使用 `Resize-Partition` 或 GUI，不支持 chkdsk。
4. 扩容后观察 24 小时磁盘性能。

## 10 执行记录模板

| 日期 | 服务器 | 磁盘 | 卷 | 扩容前 | 扩容后 | 操作人 | 审核人 | 验证 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | SRV-WIN-01 | Disk 0 | D: | 100GB | 200GB | 运维工程师 | 运维主管 | 通过 |

## 11 相关 SOP 链接

- [OPS-SRV-101 Windows 服务器日常巡检](./OPS-SRV-101-日常巡检.md)
- [OPS-SRV-107 Windows 事件日志查看与清理](./OPS-SRV-107-事件日志查看与清理.md)
- [OPS-BKP-002 服务器文件备份](../运维SOP目录.md)
- [OPS-SRV-108 Windows 性能高占用排查](./OPS-SRV-108-性能高占用排查.md)
