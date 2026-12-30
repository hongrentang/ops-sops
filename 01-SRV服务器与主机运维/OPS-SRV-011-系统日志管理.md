# OPS-SRV-011 系统日志查看、轮转与清理 SOP
## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SRV-011 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每周 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
## 1 目的

规范 Linux 系统日志的查看、检索、轮转与清理流程，确保故障可追溯、磁盘不被日志占满。
保障 journald、MySQL 8.0、Redis 7 与 Docker/Kubernetes 1.29 日志保留周期符合审计要求。
统一 Rocky Linux 9 与 Ubuntu 22.04 的日志基线，降低磁盘满导致服务宕机的风险。
## 2 适用范围

- 适用系统：Rocky Linux 9、Ubuntu 22.04。
- 适用日志：journald、`/var/log` 下的 auth、syslog、messages、应用与容器日志。
- 适用服务：systemd 服务、MySQL 8.0、Redis 7、Docker 与 Kubernetes 1.29 节点。
- 不适用：集中式日志平台（ELK/Loki）内部保留策略与业务审计日志归档。
- 变更范围：日志级别调整、轮转周期修改、过期清理与压缩策略。
## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 每周巡检日志大小、执行轮转与清理、处理磁盘告警 |
| 运维主管 | 审批日志保留周期变更，确认审计要求（不少于 30 天） |
| 应用负责人 | 提供应用日志路径与级别，确认清理不影响排障 |
| 安全工程师 | 复核 auth.log 登录失败记录，排查暴力破解 |
| 值班工程师 | 磁盘使用率超过 80% 时立即清理并升级处理 |
## 4 前置条件

- 已取得 root 或 sudo 权限，确认 `journalctl`、`logrotate` 与 `du` 命令可用。
- 已确认磁盘余量：`df -h /var/log`，使用率应低于 80%，否则先清理。
- 已备份待清理日志：`tar -czf /root/log-backup-YYYYMMDD.tar.gz /var/log/*.log`。
- 已确认业务低峰：清理操作在业务低峰执行，单次清理耗时不超过 15 分钟。
- Prometheus/Grafana 磁盘与日志指标正常，告警阈值为 80%。
## 5 操作步骤
### 5.1 查看磁盘与日志目录占用

- 命令：`df -h` 与 `du -sh /var/log/* | sort -hr | head -20`。
- 预期结果：根分区使用率低于 80%，单个日志文件不超过 2 GB。
### 5.2 查看 journald 最近日志

- 命令：`journalctl --since "1 hour ago" --no-pager | tail -100`。
- 预期结果：输出在 10 秒内完成，可见时间、服务名与优先级字段。
### 5.3 按服务与优先级过滤日志

- 命令：`journalctl -u sshd -p err --since "today" --no-pager`。
- 预期结果：仅显示 sshd 的错误级及以上日志，条数与 Grafana 告警一致。
### 5.4 查看传统日志文件

- 命令：`tail -n 100 /var/log/auth.log` 与 `grep -i "failed password" /var/log/auth.log | wc -l`。
- 预期结果：24 小时内 SSH 失败登录次数不超过 100 次，异常来源 IP 已记录。
### 5.5 检查 logrotate 配置

- 命令：`cat /etc/logrotate.conf` 与 `ls -l /etc/logrotate.d/`。
- 预期结果：`weekly`、`rotate 4`、`compress` 配置存在，应用配置覆盖 MySQL 与 Redis 日志。
### 5.6 手动执行日志轮转

- 命令：`logrotate -f /etc/logrotate.d/syslog` 与 `logrotate -d /etc/logrotate.conf`（调试模式）。
- 预期结果：调试无报错，正式执行后生成 `.1`、`.gz` 文件，当前日志大小重置为 0。
### 5.7 清理过期与超大日志

- 命令：`find /var/log -name "*.log" -type f -size +500M -mtime +30 -print`。
- 预期结果：列出待清理文件清单，经确认后执行 `find ... -delete`，释放空间不少于 1 GB。
- 命令：`journalctl --vacuum-time=30d` 与 `journalctl --vacuum-size=2G`。
- 预期结果：journald 占用控制在 2 GB 以内，保留周期不少于 30 天。
### 5.8 配置 journald 保留上限

- 操作：编辑 `/etc/systemd/journald.conf`，设置 `SystemMaxUse=2G`、`MaxRetentionSec=30day`。
- 预期结果：`systemctl restart systemd-journald` 后 `journalctl --disk-usage` 显示上限生效。
### 5.9 验证清理结果与监控

- 命令：再次执行 `df -h` 与 `du -sh /var/log`，确认使用率下降至少 5 个百分点。
- 检查 Grafana 磁盘面板：`/var/log` 使用率 24 小时内低于 80%，无新增告警。
## 6 验证方法

- 执行 `journalctl --disk-usage`，占用应在 2 GB 以内且保留不少于 30 天。
- 执行 `logrotate -d /etc/logrotate.conf`，调试输出无 `error` 字样。
- 检查 `/var/log` 总大小较清理前减少，根分区使用率低于 80%。
- 抽查 MySQL 错误日志与 Redis 日志：最近 1 小时内无 `ERROR` 级别新增。
- 重启一台测试机后确认 journald 与 logrotate 定时任务自动恢复。
## 7 回滚/恢复方法

- 日志文件回滚：从 `/root/log-backup-YYYYMMDD.tar.gz` 解压恢复，`tar -xzf` 后核对文件大小。
- logrotate 回滚：恢复 `/etc/logrotate.d/` 备份文件，执行 `logrotate -d` 验证。
- journald 回滚：恢复 `journald.conf` 备份，`systemctl restart systemd-journald`。
- 清理误操作：保留最近 30 天日志的备份，误删后从备份或集中日志平台重新拉取。
## 8 异常处理

| 异常现象 | 可能原因 | 处理方法 |
|---|---|---|
| 磁盘使用率超过 90% | 单个日志暴涨或未轮转 | 立即 `find` 清理超 500 MB 且超 30 天的文件 |
| journald 占用超过 5 GB | SystemMaxUse 未设置 | 设置 2G 上限并执行 `--vacuum-size=2G` |
| logrotate 未执行 | cron 或 systemd timer 异常 | `systemctl status logrotate.timer` 并手动 `logrotate -f` |
| 容器日志占满磁盘 | Docker 日志未设上限 | 配置 `max-size=100m`、`max-file=3` 后重启容器 |
| 误删业务日志 | 清理范围过大 | 从备份 tar 包恢复并核对时间戳 |
## 9 注意事项

- 清理前必须备份，生产日志保留不少于 30 天，审计日志不少于 90 天。
- 禁止直接 `rm /var/log/*.log`，应先轮转再清理，避免服务句柄丢失。
- Docker 日志需在 `/etc/docker/daemon.json` 设置 `max-size` 与 `max-file`。
- Kubernetes 1.29 节点需同步清理 `/var/log/pods`，保留周期与节点日志一致。
- 每周巡检时记录日志总量与磁盘使用率，连续 3 周增长超过 20% 需分析根因。
## 10 执行记录模板

| 日期 | 执行人 | 主机/IP | 日志类型 | 清理前大小 | 清理后大小 | 保留天数 | 验证结果 |
|---|---|---|---|---|---|---|---|
| 2026-12-30 | 运维工程师 |  | journald/logrotate |  |  | 30 天 | 通过/不通过 |
## 11 相关 SOP 链接

- [OPS-SRV-009 Linux防火墙firewalld/iptables配置 SOP](OPS-SRV-009-Linux防火墙配置.md)
- [OPS-SRV-010 定时任务crontab/systemd timer管理 SOP](OPS-SRV-010-定时任务管理.md)
- [OPS-SRV-012 Linux系统补丁与软件包升级 SOP](OPS-SRV-012-系统补丁与软件包升级.md)
- [OPS-DB-014 MySQL 8.0 主从复制配置 SOP](../04-DB数据库运维/DB-014-MySQL主从复制配置.md)
