# OPS-SEC-006 病毒与木马查杀 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SEC-006 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

规范服务器病毒、木马与挖矿程序的查杀、清除与加固流程，保障主机与业务数据安全。
统一病毒库更新、全盘扫描与复查标准，确保查杀后病毒为 0 且服务正常运行。
适用于 Rocky Linux 9、Ubuntu 22.04、MySQL 8.0、Redis 7、Docker、Kubernetes 1.29 及 Prometheus/Grafana 环境。

## 2 适用范围

- Rocky Linux 9 与 Ubuntu 22.04 主机：病毒文件、Webshell、后门账号与挖矿进程。
- MySQL 8.0 与 Redis 7：数据目录、备份文件与异常 Key 内的病毒文件。
- Docker 与 Kubernetes 1.29：镜像层、容器内文件与 Pod 内异常进程。
- Prometheus/Grafana：Agent 二进制、插件与上传文件目录。
- 适用于告警触发、CPU/网络异常与人工上报；日常预防性扫描建议每月一次。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 更新病毒库、全盘查杀、清除病毒文件与验证服务 |
| 运维主管 | 定级确认、批准停机查杀与复盘签字 |
| 安全工程师 | 判定病毒类型、提取 IOC 与加固建议 |
| DBA / 平台工程师 | 配合 MySQL、Redis、K8s 数据与容器恢复 |

## 4 前置条件

- 已确认疑似来源：CPU 占用 >80% 持续 10 分钟、异常外连、ClamAV 告警或人工上报。
- ClamAV 不低于 1.3 版，病毒库更新在 24 小时内，`freshclam` 可正常执行。
- 已备份 MySQL 全备、Redis RDB 与关键业务文件，备份校验通过。
- 查杀账号具备 sudo 权限，`rkhunter`、`chkrootkit`、`maldet` 至少安装其一。
- Prometheus/Grafana 告警通道可达，业务停机窗口已确认。

## 5 操作步骤

**步骤 1：隔离与留证。** 执行 `firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=<可疑IP> reject'`（Ubuntu 用 `ufw deny`），并 `ps auxf --sort=-%cpu | head -20` 留证。
预期结果：可疑 IP 在 5 分钟内阻断，异常进程与外连记录已留存。

**步骤 2：更新病毒库。** 执行 `freshclam`，确认 `clamscan --version` 与病毒库日期为当日。
预期结果：病毒库更新成功，库文件数量 ≥3 个，更新耗时 ≤10 分钟。

**步骤 3：全盘扫描。** 执行 `clamscan -r --infected --log=/var/log/clamav/fullscan.log /`，扫描范围含 `/`、`/var/lib/mysql`、`/var/lib/redis`。
预期结果：扫描完成，感染文件清单生成，耗时不超过 60 分钟。

**步骤 4：查杀并移除病毒。** 执行 `clamscan -r --remove --infected /`，对 Webshell 执行 `find /var/www -name "*.php" -mtime -7 -exec ls -l {} \;` 核查。
预期结果：病毒文件已移入隔离区或删除，复扫感染数为 0。

**步骤 5：查杀挖矿与后门。** 执行 `rkhunter --update && rkhunter --check --skip-confirmation` 与 `chkrootkit`，并核对 `crontab -l` 与 `/etc/cron*`。
预期结果：Rootkit 异常项 ≤2 项且已确认误报，挖矿进程 CPU 占用恢复 ≤10%。

**步骤 6：查杀容器与镜像。** 执行 `docker ps -a` 与 `trivy image --severity HIGH,CRITICAL <镜像:tag>`，容器内执行 `clamscan -r --infected /`。
预期结果：非授权容器已删除，镜像 Critical 为 0，Pod 内无异常进程。

**步骤 7：核查 MySQL 与 Redis。** 执行 `mysql -e "SHOW GLOBAL STATUS LIKE 'Threads_connected';"` 与 `redis-cli INFO clients`，并检查数据目录病毒文件。
预期结果：连接数与客户端数恢复基线，数据目录病毒为 0。

**步骤 8：重置口令与密钥。** 强制修改 root、MySQL root、Redis 密码与 SSH 密钥，长度 ≥12 位，轮换在 30 分钟内完成。
预期结果：全部口令与密钥已更换，异常账号已删除。

**步骤 9：复查与恢复服务。** 执行 `clamscan -r --infected /` 复查，并 `systemctl start mysqld redis docker kubelet`。
预期结果：复查病毒为 0，服务均为 active，业务抽测 ≥5 项通过。

## 6 验证方法

- 复查验证：全盘 `clamscan -r --infected /` 感染数为 0，`rkhunter --check` 无未确认异常。
- 性能验证：异常主机 CPU 占用 ≤20%、网络外连恢复基线，持续观察 60 分钟。
- 服务验证：MySQL、Redis、Docker、kubelet 均为 active，Pod Ready 率 100%。
- 监控验证：Prometheus Target Up 率 100%，Grafana 告警 60 分钟无新增。
- 数据验证：MySQL 行数与 Redis `DBSIZE` 与备份前偏差 ≤0.1%。

## 7 回滚/恢复方法

- 文件恢复：从事件前 24 小时内备份恢复被误删的业务文件，恢复后重新扫描病毒为 0。
- 系统恢复：病毒无法清除时重装 Rocky 9 / Ubuntu 22.04，恢复配置并加固后上线。
- 容器恢复：回滚至已知良好镜像 tag，执行 `kubectl rollout undo`，观察 30 分钟。
- 数据恢复：MySQL 用全备 + binlog 恢复；Redis 恢复 RDB 并校验 `DBSIZE`。
- 恢复后 24 小时内复盘，输出 IOC 与加固清单并归档 ≥180 天。

## 8 异常处理

- 病毒库更新失败：切换备用源重试 2 次，仍失败则升级 P1 并通知安全工程师。
- 扫描超时（>60 分钟）：分目录扫描，单目录不超过 30 分钟，失败目录单独重试。
- 查杀后服务异常：查看 `journalctl -u <服务> --since "10 min ago"` 定位缺失文件并恢复。
- 反复感染：保留现场，升级为 P0 并启动 OPS-SEC-005，排查入侵源头。

## 9 注意事项

- 查杀前必须备份，禁止在业务高峰直接全盘查杀核心主机。
- 病毒文件先隔离后删除，保留样本与哈希值 ≥30 天以便溯源。
- 查杀后必须更换全部口令与密钥，仅删病毒文件不足以防再次入侵。
- 恢复上线后 7 天内每日复查，复盘报告须经运维主管签字。

## 10 执行记录模板

| 字段 | 内容 |
|---|---|
| 执行日期 |  |
| 执行人 |  |
| 查杀主机 |  |
| 病毒类型 / 数量 |  |
| 查杀工具与病毒库版本 |  |
| 复查结果 |  |
| 回滚验证 |  |

## 11 相关 SOP 链接

- [OPS-SEC-004 漏洞扫描与补丁修复](OPS-SEC-004-漏洞扫描与补丁修复.md)
- [OPS-SEC-005 入侵事件处理](OPS-SEC-005-入侵事件处理.md)
- [DB-014 数据库备份与恢复](../04-DB数据库运维/DB-014-数据库备份与恢复.md)
