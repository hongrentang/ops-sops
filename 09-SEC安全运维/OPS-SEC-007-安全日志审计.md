# OPS-SEC-007 安全日志审计 SOP
## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SEC-007 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 每周 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

本规程规范服务器与中间件安全日志的日常收集、审计与异常处置流程，确保登录、权限、数据库与容器操作可追溯、可量化、可复核。审计结果用于发现暴力破解、越权访问、异常提权与数据篡改等安全事件，并为等保检查与事故追责提供证据链。执行后日志完整率应达到 99% 以上，P1 级异常在 4 小时内闭环。
## 2 适用范围

- Rocky Linux 9 与 Ubuntu 22.04 服务器（物理机与虚拟机）。
- MySQL 8.0、Redis 7 的登录、慢查询与写操作日志。
- Docker 与 Kubernetes 1.29 的容器与 Pod 运行日志。
- Prometheus、Grafana 的告警与审计访问日志。
- 不适用于应用业务日志的开发调试，业务日志按应用专项 SOP 执行。
## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行日志收集、审计与异常初判，填写执行记录。 |
| 安全运维工程师 | 复核高危异常，确认是否为入侵并升级处置。 |
| 运维主管 | 审核审计报告，批准风险接受与加固措施。 |
| 系统管理员 | 提供账号清单、sudo 授权与基线配置说明。 |
## 4 前置条件

- 已安装 auditd、rsyslog、logrotate，时区统一为 Asia/Shanghai，NTP 偏差 ≤1 秒。
- 日志集中存储路径 `/var/log/audit`、`/var/log/secure`（Rocky 9）或 `/var/log/auth.log`（Ubuntu 22.04）可读。
- 已确认 MySQL 8.0、Redis 7、Docker、Kubernetes 日志开启且保留 ≥30 天。
- 已准备审计账号清单、IP 白名单与上周审计报告。
- Grafana 审计看板与 Prometheus 告警规则可用，磁盘剩余空间 ≥20%。

## 5 操作步骤

### 5.1 检查日志服务状态

- 操作：执行 `systemctl status auditd rsyslog` 与 `journalctl --disk-usage`，确认服务均为 active（running）。
- 预期结果：两服务状态为 active，journal 占用 ≤20 GB；若服务异常，记录并先修复再继续审计。

### 5.2 统计登录日志完整性

- 操作：执行 `grep -c "Accepted" /var/log/secure`（Ubuntu 用 `/var/log/auth.log`），并核对 `ausearch -i -m LOGIN` 计数。
- 预期结果：本周期登录记录完整率 ≥99%，缺失主机数 = 0；缺失时按第 8 节处理。

### 5.3 审计 SSH 登录与失败次数

- 操作：执行 `grep "Failed password" /var/log/secure | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr | head -20`。
- 预期结果：单个 IP 失败次数 ≤50 次/小时；超过 100 次/小时判定为暴力破解，立即封禁并记录。

### 5.4 审计 sudo 与提权操作

- 操作：执行 `grep "sudo:" /var/log/secure | grep -E "COMMAND|session opened"` 并导出为 `sudo-audit-$(date +%F).log`。
- 预期结果：sudo 操作均对应授权账号，异常提权 = 0 次；发现非授权账号 sudo 立即冻结账号。

### 5.5 审计 MySQL 8.0 日志

- 操作：登录 MySQL 8.0 执行 `SHOW VARIABLES LIKE 'general_log%';` 与 `SHOW VARIABLES LIKE 'log_error';`，并查看 `error.log` 近 7 天 ERROR/WARNING。
- 预期结果：ERROR 数 ≤5 条/周且已解释；`general_log` 按需开启，开启后保留 ≤7 天以防性能下降。

### 5.6 审计 Redis 7 日志

- 操作：执行 `redis-cli -a "$REDIS_PASS" INFO persistence` 与 `tail -n 200 /var/log/redis/redis-server.log`，检查 `*-server *:6379`。
- 预期结果：无异常 `MISCONF`、大 key 写入与未授权 `FLUSHALL`；`FLUSHALL` 出现次数 = 0 次。

### 5.7 审计 Docker 与 Kubernetes 日志

- 操作：执行 `docker ps --format '{{.Names}} {{.Status}}'` 与 `kubectl -n default get pods --field-selector=status.phase!=Running`，并查 `journalctl -u docker -n 200`。
- 预期结果：异常退出容器 ≤2 个/周，CrashLoopBackOff Pod = 0 个；异常容器需附退出码。

### 5.8 审计 Prometheus 与 Grafana 访问

- 操作：执行 `curl -s http://localhost:9090/-/healthy` 与 `grep "Login attempt" /var/log/grafana/grafana.log | tail -20`。
- 预期结果：Prometheus 返回 `Prometheus is Healthy.`；Grafana 失败登录 ≤3 次/天，Admin 登录均来自白名单 IP。

### 5.9 归档与出报告

- 操作：将审计结果打包为 `security-audit-$(date +%Y%m%d).tar.gz`，上传至 `/data/audit/` 并在 Grafana 标注审计完成。
- 预期结果：归档文件大小 >0 且校验 `sha256sum` 匹配，报告包含异常数、处置数与遗留风险 3 项。

## 6 验证方法

- 随机抽查 5 条登录记录，与 `last -n 5` 及 `ausearch` 结果一致，偏差 = 0。
- 用 `find /data/audit -name 'security-audit-*.tar.gz' -mtime -7` 确认本周归档存在。
- 在 Grafana 查看 `node_filesystem_avail_bytes`，确认日志分区使用率 ≤80%。
- 复核高危异常（暴力破解、提权、FLUSHALL）均有处置单号，闭环率 = 100%。

## 7 回滚/恢复方法

- 误封 IP 时执行 `iptables -D INPUT -s <IP> -j DROP` 或 `fail2ban-client unban <IP>`，5 分钟内恢复连通。
- 误改 audit 规则时执行 `auditctl -R /etc/audit/rules.d/audit.rules` 重载，`auditctl -l` 确认规则数与基线一致（偏差 ≤1 条）。
- 日志误删时从集中备份或上周归档恢复，恢复后重算完整率 ≥99%。

## 8 异常处理

| 异常现象 | 处理方法 |
|---|---|
| auditd 服务停止 | `systemctl restart auditd`，检查 `/var/log/audit` 剩余空间 ≥10 GB。 |
| 单 IP 失败登录 >100 次/小时 | `fail2ban-client set sshd banip <IP>`，同步防火墙并通知安全运维。 |
| 发现非授权 sudo | 冻结账号 `usermod -L <user>`，导出该账号 24 小时全部操作。 |
| 日志缺失 >1 天 | 检查 rsyslog 与磁盘，补采后标注缺失区间，不得以 0 异常上报。 |
| MySQL ERROR 突增 >10 条/周 | 导出 error.log，定位后按 DB-014 流程处理。 |

## 9 注意事项

- 审计期间禁止修改日志文件时间戳，确需修改须双人签字。
- 密码类日志（如 Redis `-a`）执行后立即清屏，不得截图外发。
- 审计结果仅保留在授权目录，访问权限设为 640，属组为 ops。
- 连续 2 周异常未闭环的，按 P0 升级并通报运维主管。
- 审计不得在业务高峰（工作日 09:00–11:00）执行大文件扫描。

## 10 执行记录模板

| 日期 | 执行人 | 审计主机数 | 登录完整率 | 高危异常数 | 已闭环数 | 报告归档路径 | 审核人 |
|---|---|---|---|---|---|---|---|
| 2026-12-30 | 运维工程师 |  |  |  |  |  | 运维主管 |

## 11 相关 SOP 链接

- [OPS-SEC-008 勒索病毒应急](./OPS-SEC-008-勒索病毒应急.md)
- [OPS-SEC-009 等保/合规检查](./OPS-SEC-009-等保合规检查.md)
- [DB-014 数据库备份与恢复](../04-DB数据库运维/DB-014-数据库备份与恢复.md)
- [BKP-005 备份策略与验证](../08-BKP备份与灾备/BKP-005-备份策略与验证.md)
