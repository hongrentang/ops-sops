# OPS-SRV-108 Windows 性能高占用排查 SOP

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-SRV-108 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Windows Server 2019 / 2022 |

---

## 1 目的

规范 Windows Server CPU、内存、磁盘与网络高占用的定位与处理流程，快速找出瓶颈进程并恢复系统性能。

## 2 适用范围

- 适用 CPU、内存、磁盘 I/O、网络占用异常的生产与测试服务器。
- 适用巡检发现异常后的一线排查与处理。
- 不含应用层慢查询优化，见 OPS-DB-005。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 采集性能数据、定位进程、处理异常 |
| 运维主管 | 审批重启与杀进程操作 |
| 业务负责人 | 确认业务影响与恢复要求 |

## 4 前置条件

1. 具备管理员权限，可查看性能监视器与进程。
2. 已确认异常阈值：CPU >85%、内存 >85%、磁盘队列 >2 持续 5 分钟。
3. 已记录异常开始时间与业务现象。
4. 杀进程与重启操作已审批。

## 5 操作步骤

### 步骤 1：查看 CPU 高占用进程

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 Id, ProcessName, CPU, WorkingSet
Get-Counter '\Processor(_Total)\% Processor Time' -SampleInterval 1 -MaxSamples 5
```

预期结果：CPU 占用最高的进程已列出，持续峰值已确认。

### 步骤 2：查看内存占用进程

```powershell
Get-Process | Sort-Object WorkingSet -Descending | Select-Object -First 10 Id, ProcessName, @{N="内存MB";E={[math]::Round($_.WorkingSet/1MB,1)}}
Get-Counter '\Memory\% Committed Bytes In Use','\Memory\Available MBytes'
```

预期结果：内存占用最高的进程已列出，可用内存低于 1GB 时报警。

### 步骤 3：查看磁盘 I/O

```powershell
Get-Counter '\PhysicalDisk(_Total)\% Disk Time','\PhysicalDisk(_Total)\Avg. Disk Queue Length' -SampleInterval 1 -MaxSamples 5
Get-CimInstance Win32_PerfFormattedData_PerfDisk_LogicalDisk | Where-Object {$_.Name -match '^[A-Z]:$'} | Select-Object Name, PercentDiskTime
```

预期结果：磁盘繁忙率与队列长度明确，定位繁忙卷。

### 步骤 4：查看网络占用

```powershell
Get-NetAdapterStatistics | Select-Object Name, ReceivedBytes, SentBytes, ReceivedDiscardedPackets
Get-Counter '\Network Interface(*)\Bytes Total/sec' -SampleInterval 1 -MaxSamples 3
```

预期结果：网络接口流量与丢包情况明确。

### 步骤 5：查看端口与连接占用

```powershell
Get-NetTCPConnection -State Established | Group-Object OwningProcess | Sort-Object Count -Descending | Select-Object -First 10 Name, Count
netstat -ano | findstr "ESTABLISHED"
```

预期结果：连接数异常的进程已定位。

### 步骤 6：结束异常进程

```powershell
Stop-Process -Id 1234 -Force
# 或 CMD
taskkill /PID 1234 /F
```

预期结果：进程结束，CPU/内存占用回落。

### 步骤 7：检查服务与计划任务

```powershell
Get-Service | Where-Object {$_.Status -eq 'Running'} | Sort-Object Name
Get-ScheduledTask | Where-Object {$_.State -eq 'Running'} | Select-Object TaskName
```

预期结果：异常服务或计划任务已识别并处理。

### 步骤 8：检查事件日志与驱动

```powershell
Get-EventLog -LogName System -EntryType Error -Newest 10 | Select-Object TimeGenerated, Source, EventID
Get-PnpDevice -Status Error | Select-Object FriendlyName
```

预期结果：无硬件或驱动错误。

### 步骤 9：重启关键服务验证

```powershell
Restart-Service -Name W3SVC -Force
Get-Counter '\Processor(_Total)\% Processor Time' -SampleInterval 1 -MaxSamples 3
```

预期结果：重启后性能恢复正常。

### 步骤 10：记录排查结果

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 | Export-Csv "C:\Ops\Record\perf_$(Get-Date -Format yyyyMMdd).csv" -NoTypeInformation
```

预期结果：执行记录模板已填写，根因已记录。

## 6 验证方法

1. CPU、内存、磁盘、网络指标回落至正常阈值。
2. 业务功能测试通过。
3. 观察 30 分钟无再次峰值。
4. 运维主管复核并签字。

## 7 回滚 / 恢复

```powershell
# 若误杀关键进程，重新启动对应服务
Start-Service -Name W3SVC
# 若重启服务导致业务异常，恢复原配置
Set-Service -Name W3SVC -StartupType Automatic
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| CPU 100% 但进程不明 | 使用性能监视器资源监视器定位线程 |
| 内存持续增长 | 检查内存泄漏进程，重启服务或升级内存 |
| 磁盘队列 >5 | 检查磁盘健康、碎片与 I/O 峰值 |
| 网络丢包严重 | 检查网卡驱动、交换机与线缆 |

## 9 注意事项

1. 杀进程前确认进程归属，避免误杀系统进程。
2. 性能数据须连续采样 5 分钟以上，避免偶发峰值误判。
3. 高占用处理后观察 24 小时并记录根因。
4. 频繁高占用须评估硬件扩容。

## 10 执行记录模板

| 日期 | 服务器 | 类型 | 峰值 | 进程/服务 | 处理 | 操作人 | 审核人 | 验证 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | SRV-WIN-01 | CPU | 95% | svchost | 重启服务 | 运维工程师 | 运维主管 | 通过 |

## 11 相关 SOP 链接

- [OPS-SRV-101 Windows 服务器日常巡检](./OPS-SRV-101-日常巡检.md)
- [OPS-SRV-104 Windows 服务启停与自启动配置](./OPS-SRV-104-服务启停与自启动.md)
- [OPS-SRV-107 Windows 事件日志查看与清理](./OPS-SRV-107-事件日志查看与清理.md)
- [OPS-SRV-103 Windows 磁盘扩容与磁盘管理](./OPS-SRV-103-磁盘扩容与管理.md)
