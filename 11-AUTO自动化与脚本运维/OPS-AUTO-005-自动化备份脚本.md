# OPS-AUTO-005 自动化备份脚本 SOP

## 文档信息

| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-AUTO-005 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每日 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

本 SOP 规定自动化备份脚本的编写、部署、执行与校验流程，保障生产数据可恢复性。

适用于 MySQL 8.0、Redis 7、Docker 数据卷及 Kubernetes 1.29 卷数据的备份任务。

备份成功率目标不低于 99%，恢复点目标（RPO）不大于 24 小时。

## 2 适用范围

适用于 Rocky Linux 9 与 Ubuntu 22.04 主机上的全量备份与增量备份。

适用于生产与预生产环境；测试环境可按需启用。

不适用于异地容灾切换，相关流程见 BKP-005。

## 3 角色与职责

| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 编写脚本、部署任务、执行备份与校验 |
| 运维主管 | 审核脚本变更、审批保留策略调整 |
| DBA | 确认 MySQL 8.0 与 Redis 7 备份窗口与一致性 |
| 测试工程师 | 按计划执行恢复验证并记录结果 |

## 4 前置条件

1. 主机已安装 Bash 5.x、gzip、tar、sha256sum、rsync，执行 `bash --version` 核实。
2. MySQL 8.0 已配置 `mysqldump` 客户端，账号具备 SELECT、LOCK TABLES 权限。
3. Redis 7 已开启持久化，`save 900 1` 与 `save 300 100` 配置生效。
4. 备份目标目录 `/backup` 容量不低于数据量 2 倍，且剩余空间大于 50 GB。
5. 异地存储凭证存放于 `/etc/backup/backup.env`，文件权限为 600。
6. 已确认执行窗口为每日 02:00–04:00，业务低峰时段。

## 5 操作步骤

### 步骤 1：确认备份类型与目标

- 操作：执行 `date; df -h /backup; free -h` 查看时间、磁盘与内存。
- 预期结果：剩余空间大于 50 GB，内存可用大于 2 GB，退出码为 0。

### 步骤 2：编写或更新备份脚本

- 操作：将脚本存放于 `/usr/local/bin/backup.sh`，首行设置 `set -euo pipefail`。
- 预期结果：执行 `bash -n /usr/local/bin/backup.sh` 校验通过，无语法错误。

### 步骤 3：配置 MySQL 8.0 全量备份

- 操作：执行 `mysqldump --single-transaction --routines --events --all-databases | gzip > /backup/mysql/$(date +%F).sql.gz`。
- 预期结果：文件大小大于 10 MB，执行 `gzip -t` 校验退出码为 0。

### 步骤 4：配置 Redis 7 快照备份

- 操作：执行 `redis-cli -a "$REDIS_PASS" BGSAVE`，等待 `INFO persistence` 中 `rdb_last_bgsave_status:ok`。
- 预期结果：`dump.rdb` 文件更新时间在 5 分钟内，大小大于 1 MB。

### 步骤 5：备份 Docker 数据卷

- 操作：执行 `docker run --rm -v volume_name:/data -v /backup/docker:/backup alpine tar czf /backup/docker/volume-$(date +%F).tar.gz -C /data .`。
- 预期结果：tar 包大小大于 1 MB，执行 `tar tzf` 列出文件无报错。

### 步骤 6：备份 Kubernetes 1.29 卷数据

- 操作：使用 `kubectl -n default get pvc` 确认卷状态为 Bound，再执行 `velero backup create daily-$(date +%F) --include-namespaces prod`。
- 预期结果：Velero 备份状态为 Completed，耗时不大于 30 分钟。

### 步骤 7：生成校验和并异地上传

- 操作：执行 `sha256sum /backup/mysql/*.sql.gz > /backup/SHA256SUMS`，再用 `rsync -avz --progress /backup/ user@remote:/backup/` 上传。
- 预期结果：校验和文件生成成功，rsync 退出码为 0，传输速率记录在日志中。

### 步骤 8：清理过期备份

- 操作：执行 `find /backup -type f -mtime +30 -delete`，保留周期为 30 天。
- 预期结果：30 天前文件已删除，剩余文件数量与保留策略一致。

### 步骤 9：配置定时任务

- 操作：Rocky 9 执行 `systemctl enable --now backup.timer`；Ubuntu 22.04 使用 `crontab -e` 添加 `0 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1`。
- 预期结果：`systemctl list-timers` 或 `crontab -l` 可见任务，下次执行时间为次日 02:00。

### 步骤 10：配置失败告警

- 操作：在脚本末尾添加 `mail -s "备份失败 $(date +%F)" ops@example.com < /var/log/backup.log`，或推送至 Prometheus Alertmanager。
- 预期结果：人为制造失败后 5 分钟内收到告警，Grafana 面板 `backup_success` 指标更新。

## 6 验证方法

1. 执行 `ls -lh /backup/mysql/`，确认当日文件存在且大小大于 10 MB。
2. 执行 `sha256sum -c /backup/SHA256SUMS`，全部显示 OK。
3. 抽取最近一次 MySQL 备份，在隔离库执行 `zcat /backup/mysql/*.sql.gz | mysql -uroot`，耗时不大于 20 分钟。
4. 查看 Prometheus 指标 `node_backup_last_success_timestamp_seconds`，距今不大于 24 小时。
5. 在 Grafana 备份面板确认最近 7 天成功率不低于 99%。

## 7 回滚/恢复方法

1. 停止定时任务：`systemctl stop backup.timer` 或 `crontab -r`，保留原 crontab 备份。
2. 恢复 MySQL：`zcat /backup/mysql/YYYY-MM-DD.sql.gz | mysql -uroot -p`，预计耗时不大于 30 分钟。
3. 恢复 Redis：将 `dump.rdb` 复制至 `/var/lib/redis/` 后重启 `systemctl restart redis`。
4. 恢复 Docker 卷：`docker run --rm -v volume_name:/data -v /backup/docker:/backup alpine tar xzf /backup/docker/volume-*.tar.gz -C /data`。
5. 回滚脚本版本：`cp /usr/local/bin/backup.sh.bak /usr/local/bin/backup.sh`，重新执行 `bash -n` 校验。

## 8 异常处理

| 异常现象 | 处理方法 |
| --- | --- |
| 磁盘空间不足（小于 10 GB） | 立即清理 30 天前文件，扩容不小于 100 GB |
| mysqldump 退出码非 0 | 检查 MySQL 服务 `systemctl status mysqld`，重跑步骤 3 |
| Redis BGSAVE 失败 | 检查 `INFO persistence` 错误日志，重启 Redis 后重试 |
| rsync 传输中断 | 重新执行 rsync，利用断点续传，确认退出码为 0 |
| Velero 备份超时（大于 30 分钟） | 检查集群节点 `kubectl get nodes`，分批备份命名空间 |

## 9 注意事项

1. 备份窗口内禁止执行大批量写操作，避免 MySQL 一致性快照失效。
2. 密码与密钥不得硬编码在脚本中，必须存放于权限 600 的配置文件。
3. 脚本变更后必须先在预生产环境试运行 3 天再上生产。
4. 每周至少抽查一次备份文件可读性，每月至少做一次完整恢复演练。
5. 备份日志保留 90 天，存放于 `/var/log/backup.log` 并定期归档。

## 10 执行记录模板

| 日期 | 执行人 | 备份类型 | MySQL 大小 | Redis 大小 | Docker/K8s | 校验和 | 异地上传 | 结果 | 备注 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 | 张三 | 全量 | 128 MB | 45 MB | 成功 | OK | 成功 | 成功 | 每日例行 |
|  |  |  |  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- [OPS-AUTO-006 CI/CD流水线运维 SOP](OPS-AUTO-006-CICD流水线运维.md)
- [OPS-AUTO-007 自动化任务失败处理 SOP](OPS-AUTO-007-自动化任务失败处理.md)
- [BKP-005 备份与灾备 SOP](../08-BKP备份与灾备/BKP-005-备份与灾备.md)
- [DB-014 MySQL 数据库运维 SOP](../04-DB数据库运维/DB-014-MySQL数据库运维.md)
