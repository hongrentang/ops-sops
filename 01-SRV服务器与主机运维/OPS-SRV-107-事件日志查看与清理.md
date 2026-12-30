# OPS-SRV-107 Windows 事件日志查看与清理 SOP

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-SRV-107 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 每周 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Windows Server 2019 / 2022 |

---

## 1 目的

规范 Windows 事件日志（System、Application、Security）的查看、筛选、导出与清理流程，及时定位故障并防止日志占满磁盘。

## 2 适用范围

- 适用所有 Windows Server 2019/2022 生产与测试服务器。
- 适用故障排查、审计追溯与日志归档清理。
- 不含业务应用日志（如 IIS、SQL Server），见 OPS-SRV-109。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 查看日志、导出归档、清理过期日志 |
| 运维主管 | 复核清理范围与保留期限 |
| 安全管理员 | 审计 Security 日志与登录事件 |

## 4 前置条件

1. 具备管理员权限，可访问事件查看器。
2. 已确认日志保留期限（默认 30 天，Security 90 天）。
3. 清理前已导出归档并验证可读。
4. 变更窗口已确认，清理操作不影响审计要求。

## 5 操作步骤

### 步骤 1：查看日志概况

```powershell
Get-EventLog -List | Select-Object Log, @{N="条目数";E={$_.Entries.Count}}, MaximumEntries
Get-WinEvent -ListLog * | Select-Object LogName, RecordCount, MaximumSizeInKilobytes
```

预期结果：各日志条目数与容量明确，无日志溢出。

### 步骤 2：筛选系统错误

```powershell
Get-EventLog -LogName System -EntryType Error -Newest 20 | Select-Object TimeGenerated, Source, EventID, Message
Get-WinEvent -FilterHashtable @{LogName='System'; Level=1,2} -MaxEvents 20
```

预期结果：红色错误已列出，重点关注 EventID 41、6008、7031、 disk 相关事件。

### 步骤 3：筛选应用错误

```powershell
Get-EventLog -LogName Application -EntryType Error -Newest 20 | Select-Object TimeGenerated, Source, EventID
Get-WinEvent -FilterHashtable @{LogName='Application'; ProviderName='*IIS*'} -MaxEvents 10
```

预期结果：应用错误来源与时间已定位。

### 步骤 4：查看安全登录日志

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4624,4625,4688} -MaxEvents 20 | Select-Object TimeCreated, Id, Message
```

预期结果：成功/失败登录记录完整，异常 IP 已识别。

### 步骤 5：导出日志归档

```powershell
wevtutil epl System "C:\Ops\Logs\System_$(Get-Date -Format yyyyMMdd).evtx"
wevtutil epl Application "C:\Ops\Logs\Application_$(Get-Date -Format yyyyMMdd).evtx"
Export-Csv -InputObject (Get-EventLog -LogName System -Newest 100) -Path "C:\Ops\Logs\system.csv" -NoTypeInformation
```

预期结果：.evtx 与 CSV 文件已保存，可重新导入查看。

### 步骤 6：检查日志文件大小

```powershell
Get-ChildItem "C:\Windows\System32\winevt\Logs\" -File | Sort-Object Length -Descending | Select-Object -First 10 Name, @{N="MB";E={[math]::Round($_.Length/1MB,1)}}
```

预期结果：单个日志文件小于 512MB，无异常膨胀。

### 步骤 7：清理过期日志

```powershell
wevtutil cl System
wevtutil cl Application
# 或 PowerShell 清除（保留导出文件）
Get-WinEvent -LogName System -Oldest | Out-Null
wevtutil cl "Microsoft-Windows-TerminalServices-LocalSessionManager/Operational"
```

预期结果：日志条目清零，磁盘空间释放。

### 步骤 8：调整日志保留策略

```powershell
wevtutil sl System /rt:true /ab:true /maxsize:52428800 /retention:true
wevtutil sl Security /maxsize:104857600
```

预期结果：日志自动覆盖旧记录，最大容量符合规范。

### 步骤 9：验证清理结果

```powershell
Get-EventLog -List | Where-Object {$_.Log -in 'System','Application'} | Select-Object Log, MaximumEntries
Get-PSDrive C | Select-Object @{N="可用GB";E={[math]::Round($_.Free/1GB,1)}}
```

预期结果：日志已清理，C 盘可用空间恢复正常。

### 步骤 10：记录执行结果

```powershell
Get-Date | Out-File "C:\Ops\Record\logclean_$(Get-Date -Format yyyyMMdd).txt"
```

预期结果：执行记录模板已填写，归档路径已登记。

## 6 验证方法

1. 核对导出文件可打开且条目完整。
2. 清理后日志条目数与磁盘空间符合预期。
3. Security 日志保留期限符合审计要求。
4. 运维主管复核并签字。

## 7 回滚 / 恢复

```powershell
# 恢复导出日志
wevtutil ep "C:\Ops\Logs\System_20261230.evtx" System
# 恢复保留策略
wevtutil sl System /rt:false /maxsize:20971520
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 日志清理失败 | 检查 EventLog 服务状态并重启 |
| 日志文件被锁定 | 停止相关服务后清理 |
| 磁盘仍满 | 检查 winevt\Logs 与 Temp 目录 |
| Security 日志丢失 | 检查审计策略与日志保留配置 |

## 9 注意事项

1. 清理前务必导出归档，误清不可恢复。
2. Security 日志清理须经安全管理员审批。
3. 保留策略调整后观察一周日志增长。
4. 归档日志保留 180 天，审计日志保留 1 年。

## 10 执行记录模板

| 日期 | 服务器 | 清理日志 | 条目数 | 归档路径 | 操作人 | 审核人 | 验证 |
|---|---|---|---|---|---|---|---|
| 2026-12-30 | SRV-WIN-01 | System/Application | 5000 | C:\Ops\Logs\ | 运维工程师 | 运维主管 | 通过 |

## 11 相关 SOP 链接

- [OPS-SRV-101 Windows 服务器日常巡检](./OPS-SRV-101-日常巡检.md)
- [OPS-SRV-108 Windows 性能高占用排查](./OPS-SRV-108-性能高占用排查.md)
- [OPS-SRV-103 Windows 磁盘扩容与磁盘管理](./OPS-SRV-103-磁盘扩容与管理.md)
- [OPS-SEC-007 安全日志审计](../运维SOP目录.md)
