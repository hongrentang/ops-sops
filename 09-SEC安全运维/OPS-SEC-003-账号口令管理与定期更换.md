# OPS-SEC-003 账号口令管理与定期更换 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SEC-003 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每月 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Rocky 9、Ubuntu 22.04、Windows Server 2019/2022、MySQL 8.0、Redis 7、Nginx、Kubernetes 1.29 |

> 口令复杂度：长度 ≥ 12 位、含大小写+数字+符号、禁连续/重复字符与人名/IP；到期前 7 天提醒、到期强制更换。

---

## 1 目的

统一 Linux/Windows/数据库账号口令的复杂度、有效期、历史复用与保管规则，每月到期强制更换，消除弱口令与长期口令风险。

## 2 适用范围

- 主机账号（root、运维、业务）、MySQL `root` 与业务账号、Redis 密码、Nginx/K8s Secret、堡垒机账号。
- 不含：第三方 SaaS 账号（按供应商策略）、一次性应急账号（≤ 24 小时）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行更换、检查过期账号、更新口令台账 |
| 运维主管 | 审批更换、抽查复杂度、签署记录 |
| DBA | MySQL/Redis 口令更换与应用同步 |
| 业务负责人 | 确认应用连接串同步、发布窗口 |

## 4 前置条件

- **账号**：`root`/`sudo`、Windows 管理员、MySQL `root`（`mysql_native_password`/`caching_sha2_password`）、Redis 管理员。
- **工具**：`chage`、`passwd`、`pam_pwquality`、`PowerShell`、`mysql` 客户端、`redis-cli`、`kubectl`。
- **备份**：更换前备份口令台账（加密存放）、MySQL `SELECT user,host FROM mysql.user;`、应用配置备份。
- **变更单**：批量更换走 OPS-REL-001；维护窗口：业务口令更换须在发布窗口内并与应用发布同步。
- **保管**：口令存放于密码保险箱（如 HashiCorp Vault / 堡垒机），禁止明文 Excel 与聊天记录。

## 5 操作步骤

### 步骤 1：盘点账号与到期

- **目的**：先查再改。
- **操作**：

```bash
getent passwd | awk -F: '$3>=1000 || $1=="root" {print $1}' | xargs -I{} sh -c 'echo "== {}"; chage -l {} | grep -E "Last|Maximum|Password expires"'
awk -F: '$2!~/!|\*/ {print $1}' /etc/shadow   # 空口令/未锁定检查
```

MySQL：`SELECT user,host,account_locked FROM mysql.user;`；Redis：`redis-cli CONFIG GET requirepass`（仅确认存在）。

- **预期结果**：账号清单含到期日；空口令账号清零。

### 步骤 2：设置口令策略（Linux）

- **目的**：复杂度与有效期强制。
- **操作**：

```bash
dnf install -y libpwquality   # Rocky; Ubuntu: apt install -y libpwquality-tools
cat > /etc/security/pwquality.conf <<'EOF'
minlen = 12
dcredit = -1
ucredit = -1
ocredit = -1
lcredit = -1
maxrepeat = 2
dictpath = /usr/share/dict
EOF
chage -M 90 -W 7 -I 7 -m 1 root   # 90 天过期、提前 7 天提醒、1 天内不可改
```

- **预期结果**：`passwd` 输入弱口令时报错；`chage -l root` 显示 Maximum 90 天。

### 步骤 3：设置口令策略（Windows）

- **目的**：与 Linux 对齐。
- **操作**：

```powershell
# 组策略: 密码最短长度 12、复杂性开启、90 天过期、历史 5 个
net accounts /minpwlen:12 /maxpwage:90 /uniquepw:5
```

- **预期结果**：`net accounts` 显示 MinPasswordLength 12、MaxPasswordAge 90 天。

### 步骤 4：更换 Linux 口令

- **目的**：到期强制更换。
- **操作**：

```bash
passwd root; passwd opsadmin   # 交互输入新口令（≥12 位，含 4 类字符）
chage -l root | grep -E 'Last|expires'
```

- **预期结果**：`Last password change` 更新为当日；登录验证成功。

### 步骤 5：更换 MySQL 口令

- **目的**：数据库口令到期更换且应用同步。
- **操作**：

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'New_Strong_Pass!2026';
ALTER USER 'app_user'@'%' IDENTIFIED BY 'App_New_Pass!2026';
FLUSH PRIVILEGES;
SELECT user,host FROM mysql.user;
```

- **预期结果**：新口令登录成功；应用连接串同步后业务验证通过。

### 步骤 6：更换 Redis 口令

- **目的**：Redis 7 口令更换。
- **操作**：

```bash
redis-cli -a OLD_PASS CONFIG SET requirepass 'New_Redis_Pass!2026'
redis-cli -a 'New_Redis_Pass!2026' PING   # 应返回 PONG
redis-cli CONFIG GET requirepass
```

- **预期结果**：新口令 `PING` 返回 PONG；旧口令失效。

### 步骤 7：更换 K8s / Nginx 密钥

- **目的**：Secret 与 htpasswd 同步。
- **操作**：

```bash
kubectl patch secret app-secret -p '{"stringData":{"password":"New_K8s_Pass!2026"}}' --type=merge -n prod
htpasswd -Bbn appuser 'New_Nginx_Pass!2026' >> /etc/nginx/.htpasswd
nginx -t && systemctl reload nginx
```

- **预期结果**：`kubectl get secret -n prod -o yaml` 已更新；Nginx 访问验证通过。

### 步骤 8：更新台账与保险箱

- **目的**：可追溯、可找回。
- **操作**：在密码保险箱更新新口令、到期日（+90 天）、保管人；台账仅记账号、到期日、保管位置，不记明文。

- **预期结果**：保险箱版本 +1；台账到期日为当日 +90 天。

### 步骤 9：验证与提醒

- **目的**：防改错与遗忘。
- **操作**：用新口令登录各系统验证；设置到期前 7 天邮件/短信提醒（`chage -W 7` 已配，Windows 用组策略提醒）。

- **预期结果**：全部验证通过；提醒任务在监控中可见。

## 6 验证方法

- `chage -l` / `net accounts` 显示 90 天与 12 位策略。
- 旧口令登录失败、新口令成功（Linux、MySQL、Redis、K8s、Nginx 抽查）。
- 保险箱与台账到期日一致；弱口令 `passwd` 被拒绝。

## 7 回滚/恢复方法

- 口令改错：用保险箱上一版本口令登录，恢复应用连接串；MySQL 用 `ALTER USER` 恢复旧口令后 `FLUSH PRIVILEGES`。
- K8s Secret 恢复：`kubectl rollout undo deployment/app -n prod` 或重新 patch 旧值。
- Redis：`CONFIG SET requirepass` 恢复旧值并重启 `systemctl restart redis`。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 更换后应用连不上 | 检查连接串是否同步、MySQL `FLUSH PRIVILEGES`、Redis `PING` |
| `pwquality` 未生效 | 确认 `/etc/pam.d/system-auth` 含 `pam_pwquality.so` |
| 到期提醒未到 | 检查 `chage -W` 与邮件服务，手动 `chage -l` 核对 |
| 保险箱不可用 | 用纸质封存备份（双人保管）临时启用，24 小时内恢复 |

## 9 注意事项

- 更换前先确认应用连接串同步窗口，批量更换须双人复核。
- 禁止口令复用最近 5 个、禁止与用户名相同、禁止生日/电话/公司名。
- root 口令更换后立即更新堡垒机（OPS-SEC-002）与应急纸质备份。
- 口令不得写入 SOP、执行记录、聊天记录正文。

## 10 执行记录模板

| 执行人 | 时间 | 主机/系统 | 变更单 | 结果 | 异常 | 审批 |
|---|---|---|---|---|---|---|
|  | 2026-12-30 |  |  | ☐ 通过 ☐ 未通过 |  | 运维主管： |

## 11 相关 SOP 链接

- OPS-SEC-001 服务器安全加固基线
- OPS-SEC-002 堡垒机使用与权限管理
- OPS-SEC-004 漏洞扫描与补丁修复
- OPS-DB-006 MySQL 账号与权限管理
- OPS-REL-001 变更申请
