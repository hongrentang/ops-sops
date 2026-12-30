# OPS-SRV-102 Windows 用户、组与权限管理 SOP

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-SRV-102 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Windows Server 2019 / 2022 |

---

## 1 目的

规范 Windows Server 本地用户、组与 NTFS/共享权限的新增、变更、停用与删除流程，实现最小权限原则，避免越权与账号失控。

## 2 适用范围

- 适用域成员服务器的本地用户与组管理；域用户管理以 AD 为准。
- 适用新增运维账号、业务账号、服务账号及离职交接。
- 不含域控制器（DC）管理与 GPO 策略，见 OPS-SEC-001。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 按单创建账号、配置组与权限、记录变更 |
| 运维主管 | 审批账号创建、权限变更与回收 |
| 业务负责人 | 申请账号并确认权限范围 |
| 安全管理员 | 审计账号与权限，定期复核 |

## 4 前置条件

1. 具备管理员权限且已备份当前用户列表。
2. 已获得账号申请单与权限清单（含组名、目录、读写范围）。
3. 服务账号密码已存放于密码库，不使用弱口令。
4. 变更窗口已确认，生产变更需走 OPS-REL-001。

## 5 操作步骤

### 步骤 1：导出当前用户与组基线

```powershell
Get-LocalUser | Select-Object Name, Enabled, LastLogon, PasswordExpires
Get-LocalGroupMember -Group "Administrators" | Select-Object Name, PrincipalSource
net user > C:\Ops\Baseline\users_before.txt
```

预期结果：基线文件已保存，可用于回滚比对。

### 步骤 2：创建本地用户

```powershell
New-LocalUser -Name "ops_zhangsan" -FullName "张三" -Description "运维工程师" `
  -Password (ConvertTo-SecureString "Temp!Pass2026" -AsPlainText -Force) `
  -PasswordNeverExpires:$false -UserMayNotChangePassword:$false
```

预期结果：用户创建成功，初始密码为临时密码且需首次登录修改。

### 步骤 3：创建或确认组

```powershell
New-LocalGroup -Name "OpsReadOnly" -Description "只读运维组"
Get-LocalGroup -Name "OpsReadOnly"
```

预期结果：组创建成功或已存在。

### 步骤 4：将用户加入组

```powershell
Add-LocalGroupMember -Group "OpsReadOnly" -Member "ops_zhangsan"
Add-LocalGroupMember -Group "Administrators" -Member "ops_zhangsan"  # 仅管理员账号
Get-LocalGroupMember -Group "OpsReadOnly"
```

预期结果：成员列表包含新用户。

### 步骤 5：配置 NTFS 权限

```powershell
icacls "D:\Data" /grant "ops_zhangsan:(OI)(CI)M" /T
icacls "D:\Data" /show
# PowerShell 方式（需 NTFS 权限模块）
$acl = Get-Acl "D:\Data"; $acl | Format-List
```

预期结果：用户对 D:\Data 拥有修改权限，继承子项生效。

### 步骤 6：配置共享权限

```powershell
New-SmbShare -Name "DataShare" -Path "D:\Data" -FullAccess "Administrators" -ReadAccess "OpsReadOnly"
Get-SmbShare -Name "DataShare" | Select-Object Name, Path
net share
```

预期结果：共享已创建，读写权限与申请单一致。

### 步骤 7：设置密码策略与登录限制

```powershell
net user ops_zhangsan /PasswordChg:Yes
# 域环境下另行配置组策略：密码最短长度 12、复杂度开启
secpol.msc  # 打开本地安全策略检查
```

预期结果：密码到期提醒开启，策略符合基线。

### 步骤 8：停用或删除用户

```powershell
Disable-LocalUser -Name "ops_zhangsan"
Remove-LocalUser -Name "ops_zhangsan"  # 确认无业务依赖后执行
net user ops_zhangsan /delete
```

预期结果：账号停用或删除后无法登录，相关任务已转移。

### 步骤 9：验证登录与权限

```powershell
# 以新账号 RDP 登录，执行只读与写入测试
Test-Path "D:\Data\test.txt"
Set-Content "D:\Data\test.txt" "ok"
whoami
```

预期结果：登录成功，权限测试通过。

### 步骤 10：记录与归档

```powershell
Get-LocalUser -Name "ops_zhangsan" | Export-Csv "C:\Ops\Record\OPS-SRV-102_$(Get-Date -Format yyyyMMdd).csv" -NoTypeInformation
```

预期结果：执行记录模板已填写并归档。

## 6 验证方法

1. 核对用户、组、NTFS、共享四项权限与申请单一致。
2. 以新账号实测登录、读写与越权访问。
3. 检查 Administrators 组无多余成员。
4. 运维主管复核并签字。

## 7 回滚 / 恢复

```powershell
# 删除新增用户与组、恢复权限
Remove-LocalGroupMember -Group "OpsReadOnly" -Member "ops_zhangsan"
icacls "D:\Data" /remove:g "ops_zhangsan"
Remove-SmbShare -Name "DataShare" -Force
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 用户名已存在 | 改用唯一后缀或先停用旧账号 |
| 权限未生效 | 检查继承、刷新 ACL 与重新登录 |
| 共享访问拒绝 | 检查防火墙 445 端口与 SMB 服务 |
| 密码过期登录失败 | 管理员重置密码并强制修改 |

## 9 注意事项

1. 禁止共用 administrator 账号，优先使用独立账号。
2. 服务账号密码不得与人员账号相同，定期更换。
3. 离职账号 24 小时内停用，7 天内删除。
4. 权限变更后保留申请单与截图备查 1 年。

## 10 执行记录模板

| 日期 | 服务器 | 账号 | 操作类型 | 组 | 目录/共享 | 操作人 | 审核人 | 状态 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | SRV-WIN-01 | ops_zhangsan | 新增 | OpsReadOnly | D:\Data | 运维工程师 | 运维主管 | 已完成 |

## 11 相关 SOP 链接

- [OPS-SRV-101 Windows 服务器日常巡检](./OPS-SRV-101-日常巡检.md)
- [OPS-SRV-104 Windows 服务启停与自启动配置](./OPS-SRV-104-服务启停与自启动.md)
- [OPS-SRV-106 Windows 远程桌面（RDP）与远程管理配置](./OPS-SRV-106-RDP与远程管理.md)
- [OPS-SEC-003 账号口令管理与定期更换](../运维SOP目录.md)
