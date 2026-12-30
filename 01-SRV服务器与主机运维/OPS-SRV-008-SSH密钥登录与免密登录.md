# OPS-SRV-008 SSH 密钥登录与免密登录 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SRV-008 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

规范 Rocky Linux 9 与 Ubuntu 22.04 的 SSH 密钥生成、免密登录与免密管理配置，替代密码登录并提升安全等级。目标为使用 ED25519 密钥登录成功率 100%，登录延迟 ≤ 3 秒，私钥权限 600、公钥文件权限 644。

## 2 适用范围

- 适用于 Rocky Linux 9 与 Ubuntu 22.04 的 SSH 客户端与服务端。
- 适用于运维工程师、自动化脚本与 Ansible 登录免密场景。
- 适用于 MySQL、Redis、Docker、Kubernetes 1.29 主机的远程管理。
- 不适用于堡垒机与 VPN 登录，相关场景按堡垒机规范执行。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 生成密钥、部署公钥、配置免密与客户端配置 |
| 运维主管 | 审批 root 免密与批量免密变更 |
| 安全工程师 | 检查密钥长度、过期与审计日志 |
| 值班人员 | 故障时用密码登录兜底并恢复密钥 |

## 4 前置条件

- 已获得 root 或 sudo 权限，可执行 `ssh`、`ssh-keygen`、`systemctl`。
- 已确认目标主机 IP、用户名与初始密码可用，端口 22 可达：`nc -vz <IP> 22`。
- 已备份原 `~/.ssh/` 目录：`cp -a ~/.ssh /root/backup/ssh-backup`。
- 已确认禁用密码登录前保留一个可用 SSH 会话，避免锁死。

## 5 操作步骤

### 步骤 1：生成 ED25519 密钥对
- 操作：在客户端执行 `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C "ops@company"`，设置强口令。
- 预期结果：生成 `id_ed25519`（私钥）与 `id_ed25519.pub`（公钥），私钥权限自动为 600。

### 步骤 2：将公钥部署到目标主机
- 操作：执行 `ssh-copy-id -i ~/.ssh/id_ed25519.pub <用户>@<IP>`，输入密码确认。
- 预期结果：公钥追加至目标 `~/.ssh/authorized_keys`，文件权限为 600。

### 步骤 3：修正目录与文件权限
- 操作：在目标主机执行 `chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys && chmod 644 ~/.ssh/id_ed25519.pub`。
- 预期结果：`ls -l ~/.ssh/` 显示权限正确，SELinux 主机执行 `restorecon -Rv ~/.ssh`。

### 步骤 4：验证免密登录
- 操作：执行 `ssh -i ~/.ssh/id_ed25519 -o BatchMode=yes <用户>@<IP> 'hostname && date'`。
- 预期结果：无需密码返回主机名与时间，登录耗时 ≤ 3 秒。

### 步骤 5：配置客户端免密别名
- 操作：编辑 `~/.ssh/config`，添加 `Host srv-01`、`HostName`、`User`、`IdentityFile ~/.ssh/id_ed25519`、`ServerAliveInterval 60`。
- 预期结果：执行 `ssh srv-01 'hostname'` 可免密登录，`ssh -G srv-01 | grep user` 显示正确用户。

### 步骤 6：批量免密部署
- 操作：循环执行 `for ip in 10.0.0.11 10.0.0.12; do ssh-copy-id -i ~/.ssh/id_ed25519.pub ops@$ip; done`。
- 预期结果：每台主机 `ssh ops@$ip 'hostname'` 均免密成功，失败率 0%。

### 步骤 7：配置免密 sudo（按需）

- 操作：在目标主机 `/etc/sudoers.d/ops` 添加 `ops ALL=(ALL) NOPASSWD:ALL`，执行 `visudo -cf /etc/sudoers.d/ops`。
- 预期结果：`ssh srv-01 'sudo -n hostname'` 无密码返回主机名，校验无语法错误。

### 步骤 8：服务端禁用密码登录（可选）

- 操作：编辑 `/etc/ssh/sshd_config`，设置 `PasswordAuthentication no`、`PubkeyAuthentication yes`，执行 `systemctl restart sshd`。
- 预期结果：密码登录提示 Permission denied，密钥登录仍成功；保留当前会话验证后再关闭。

### 步骤 9：验证多用户与 root 免密

- 操作：分别用 `ops` 与 `root` 执行 `ssh -i ~/.ssh/id_ed25519 <用户>@<IP> 'id'`。
- 预期结果：均返回对应 UID，root 免密需运维主管审批后执行。

### 步骤 10：设置密钥过期与备份

- 操作：将私钥存入密码柜，记录指纹 `ssh-keygen -lf ~/.ssh/id_ed25519.pub`；设置 90 天更换提醒。
- 预期结果：指纹记录在执行记录中，私钥仅存于密码柜与客户端，服务器端无私钥副本。

## 6 验证方法

- 执行 `ssh -v <用户>@<IP> 'hostname'`，日志显示 `Server accepts key` 与 `Authenticated`。
- 执行 `ssh -o BatchMode=yes <用户>@<IP> 'echo ok'`，返回 ok 且无密码提示。
- 执行 `ls -l ~/.ssh/authorized_keys`，权限为 600，`~/.ssh` 为 700。
- 执行 `systemctl status sshd`，状态为 active（running）。
- 在 3 台不同主机重复验证，全部免密成功。

## 7 回滚/恢复方法

- 免密失效时恢复备份 `~/.ssh/authorized_keys`，执行 `chmod 600` 后重新验证。
- 禁用密码登录后锁死时，用控制台或保留会话执行 `PasswordAuthentication yes` 并重启 sshd。
- 私钥丢失时用密码登录重新 `ssh-copy-id` 部署新公钥，旧公钥从 `authorized_keys` 删除。
- 回滚后重新执行第 6 节验证，确认 10 分钟内可稳定登录。

## 8 异常处理

- 登录提示 Permissions 0600：执行 `chmod 600 ~/.ssh/id_ed25519` 与 `chmod 700 ~/.ssh` 后重试。
- 公钥未生效：执行 `cat ~/.ssh/authorized_keys` 检查换行与空格，`restorecon -Rv ~/.ssh` 修复 SELinux。
- 登录慢 > 5 秒：编辑 `sshd_config` 设置 `UseDNS no` 并重启 sshd。
- 免密后仍要密码：检查 `ssh -G <IP> | grep identityfile` 与 `authorized_keys` 内容一致。

## 9 注意事项

- 私钥禁止上传至服务器、Git 与聊天工具，仅存客户端与密码柜。
- ED25519 优先，RSA 需 ≥ 4096 位；禁止使用 DSA。
- 禁用密码登录前必须双人验证密钥登录可用。
- 定期审计 `authorized_keys`，离职人员公钥 24 小时内删除。

## 10 执行记录模板

| 日期 | 客户端 | 目标主机 | 用户 | 密钥类型 | 指纹（前 16 位） | 结果 | 执行人 | 审核人 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-30 | ops-pc | 10.0.0.11 | ops | ED25519 | SHA256:abcd1234 | 成功 | 张三 | 李四 |
|  |  |  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- OPS-SRV-005 CPU/内存占用过高排查与处理
- OPS-SRV-006 Linux 系统服务启停、重启与自启动配置
- OPS-SRV-007 系统时间、时区与 NTP 同步配置
- OPS-SEC-001 主机安全加固基线
- OPS-SEC-002 堡垒机登录管理
