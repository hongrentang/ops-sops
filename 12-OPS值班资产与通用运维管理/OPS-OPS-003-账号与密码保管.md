# OPS-OPS-003 账号与密码保管 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-OPS-003 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 存放位置 | `ops/sops/12-OPS值班资产与通用运维管理/` |

---

## 1 目的

统一生产账号与密码的创建、保管、更换与回收规范，杜绝明文散落、共用口令、离职不回收等问题，防止单点口令泄露导致整套生产系统失陷。

## 2 适用范围

适用于 Linux（Rocky Linux 9 / CentOS Stream 9 / Ubuntu 22.04）、Windows Server 2019/2022、MySQL 8.0、Redis 7、Nginx、Docker / Kubernetes 1.29、Prometheus / Grafana、堡垒机、云平台、域名与证书等全部账号与口令。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维主管 | 审批账号开通与回收，保管主密码（保险柜/密码管理器主账号） |
| 资产/账号管理员 | 创建账号、更换口令、维护密码保管库、每月审计 |
| 使用人 | 按时更换个人口令，禁止共享、禁止写在纸条/文档明文 |
| 审计人 | 每月抽查口令长度、更换周期与回收情况 |

## 4 前置条件

- **账号**：密码管理器管理员账号（推荐 Bitwarden / KeePassXC / HashiCorp Vault）、堡垒机管理员账号。
- **工具**：密码管理器（加密存储）、`openssl`、`pwgen`/`diceware` 口令生成、MySQL 8.0 客户端、Redis 7 客户端。
- **备份**：密码库每月备份并异地加密存放；更换口令前记录旧口令于保管库（不写明文文档）。
- **变更单**：生产账号新增/删除/提权须有变更单（`OPS-REL-001`）。
- **窗口**：口令更换避开业务高峰，批量更换在维护窗口（默认 22:00–06:00）执行；双人复核：更换人 + 复核人。

## 5 操作步骤

### 步骤 1：账号分级与命名规范

- **目的**：按权限分级，避免一人多权。
- **操作**：定义三级：个人账号（`zhangsan`）、共享服务账号（`svc_nginx`、`svc_mysql`）、超级账号（`root`、`Administrator`、`sys`）。命名：个人用拼音全拼，服务账号前缀 `svc_`；禁止使用 `admin`、`test` 等通用名登录生产。
- **预期结果**：账号清单含级别、用途、负责人、到期日。

### 步骤 2：口令复杂度与周期

- **目的**：满足安全基线。
- **操作**：口令长度 ≥14 位，含大小写、数字与特殊字符；超级账号每 30 天更换一次，个人账号每 90 天更换一次；Redis 7 口令每 30 天更换；MySQL 8.0 `root` 每 30 天更换。生成示例：

```bash
# 生成 20 位强口令
pwgen -s -1 20
# 或用 openssl
openssl rand -base64 24
```

- **预期结果**：口令强度检查通过，历史口令不重复最近 5 次。

### 步骤 3：创建/开通账号（Linux 示例）

- **目的**：最小权限开通。
- **操作**：

```bash
# 创建个人账号并设置过期 90 天
sudo useradd -m -s /bin/bash -e $(date -d '+90 days' +%Y-%m-%d) zhangsan
echo 'zhangsan:NewPass@2026' | sudo chpasswd
# 加入 sudo 组（仅运维）
sudo usermod -aG wheel zhangsan   # Rocky/CentOS 9
sudo usermod -aG sudo zhangsan    # Ubuntu 22.04
# MySQL 8.0 账号
mysql -uroot -p -e "CREATE USER 'zhangsan'@'%' IDENTIFIED BY 'NewPass@2026' WITH MAX_CONNECTIONS_PER_HOUR 20; GRANT SELECT, INSERT, UPDATE, DELETE ON appdb.* TO 'zhangsan'@'%'; FLUSH PRIVILEGES;"
# Redis 7 ACL
redis-cli ACL SETUSER zhangsan on '>NewPass@2026' '~*' '+@read' '-@admin'
```

- **预期结果**：账号可登录，权限最小化，登录验证通过。

### 步骤 4：存入密码保管库（禁止明文）

- **目的**：口令只存加密库，不存文档/聊天/纸条。
- **操作**：将口令录入密码管理器，条目含：系统、主机/IP、账号、口令、负责人、更换日期、下次更换日；禁止在 SOP、台账、交接单中写明文口令，只写「保管库条目编号」。
- **预期结果**：保管库可检索，条目完整；文档中无明文口令。

### 步骤 5：更换口令（双人复核）

- **目的**：到期更换且不中断业务。
- **操作**：提前 3 天提醒；更换时先更新保管库，再更新主机/服务配置，最后验证登录。示例：

```bash
# Linux root 口令
echo 'root:NewRoot@2027' | sudo chpasswd
# MySQL 8.0
mysql -uroot -p -e "ALTER USER 'root'@'localhost' IDENTIFIED BY 'NewRoot@2027'; FLUSH PRIVILEGES;"
# Redis 7
redis-cli CONFIG SET requirepass 'NewRedis@2027'
# Nginx / K8s Secret（双人复核后）
kubectl create secret generic nginx-auth --from-literal=password='New@2027' --dry-run=client -o yaml | kubectl apply -f -
```

- **预期结果**：新口令登录验证通过，旧口令失效，保管库已更新。

### 步骤 6：共享口令与服务口令管理

- **目的**：服务口令不与个人口令混用。
- **操作**：`svc_*` 账号口令每 60 天更换，配置在 K8s Secret / systemd credentials / 环境文件中，不写在脚本明文；脚本中使用 `$(cat /etc/secret/mysql.pass)` 读取。
- **预期结果**：服务重启后仍可用新口令连接。

### 步骤 7：离职与调岗回收

- **目的**：离职账号 24 小时内失效。
- **操作**：人事通知后 24 小时内：锁定个人账号（`usermod -L zhangsan`）、回收 MySQL/Redis/K8s 权限、从堡垒机移除、保管库条目移交；30 天后删除账号并记录。
- **预期结果**：离职账号无法登录，回收记录存档。

### 步骤 8：口令泄露应急

- **目的**：泄露后 1 小时内全部更换。
- **操作**：确认泄露范围后，立即更换相关全部口令（含 root、MySQL、Redis、堡垒机），检查登录日志：

```bash
# Linux 登录历史
last -n 20; grep -E 'Accepted|Failed' /var/log/secure | tail -50
# MySQL 登录
mysql -uroot -p -e "SELECT user, host FROM mysql.user;"
```

- **预期结果**：口令已更换，异常登录已定位，事故记录存档。

### 步骤 9：每月审计

- **目的**：发现过期与弱口令。
- **操作**：导出保管库到期清单（≤7 天红色预警）；检查口令长度 ≥14 位、更换周期达标；抽查 10 个账号实测登录。
- **预期结果**：审计报告存档，问题项 7 天内整改。

### 步骤 10：备份与异地保管

- **目的**：保管库丢失不致全军覆没。
- **操作**：每月将密码库加密备份至异地（加密压缩包，口令与主密码分离保管）；主密码由运维主管与备班两人共同保管。
- **预期结果**：备份可恢复验证通过。

## 6 验证方法

- 实测：用新口令登录 Linux、MySQL 8.0、Redis 7、Grafana、K8s 均成功，旧口令失败。
- 检查文档：`grep -RniE 'password\s*[:=]\s*[^$]' ops/sops/ | grep -v 'NewPass'` 无明文口令。
- 检查到期：保管库导出到期 ≤7 天条目为 0（或已处理）。

## 7 回滚/恢复方法

- 更换口令失败：用旧口令恢复（保管库保留旧口令 24 小时），再重新更换并双人复核。
- 密码库损坏：从每月异地备份恢复，验证主密码后导入。
- 账号锁定误伤：`usermod -U zhangsan` 解锁并验证登录。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 忘记口令 | 从保管库调取；无记录则按步骤 5 重新设置并双人复核 |
| 口令更换后服务中断 | 立即回滚旧口令并检查配置中残留新口令 |
| 共享口令被多人使用 | 拆分个人账号，共享账号改为服务账号 |
| 密码库主密码丢失 | 按备份流程恢复；无备份则全部口令重新生成 |

## 9 注意事项

- 危险操作前先备份：批量改口令前导出保管库快照与配置备份（`cp /etc/nginx/nginx.conf ...bak`）。
- 禁止在交接单、SOP、聊天、截图中写明文口令；禁止共用 root 口令。
- 生产口令更换须在维护窗口内、双人复核，避开业务高峰。
- 堡垒机优先：生产操作走堡垒机，个人口令直连生产仅应急。

## 10 执行记录模板

| 执行人 | 时间 | 主机/系统 | 结果 | 异常 | 审批 |
|---|---|---|---|---|---|
| 李四 | 2026-12-30 22:10 | prod-db-01 MySQL 8.0 | root 口令更换并验证通过 | 无 | 王主管 |

## 11 相关 SOP 链接

- OPS-SRV-002 Linux 用户、用户组与权限管理 SOP
- OPS-SRV-008 SSH 密钥登录配置与免密登录 SOP
- OPS-SEC-002 堡垒机使用与权限管理 SOP
- OPS-SEC-003 账号口令管理与定期更换 SOP
- OPS-OPS-002 运维资产台账管理 SOP
- OPS-OPS-004 运维操作记录规范 SOP
