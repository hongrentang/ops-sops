# OPS-AUTO-007 自动化任务失败处理 SOP

## 文档信息

| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-AUTO-007 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

本 SOP 规定自动化任务失败后的发现、分级、定位、修复与复盘流程。

适用于 cron、systemd timer、Ansible、CI/CD 与备份脚本等自动化任务。

P0 级失败应在 30 分钟内恢复，P1 级失败应在 2 小时内恢复。

## 2 适用范围

适用于 Rocky Linux 9 与 Ubuntu 22.04 主机上的定时任务与流水线任务。

适用于 MySQL 8.0、Redis 7、Docker 与 Kubernetes 1.29 相关自动化任务。

不适用于计划内停机与人工操作失误，相关流程见变更管理。

## 3 角色与职责

| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 发现告警、定位日志、执行修复与重跑 |
| 运维主管 | 定级 P0/P1、协调资源、审批回滚 |
| DBA | 处理 MySQL 8.0 与 Redis 7 任务失败 |
| 开发工程师 | 修复脚本与流水线代码缺陷 |

## 4 前置条件

1. 已配置 Prometheus 与 Grafana 监控，`node_exporter` 正常运行。
2. 任务日志统一存放于 `/var/log/cron/` 或 `/var/log/ansible/`，保留 30 天。
3. 告警已推送至企业微信或邮件，响应阈值为 15 分钟。
4. 已准备备用 Runner 与备用主机，状态均为 Ready。
5. 已确认任务清单存放于 `/etc/cron.d/` 与 `systemctl list-timers`。
6. 已配置 `journalctl` 日志级别为 info，磁盘剩余空间大于 20 GB。

## 5 操作步骤

### 步骤 1：接收告警并确认任务

- 操作：查看告警内容，执行 `systemctl list-timers --all` 与 `crontab -l` 确认任务名称。
- 预期结果：确认任务 ID 与计划执行时间，告警级别为 P0 或 P1。

### 步骤 2：查看任务日志

- 操作：执行 `journalctl -u <timer> --since "1 hour ago"` 或 `tail -n 200 /var/log/cron/<任务>.log`。
- 预期结果：定位首个 ERROR 行，退出码非 0，耗时不大于 10 分钟。

### 步骤 3：检查主机资源

- 操作：执行 `df -h; free -h; uptime` 查看磁盘、内存与负载。
- 预期结果：磁盘剩余大于 20 GB，内存可用大于 2 GB，负载 1 分钟值不大于 8。

### 步骤 4：检查依赖服务状态

- 操作：执行 `systemctl status mysqld redis docker`，Kubernetes 执行 `kubectl get nodes`。
- 预期结果：服务均为 active，节点均为 Ready，版本分别为 MySQL 8.0、Redis 7、K8s 1.29。

### 步骤 5：手动重跑任务

- 操作：执行 `systemctl start <timer>` 或手动执行脚本 `bash /usr/local/bin/<任务>.sh`。
- 预期结果：任务在 10 分钟内完成，退出码为 0，日志无 ERROR。

### 步骤 6：清理锁与残留进程

- 操作：执行 `ps aux | grep <任务>`，必要时 `pkill -f <任务>`，MySQL 执行 `SHOW PROCESSLIST` 杀锁。
- 预期结果：无残留进程，锁等待时长不大于 5 秒。

### 步骤 7：修复配置或脚本

- 操作：修改脚本或 crontab，执行 `bash -n` 与 `crontab -T` 校验。
- 预期结果：校验退出码为 0，修改记录已提交至 Git。

### 步骤 8：验证业务恢复

- 操作：执行 `curl -f http://app.example.com/health`，MySQL 执行 `SELECT 1`。
- 预期结果：HTTP 200，MySQL 查询耗时不大于 1 秒。

### 步骤 9：配置重试与告警升级

- 操作：在脚本中设置重试 3 次、间隔 60 秒，告警升级至运维主管。
- 预期结果：重试逻辑生效，第二次告警在 15 分钟内升级。

### 步骤 10：复盘并更新文档

- 操作：填写执行记录，更新 OPS-AUTO-005 或 OPS-AUTO-006 相关步骤。
- 预期结果：复盘在 24 小时内完成，根因分类明确。

## 6 验证方法

1. 执行 `systemctl list-timers`，确认任务下次执行时间正确。
2. 查看 Grafana 面板，确认任务成功率最近 24 小时不低于 95%。
3. 执行 `grep -c ERROR /var/log/cron/<任务>.log`，最近 1 小时计数为 0。
4. 执行 `promtool query instant 'cron_job_success'`，结果为 1。
5. 抽查同类任务 3 个，确认无同类失败。

## 7 回滚/恢复方法

1. 停止失败任务：`systemctl stop <timer>`，`crontab -r` 前先备份原配置。
2. 回滚脚本：`cp /usr/local/bin/<任务>.sh.bak /usr/local/bin/<任务>.sh`。
3. 回滚配置：`git checkout HEAD~1 -- /etc/cron.d/<任务>` 后重载。
4. 恢复服务：`systemctl restart mysqld redis docker`，等待 3 分钟。
5. 恢复 Kubernetes：`kubectl rollout undo deployment/app -n prod`，等待 Pod Ready。

## 8 异常处理

| 异常现象 | 处理方法 |
| --- | --- |
| 磁盘满导致失败 | 清理大于 30 天日志，扩容不小于 50 GB |
| MySQL 连接超时 | 检查 `systemctl status mysqld`，重启后重试 |
| Redis 内存不足 | 执行 `INFO memory`，清理过期 Key 后重跑 |
| Docker 容器退出 | 执行 `docker logs <容器>`，修复镜像后重启 |
| 任务重复执行 | 检查 crontab 与 timer 冲突，保留一种调度方式 |

## 9 注意事项

1. P0 失败必须在 30 分钟内电话通知运维主管，禁止仅发邮件。
2. 重跑前必须确认无锁与残留进程，避免重复执行导致数据重复。
3. 修复后必须观察 24 小时无复发才可关闭工单。
4. 脚本修改必须提交 Git 并经审核，禁止直接改生产文件。
5. 每次失败必须记录根因，相同根因出现 3 次需升级为专项治理。

## 10 执行记录模板

| 日期 | 任务名称 | 级别 | 发现时间 | 恢复时间 | 根因 | 处理人 | 结果 | 备注 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 | backup.sh | P0 | 02:05 | 02:35 | 磁盘满 | 王五 | 已恢复 | 已清理日志 |
|  |  |  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- [OPS-AUTO-005 自动化备份脚本 SOP](OPS-AUTO-005-自动化备份脚本.md)
- [OPS-AUTO-006 CI/CD流水线运维 SOP](OPS-AUTO-006-CICD流水线运维.md)
- [DB-014 MySQL 数据库运维 SOP](../04-DB数据库运维/DB-014-MySQL数据库运维.md)
- [BKP-005 备份与灾备 SOP](../08-BKP备份与灾备/BKP-005-备份与灾备.md)
