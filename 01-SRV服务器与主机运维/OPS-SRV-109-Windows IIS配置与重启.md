# OPS-SRV-109 Windows IIS配置与重启 SOP

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SRV-109 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的
规范 Windows Server 2019/2022 上 IIS（Internet Information Services）网站、应用程序池与绑定的配置与重启流程，确保站点可用且重启后自动恢复。
统一 IIS 版本、应用程序池回收与日志标准，保障 Web 应用在 MySQL 8.0、Redis 7、Docker、Kubernetes 1.29 环境下的稳定运行。
执行后站点 HTTP 状态应为 `200`，响应时间应 < 2 秒，应用程序池状态应为 `Started`。

## 2 适用范围
适用于 Windows Server 2019 与 Windows Server 2022 的物理机与虚拟机。
适用于 IIS 10.0 的网站新建、应用程序池配置、HTTP/HTTPS 绑定、SSL 证书绑定与重启场景。
适用于 ASP.NET、PHP、Node.js、静态站点托管；不适用于 Nginx/Apache 场景（见 OPS-SRV-111）。

## 3 角色与职责
| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行 IIS 安装、站点与应用程序池配置、重启与验证 |
| 运维主管 | 审核站点与端口变更，批准生产执行窗口 |
| 系统管理员 | 确认业务低峰期，变更后观察 CPU 与响应时间 24 小时 |
| 应用负责人 | 确认网站根目录、虚拟目录与证书有效期 |
生产变更须在低峰期（建议 22:00–08:00）进行，并取得运维主管批准。

## 4 前置条件
已通过 RDP 以管理员账户登录，执行 `Get-CimInstance Win32_OperatingSystem` 确认版本为 Windows Server 2019/2022。
已确认 IIS 角色状态：`Get-WindowsFeature Web-Server` 输出 `InstallState` 为 `Available` 或 `Installed`。
已准备网站根目录（如 `D:\wwwroot\site`）、SSL 证书文件（`.pfx`）及密码。
已确认端口未被占用：`netstat -ano | findstr :80` 与 `:443` 无其他进程占用。
已备份 `C:\Windows\System32\inetsrv\config\applicationHost.config` 为同目录 `.bak.YYYY-MM-DD`。

## 5 操作步骤
### 步骤 1：安装 IIS 与必要组件
操作：以管理员 PowerShell 执行 `Install-WindowsFeature Web-Server -IncludeManagementTools`。
预期结果：输出 `Success : True`，`Get-WindowsFeature Web-Server` 的 `InstallState` 为 `Installed`。
### 步骤 2：确认 IIS 服务状态
操作：执行 `Get-Service W3SVC, WAS`，查看 `Status`。
预期结果：`W3SVC`（World Wide Web Publishing Service）与 `WAS`（WAS）均为 `Running`，启动类型为 `Automatic`。
### 步骤 3：创建应用程序池
操作：在 IIS 管理器中新建应用程序池，命名如 `AppPool-Site01`，选择 `.NET CLR 版本 = 无托管代码` 或 `v4.0`，托管管道模式按应用要求选 `集成`。
预期结果：应用程序池状态为 `Started`，标识为 `ApplicationPoolIdentity`，最大工作进程数 ≥ 1。
### 步骤 4：创建网站与绑定
操作：在 IIS 管理器新建网站，物理路径设为 `D:\wwwroot\site`，绑定 HTTP `80` 与 HTTPS `443`，主机名按域名填写。
预期结果：网站状态为 `Started`，`Get-WebSite` 能列出该网站，`netstat -ano | findstr :80` 显示 `LISTENING`。
### 步骤 5：配置应用程序池回收
操作：在应用程序池高级设置中设 `Regular Time Interval = 29:55:00`（每日 30 分钟内回收一次），`Idle Timeout = 20 分钟`。
预期结果：回收间隔 < 30 分钟，避免 IIS 进程长期占用内存 > 1 GB。
### 步骤 6：绑定 SSL 证书
操作：导入证书 `Import-Certificate -FilePath D:\cert.pfx`，在 `443` 绑定中选择该证书，协议选 `TLS 1.2`。
预期结果：`https://域名` 返回 `200`，证书有效期 ≥ 30 天，浏览器无证书警告。
### 步骤 7：配置日志与目录权限
操作：日志目录设为 `D:\Logs\IIS`，格式 `W3C`，保留 30 天；网站目录赋予 `IIS_IUSRS` 读取权限。
预期结果：`D:\Logs\IIS` 每日生成日志文件，大小约 1–50 MB，`icacls` 权限校验通过。
### 步骤 8：回收应用程序池验证
操作：执行 `Restart-WebAppPool -Name AppPool-Site01`，等待 10 秒后执行 `Get-WebAppPoolState -Name AppPool-Site01`。
预期结果：状态为 `Started`，`curl.exe -I http://localhost` 返回 `HTTP/1.1 200 OK`。
### 步骤 9：重启 IIS 服务验证
操作：执行 `iisreset`，等待 30 秒后执行 `Get-Service W3SVC` 与 `curl.exe -I http://localhost`。
预期结果：`W3SVC` 为 `Running`，站点返回 `200`，响应时间 < 2 秒。
### 步骤 10：重启服务器验证持久性
操作：在维护窗口重启服务器，登录后执行 `Get-Service W3SVC` 与 `curl.exe -I https://域名`。
预期结果：开机 3 分钟内 IIS 自动启动，站点返回 `200`，无 404/500 错误。

## 6 验证方法
执行 `Get-Service W3SVC, WAS`：两者均为 `Running`，启动类型 `Automatic`。
执行 `Get-WebSite` 与 `Get-WebBinding`：网站 `Started`，绑定端口与主机名正确。
执行 `curl.exe -I http://localhost` 与 `https://域名`：均返回 `HTTP/1.1 200 OK`，响应时间 < 2 秒。
执行 `Get-WebAppPoolState`：应用程序池为 `Started`。
执行 `netstat -ano | findstr :443`：`443` 为 `LISTENING`，进程为 `System` 或 `w3wp.exe`。
在 Grafana 查看 IIS 监控：CPU < 80%，内存 < 80%，24 小时无 5xx 错误率 > 1%。

## 7 回滚/恢复方法
若站点异常，执行 `iisreset /stop` 后恢复备份的 `applicationHost.config`，再执行 `iisreset /start`。
恢复备份：`Copy-Item C:\Windows\System32\inetsrv\config\applicationHost.config.bak.YYYY-MM-DD -Destination C:\Windows\System32\inetsrv\config\applicationHost.config -Force`。
若应用程序池异常，执行 `Stop-WebAppPool` 后 `Start-WebAppPool`，再验证 `curl.exe -I` 返回 `200`。
若证书绑定异常，删除 `443` 绑定后重新绑定原证书，验证 `https` 返回 `200`。
回滚后执行 `Get-Service W3SVC` 与站点 `curl` 验证，确认与变更前一致并记录。

## 8 异常处理
站点返回 `404`：检查物理路径与默认文档（`default.aspx`/`index.html`），`Get-WebConfiguration -Filter system.webServer/defaultDocument`。
站点返回 `500.19`：查看 `C:\Windows\System32\inetsrv\config\applicationHost.config` 语法，执行 `iisreset` 后复测。
站点返回 `503`：应用程序池为 `Stopped`，执行 `Start-WebAppPool -Name AppPool-Site01`。
`443` 绑定冲突：执行 `netstat -ano | findstr :443` 找到占用 PID，用 `taskkill /PID <PID> /F` 结束，重新绑定。
IIS 启动失败：执行 `Get-EventLog -LogName System -Newest 20 | Select-Object Message`，查看 `W3SVC` 错误，必要时执行 `sfc /scannow`。

## 9 注意事项
生产环境不要直接在 IIS 管理器中随意改端口，`80/443` 被占用会导致绑定失败。
应用程序池回收间隔建议 < 30 分钟，避免长期运行导致内存泄漏（> 1 GB）。
SSL 证书须提前 30 天续期，续期后重新绑定 `443` 并执行 `iisreset`。
网站目录权限不要给 `Everyone` 完全控制，至少限制为 `IIS_IUSRS` 读取、`SYSTEM` 完全控制。
修改 `applicationHost.config` 前务必备份，误改会导致 IIS 无法启动。

## 10 执行记录模板
| 执行日期 | 服务器/IP | IIS 版本 | 网站名称 | 应用程序池 | 绑定端口 | 执行人 | 审核人 | 验证结果 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-30 |  | 10.0 |  |  | 80/443 |  |  |  |
记录要求：每次配置或重启填写一行，验证结果须写明 `curl` 状态码与响应时间。

## 11 相关 SOP 链接
- OPS-SRV-110 Windows 服务器上线初始化
- OPS-SRV-111 Nginx/Apache 配置与重启
- OPS-SRV-017 Swap 配置与调整
- DB-001 MySQL 8.0 安装与调优
- BKP-001 磁盘数据备份与恢复
