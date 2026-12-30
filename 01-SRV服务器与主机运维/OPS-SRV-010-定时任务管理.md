# OPS-SRV-010 定时任务crontab/systemd timer管理 SOP
## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SRV-010 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
## 1 目的

规范 Linux 定时任务（crontab 与 systemd timer）的创建、修改、启停与审计流程。
确保备份、日志清理、MySQL 8.0 与 Redis 7 巡检等任务按时、可靠执行。
统一 Rocky Linux 9 与 Ubuntu 22.04 的定时任务基线，降低任务遗漏与重复执行风险。
## 2 适用范围

- 适用系统：Rocky Linux 9、Ubuntu 22.04。
- 适用工具：用户级与系统级 crontab、systemd timer 与 service 单元。
- 适用任务：数据备份、日志轮转、证书续期、指标采集与临时脚本执行。
- 不适用：Kubernetes CronJob、云厂商定时触发器与应用内调度框架。
- 变更范围：新增、删除、暂停、调整执行时间与环境变量。
## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 编写任务脚本、配置 crontab/timer、验证执行日志 |
| 运维主管 | 审批 P1 变更，确认执行时间不与备份窗口冲突 |
| 应用负责人 | 提供业务任务需求，确认脚本幂等性与耗时 |
| 值班工程师 | 监控任务失败告警，30 分钟内处理失败任务 |
| 安全工程师 | 审计 root crontab 与可写脚本的权限（600/750） |
## 4 前置条件

- 已取得 root 或目标用户权限，确认 `crontab -l` 与 `systemctl list-timers` 可用。
- 已备份现有任务：`crontab -l > /root/crontab.bak` 与 `systemctl list-timers --all > /root/timers.bak`。
- 脚本已在测试机验证：执行一次耗时不超过 10 分钟且退出码为 0。
- 脚本使用绝对路径，环境变量（PATH、HOME）已显式定义。
- 已确认任务不与 MySQL 全量备份、Redis BGSAVE、Docker 清理窗口重叠。
## 5 操作步骤
### 5.1 查看现有 crontab 与 systemd timer

- 命令：`crontab -l`、`sudo crontab -l` 与 `systemctl list-timers --all`。
- 预期结果：任务总数与基线一致，Next Elapse 时间均在未来 24 小时内。
### 5.2 编写并测试任务脚本

- 操作：创建 `/usr/local/bin/backup_mysql.sh`，首行 `#!/bin/bash`，设置 `set -euo pipefail`。
- 预期结果：`bash -n` 语法检查通过，手动执行退出码为 0，耗时不超过 10 分钟。
### 5.3 配置用户级 crontab

- 命令：`crontab -e`，新增 `30 2 * * * /usr/local/bin/backup_mysql.sh >> /var/log/backup.log 2>&1`。
- 预期结果：`crontab -l` 可见该行，字段共 6 列（5 个时间字段 + 命令）。
### 5.4 配置系统级 crontab

- 操作：编辑 `/etc/crontab`，新增 `0 3 * * 0 root /usr/local/bin/clean_logs.sh`。
- 预期结果：文件权限为 600，`systemctl status cron` 或 `cron.service` 为 active。
### 5.5 创建 systemd timer 与 service 单元

- 操作：创建 `/etc/systemd/system/clean-redis.service`，`ExecStart=/usr/local/bin/clean_redis.sh`。
- 操作：创建 `/etc/systemd/system/clean-redis.timer`，`OnCalendar=*-*-* 04:00:00`，`Persistent=true`。
- 预期结果：两个单元文件均存在，`systemd-analyze verify` 无报错。
### 5.6 启用并启动 timer

- 命令：`systemctl daemon-reload`、`systemctl enable --now clean-redis.timer`。
- 预期结果：`systemctl list-timers` 显示该 timer，下一次触发时间正确。
### 5.7 设置随机延迟避免任务扎堆

- 命令：在 timer 中设置 `RandomizedDelaySec=10min`，或在 crontab 中错开分钟字段。
- 预期结果：同机任务启动间隔不少于 5 分钟，CPU 峰值不超过 80%。
### 5.8 验证任务执行与日志

- 命令：`journalctl -u clean-redis.service --since "today"` 与 `tail -n 50 /var/log/backup.log`。
- 预期结果：服务状态为 `active (exited)`，日志包含开始与结束时间，退出码为 0。
### 5.9 暂停或删除任务

- 命令：`systemctl disable --now clean-redis.timer` 或 `crontab -e` 删除对应行。
- 预期结果：`list-timers` 不再显示该 timer，`crontab -l` 不再包含该行。
## 6 验证方法

- 执行 `crontab -l` 与 `systemctl list-timers --all`，逐项核对时间与命令。
- 手动触发：`systemctl start clean-redis.service`，5 分钟内日志出现执行记录。
- 检查脚本权限：`ls -l` 应为 `-rwxr-x---`（750）或更严格。
- 检查失败告警：Grafana 面板中任务失败数 24 小时内为 0，Prometheus 指标 `node_timex` 正常。
- 重启主机后确认 timer 自动恢复，crontab 任务仍存在。
## 7 回滚/恢复方法

- crontab 回滚：`crontab /root/crontab.bak` 恢复备份，`crontab -l` 核对。
- timer 回滚：`systemctl disable --now <timer>` 后删除或恢复 `/etc/systemd/system/*.timer`，执行 `systemctl daemon-reload`。
- 脚本回滚：将脚本恢复为上一版本，执行 `bash -n` 检查后手动运行一次验证。
- 回滚后等待一个执行周期（最长 24 小时）或手动触发，确认日志正常。
## 8 异常处理

| 异常现象 | 可能原因 | 处理方法 |
|---|---|---|
| 任务未执行 | cron 服务停止或 timer 未 enable | `systemctl enable --now cron` / `systemctl enable --now <timer>` |
| 任务执行报错 | 相对路径、环境变量缺失 | 改用绝对路径并显式设置 PATH 与 HOME |
| 任务重复执行 | crontab 与 timer 同时配置 | 保留一种方式，删除另一种配置 |
| 日志无输出 | 未重定向 stdout/stderr | 命令后追加 `>> /var/log/xxx.log 2>&1` |
| 任务耗时过长 | 脚本阻塞或锁等待 | 检查 MySQL/Redis 锁，拆分任务并错峰执行 |
## 9 注意事项

- crontab 与 systemd timer 不得重复配置同一任务，避免双倍备份与清理。
- root 任务脚本禁止放在用户可写目录，脚本权限建议 750、属主 root。
- 备份类任务建议使用 systemd timer 的 `Persistent=true`，关机后补执行。
- 任务输出必须重定向日志，日志文件大小控制在 100 MB 以内并纳入轮转。
- 新增任务前先评估耗时：单次任务建议不超过 30 分钟，超过需拆分。
## 10 执行记录模板

| 日期 | 执行人 | 主机/IP | 任务类型 | 任务名称 | 执行时间 | 验证结果 | 备注 |
|---|---|---|---|---|---|---|---|
| 2026-12-30 | 运维工程师 |  | crontab/timer |  |  | 通过/不通过 |  |
## 11 相关 SOP 链接

- [OPS-SRV-009 Linux防火墙firewalld/iptables配置 SOP](OPS-SRV-009-Linux防火墙配置.md)
- [OPS-SRV-011 系统日志查看、轮转与清理 SOP](OPS-SRV-011-系统日志管理.md)
- [OPS-SRV-012 Linux系统补丁与软件包升级 SOP](OPS-SRV-012-系统补丁与软件包升级.md)
- [OPS-BKP-005 备份策略与恢复演练 SOP](../08-BKP备份与灾备/BKP-005-备份策略与恢复演练.md)
