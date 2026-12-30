# OPS-SEC-005 入侵事件处理 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SEC-005 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

规范主机、数据库与容器被入侵后的发现、隔离、清除、恢复与复盘流程，最大限度减少数据与业务损失。
统一证据保全、溯源分析与加固要求，确保 P0 入侵事件在 4 小时内完成初步处置、在 24 小时内恢复业务。
适用于 Rocky Linux 9、Ubuntu 22.04、MySQL 8.0、Redis 7、Docker、Kubernetes 1.29 及 Prometheus/Grafana 环境。

## 2 适用范围

- Rocky Linux 9 与 Ubuntu 22.04 主机：SSH 爆破、Webshell、提权、挖矿木马与异常进程。
- MySQL 8.0 与 Redis 7：异常账号、未授权访问、慢日志异常与数据篡改。
- Docker 与 Kubernetes 1.29：镜像被替换、Pod 非授权运行、ServiceAccount 滥用与 etcd 数据异常。
- Prometheus/Grafana：告警异常、仪表盘篡改与 Token 泄露。
- 适用于疑似入侵、已确认入侵与勒索事件；不含日常漏洞修复，见 OPS-SEC-004。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 现场隔离、日志保全、进程与账号清理、服务恢复 |
| 运维主管 | 定级分级、批准隔离与恢复、对外通报与复盘 |
| 安全工程师 | 溯源分析、IOC 提取、加固建议与取证鉴定 |
| DBA / 平台工程师 | 配合 MySQL、Redis、K8s 数据校验与重建 |

## 4 前置条件

- 已确认告警来源：Prometheus/Grafana 告警、WAF、fail2ban、云厂商安全中心或人工上报。
- 现场已留存原始日志：`journald`、SSH 登录日志、MySQL 慢日志、K8s audit 日志，保留 ≥72 小时。
- 隔离工具就绪：`firewalld`/`ufw`、Docker 与 kubectl 权限、MySQL/Redis 只读账号。
- 备份可用：MySQL 全备、Redis RDB、镜像 tag 与 etcd 快照均在事件前 24 小时内。
- 应急联系人名单已确认，电话与值班群可达。

## 5 操作步骤

**步骤 1：定级与建档。** 按影响定级：核心数据泄露或停机为 P0、单主机异常为 P1，30 分钟内建事件单并通知运维主管。
预期结果：事件编号、定级与负责人明确，初步影响面记录完整。

**步骤 2：保全证据。** 执行 `cp -a /var/log/auth.log /var/log/secure /tmp/evidence/`（Ubuntu 用 auth.log，Rocky 用 secure），并 `tar czf /tmp/evidence.tar.gz /tmp/evidence`。
预期结果：日志、进程快照与连接快照完整，校验和 `sha256sum` 已记录。

**步骤 3：隔离受感染主机。** 执行 `firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=<攻击IP> reject'`，或 `ufw deny from <攻击IP>`，并 `systemctl stop <异常服务>`。
预期结果：攻击 IP 在 5 分钟内被阻断，异常服务停止，业务流量切换至备用节点。

**步骤 4：定位异常进程与账号。** 执行 `ps auxf --sort=-%cpu | head -20`、`ss -tulpn` 与 `last -20`，并核对 `crontab -l` 与 `ls -la /etc/cron*`。
预期结果：异常进程、监听端口与登录账号锁定，疑似后门文件清单 ≥1 项已列出。

**步骤 5：核查 MySQL 与 Redis。** 执行 `mysql -e "SELECT user,host FROM mysql.user;"` 与 `redis-cli --scan --pattern '*' | head -20`，检查异常账号与大 Key。
预期结果：异常账号已禁用或删除，Redis 异常 Key 已备份并清除。

**步骤 6：核查容器与 K8s。** 执行 `docker ps -a`、`kubectl get pods -A` 与 `kubectl get events --sort-by=.lastTimestamp | tail -30`。
预期结果：非授权容器/Pod 已删除，镜像 digest 与基线一致率 100%。

**步骤 7：清除后门与木马。** 执行 `rm -f <后门文件>`、`userdel -r <异常账号>`，并用 ClamAV 执行 `clamscan -r --remove / --infected` 复查。
预期结果：复查病毒/木马为 0，异常进程 CPU 占用恢复至 ≤10%。

**步骤 8：重置口令与密钥。** 强制修改 root、MySQL root、Redis 密码与 SSH 私钥，并 `ssh-keygen -R <主机>` 更新 known_hosts。
预期结果：全部口令长度 ≥12 位，密钥轮换在 30 分钟内完成。

**步骤 9：恢复服务并观察。** 执行 `systemctl start mysqld redis docker kubelet` 与 `kubectl rollout restart deployment/<名称>`，Prometheus 观察 60 分钟。
预期结果：服务 active、Pod Ready 率 100%、告警无新增，业务抽测 ≥5 项通过。

## 6 验证方法

- 证据验证：日志校验和一致，IOC（IP、账号、文件哈希）清单完整。
- 清除验证：`ps auxf`、`ss -tulpn` 无异常项，ClamAV 复查为 0。
- 服务验证：MySQL、Redis、Docker、kubelet 均为 active，数据校验偏差 ≤0.1%。
- 监控验证：Prometheus Target Up 率 100%，Grafana 告警 60 分钟无新增。
- 业务验证：核心流程抽测 ≥5 项通过，数据完整性抽查 ≥100 条记录无篡改。

## 7 回滚/恢复方法

- 主机恢复：从事件前 24 小时内备份重装系统，恢复配置后重新加固再上线。
- 数据恢复：MySQL 用全备 + binlog 恢复至入侵前时间点；Redis 恢复 RDB 并校验 `DBSIZE`。
- 容器恢复：回滚至已知良好镜像 tag，执行 `kubectl rollout undo`，观察 30 分钟。
- 网络恢复：确认攻击 IP 已清除后，再放开 `firewalld`/`ufw` 规则，逐步恢复流量。
- 恢复后 24 小时内复盘，输出 IOC 与加固清单并归档 ≥180 天。

## 8 异常处理

- 攻击源不明：扩大排查至 WAF 与云厂商日志，必要时全网封禁异常 ASN，2 小时内定位。
- 数据已外泄：立即通知业务与法务，评估是否触发通报义务，1 小时内冻结相关账号。
- 勒索加密：立即断电隔离主机，禁止重启，优先恢复备份，禁止支付赎金前与攻击者协商。
- 恢复后再次入侵：保留现场，升级为 P0，重新执行步骤 2–8 并更换全部密钥。

## 9 注意事项

- 处置前必须先保全证据，禁止先重启再取证，否则日志可能丢失。
- 隔离期间保持只读备份，禁止在受感染主机上直接执行 `yum/apt upgrade` 掩盖痕迹。
- 全部口令与密钥必须更换，包括堡垒机、Git 与云厂商 AK/SK。
- 恢复上线后 7 天内每日复查日志，复盘报告须经运维主管签字。

## 10 执行记录模板

| 字段 | 内容 |
|---|---|
| 事件编号 |  |
| 发现时间 |  |
| 定级 |  |
| 受影响资产 |  |
| 攻击 IP / IOC |  |
| 处置人 |  |
| 恢复时间 |  |
| 复盘结论 |  |

## 11 相关 SOP 链接

- [OPS-SEC-004 漏洞扫描与补丁修复](OPS-SEC-004-漏洞扫描与补丁修复.md)
- [OPS-SEC-006 病毒与木马查杀](OPS-SEC-006-病毒与木马查杀.md)
- [DB-014 数据库备份与恢复](../04-DB数据库运维/DB-014-数据库备份与恢复.md)
