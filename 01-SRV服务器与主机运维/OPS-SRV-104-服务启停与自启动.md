# OPS-SRV-104 Windows 服务启停与自启动配置 SOP

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-SRV-104 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Windows Server 2019 / 2022 |

---

## 1 目的

规范 Windows 服务的启动、停止、重启与自启动配置，保障业务服务开机自启、异常自恢复，减少人工干预。

## 2 适用范围

- 适用系统服务与业务服务（IIS、SQL Server、WinRM 等）。
- 适用服务故障重启、开机自启调整与依赖服务配置。
- 不含第三方软件安装自带的服务注册流程。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行启停、配置自启动、验证业务 |
| 运维主管 | 审批关键服务变更 |
| 业务负责人 | 确认服务影响范围 |

## 4 前置条件

1. 已记录服务原状态（StartType 与 Status）。
2. 已确认服务依赖关系：`Get-CimInstance Win32_Service`。
3. 变更窗口已确认，关键服务变更需审批。
4. 已准备服务日志与事件日志查看方法。

## 5 操作步骤

### 步骤 1：查看服务现状与依赖

```powershell
Get-Service -Name W3SVC, WinRM, Spooler | Select-Object Name, DisplayName, Status, StartType
Get-CimInstance Win32_Service -Filter "Name='W3SVC'" | Select-Object Name, StartMode, StartName, PathName
sc.exe qc W3SVC
```

预期结果：服务状态、启动类型、运行账号与可执行路径明确。

### 步骤 2：停止服务

```powershell
Stop-Service -Name W3SVC -Force -Verbose
Get-Service -Name W3SVC
```

预期结果：服务状态变为 Stopped。

### 步骤 3：启动服务

```powershell
Start-Service -Name W3SVC
Start-Service -Name W3SVC -PassThru | Select-Object Status
```

预期结果：服务状态变为 Running，启动无报错。

### 步骤 4：重启服务

```powershell
Restart-Service -Name W3SVC -Force -Verbose
# CMD 方式
net stop W3SVC && net start W3SVC
```

预期结果：服务重启后 Running，业务端口恢复监听。

### 步骤 5：设置自启动类型

```powershell
Set-Service -Name W3SVC -StartupType Automatic
Set-Service -Name Spooler -StartupType Manual
sc.exe config W3SVC start= auto
```

预期结果：StartType 与预期一致。

### 步骤 6：设置延迟启动（可选）

```powershell
# 延迟启动需在注册表或 sc.exe 中配置
sc.exe config W3SVC start= delayed-auto
```

预期结果：服务在系统启动后延迟启动，减少资源竞争。

### 步骤 7：配置服务失败恢复

```powershell
# 失败后自动重启，间隔 60 秒，最多 3 次
sc.exe failure W3SVC reset= 86400 actions= restart/60000/restart/120000/restart/300000
sc.exe failure W3SVC
```

预期结果：失败恢复策略已生效。

### 步骤 8：设置服务运行账号

```powershell
# 修改运行账号与密码（需管理员权限）
Set-Service -Name MyAppSvc -StartupType Automatic
sc.exe config MyAppSvc obj= "NT AUTHORITY\LocalSystem" type= own
```

预期结果：服务账号变更后可正常启动。

### 步骤 9：验证服务与业务

```powershell
Get-NetTCPConnection -State Listen -LocalPort 80,443,5985
Get-Service -Name W3SVC | Select-Object Name, Status, StartType
```

预期结果：端口监听正常，服务 Running。

### 步骤 10：记录执行结果

```powershell
Get-Service | Where-Object {$_.Name -in 'W3SVC','WinRM'} | Export-Csv "C:\Ops\Record\svc_$(Get-Date -Format yyyyMMdd).csv" -NoTypeInformation
```

预期结果：执行记录模板已填写。

## 6 验证方法

1. 核对服务 Status 为 Running、StartType 符合要求。
2. 重启服务器后服务自动启动。
3. 业务端口与应用功能测试通过。
4. 模拟服务停止，失败恢复策略生效。

## 7 回滚 / 恢复

```powershell
# 恢复原启动类型与账号
Set-Service -Name W3SVC -StartupType Automatic
sc.exe config W3SVC start= auto
sc.exe failure W3SVC reset= 0 actions= none
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 服务启动失败 1053 | 检查可执行路径、账号权限与依赖 |
| 服务停止超时 | `Stop-Service -Force` 或任务管理器结束进程 |
| 自启未生效 | 检查 StartType、延迟启动与注册表 |
| 依赖服务未启动 | 先启动依赖服务再启动主服务 |

## 9 注意事项

1. 修改关键服务（如 EventLog、WinRM）前确认影响。
2. 服务账号密码到期会导致开机启动失败，定期更换。
3. 批量重启服务须按依赖顺序执行。
4. 服务变更保留原配置截图备查。

## 10 执行记录模板

| 日期 | 服务器 | 服务名 | 操作 | 启动类型 | 操作人 | 审核人 | 验证 |
|---|---|---|---|---|---|---|---|
| 2026-12-30 | SRV-WIN-01 | W3SVC | 重启 | Automatic | 运维工程师 | 运维主管 | 通过 |

## 11 相关 SOP 链接

- [OPS-SRV-101 Windows 服务器日常巡检](./OPS-SRV-101-日常巡检.md)
- [OPS-SRV-109 Windows IIS 配置与重启](./OPS-SRV-109-IIS配置与重启.md)
- [OPS-SRV-106 Windows 远程桌面（RDP）与远程管理配置](./OPS-SRV-106-RDP与远程管理.md)
- [OPS-SRV-107 Windows 事件日志查看与清理](./OPS-SRV-107-事件日志查看与清理.md)
