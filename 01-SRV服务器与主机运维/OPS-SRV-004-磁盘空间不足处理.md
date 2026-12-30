# OPS-SRV-004 磁盘空间不足处理 SOP

| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-SRV-004 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用环境 | Rocky Linux 9 / Ubuntu 22.04，MySQL 8.0、Redis 7、Docker、Kubernetes 1.29、Prometheus/Grafana |

## 1 目的

本 SOP 规定磁盘使用率达到预警或告警阈值时的定位、清理与扩容流程，防止服务写满磁盘而崩溃。
通过分级阈值与定位方法快速找出占用空间的大文件、大目录与日志，避免误删业务数据。
处理后磁盘使用率应降至 80% 以下，关键服务应恢复正常写入。

## 2 适用范围

- 适用 Rocky Linux 9 与 Ubuntu 22.04 的物理机、云主机与虚拟机。
- 适用系统盘、数据盘与日志盘的空间不足处理。
- 适用承载 MySQL 8.0、Redis 7、Docker、Kubernetes 1.29 的主机。
- 适用 `/var/log`、`/var/lib/docker`、`/var/lib/mysql`、`/data` 等常见占用目录。
- 本 SOP 不包含文件系统损坏修复与 RAID 故障处理，相关事项见第 11 节。

## 3 角色与职责

| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 执行定位与清理，记录释放空间并填写执行记录。 |
| 运维主管 | 审批删除与扩容操作，审核处理结果。 |
| 系统管理员 | 维护日志轮转、包缓存与 Docker 清理策略。 |
| DBA | 确认 MySQL binlog、慢日志与数据文件清理。 |
| 应用负责人 | 确认应用日志与上传文件清理范围。 |

## 4 前置条件

- 已获得磁盘告警信息，包含主机名、挂载点与使用率。
- 已确认告警阈值：80% 预警、90% 告警、95% 紧急。
- 已备份待删除文件清单，删除前须经运维主管审批。
- 已知关键服务状态，清理时避免删除正在写入的文件。
- 已准备扩容方案，清理后若仍大于 85% 应执行 OPS-SRV-003。

## 5 操作步骤

**步骤 1：确认告警挂载点与使用率。**

- 操作：`df -h`，`df -i`。
- 预期结果：定位使用率大于等于 90% 的挂载点；inode 使用率应小于 90%，否则按 inode 满处理。

**步骤 2：定位占用最大的目录。**

- 操作：`du -h --max-depth=1 / | sort -hr | head -20`，再对目标目录递归执行 `du -h --max-depth=2 /var | sort -hr`。
- 预期结果：Top 5 目录占用之和应占挂载点总占用 60% 以上，明确主要占用来源。

**步骤 3：查找大于 1 GB 的大文件。**

- 操作：`find / -type f -size +1G -exec ls -lh {} \; 2>/dev/null | sort -k5 -hr`。
- 预期结果：列出大文件清单，确认是否为日志、备份、镜像层或业务文件。

**步骤 4：清理系统日志。**

- 操作：Rocky 用 `journalctl --vacuum-time=7d`；`find /var/log -name '*.gz' -mtime +30 -delete`，`find /var/log -name '*.log' -mtime +30 -exec gzip {} \;`。
- 预期结果：`/var/log` 占用下降 30% 以上；`df -h` 显示对应挂载点下降。

**步骤 5：清理软件包缓存。**

- 操作：Rocky 用 `dnf clean all`；Ubuntu 用 `apt-get clean`，`apt-get autoclean`。
- 预期结果：`/var/cache` 占用下降 50% 以上；`du -sh /var/cache` 可验证。

**步骤 6：清理 Docker 无用镜像与容器。**

- 操作：`docker system df`，`docker image prune -a -f`，`docker container prune -f`，`docker volume prune -f`。
- 预期结果：`/var/lib/docker` 占用下降；`docker system df` 显示回收空间大于 1 GB。

**步骤 7：清理 MySQL 与 Redis 日志与备份。**

- 操作：确认 MySQL binlog 后执行 `PURGE BINARY LOGS BEFORE DATE_SUB(NOW(), INTERVAL 7 DAY)`；清理 `/var/lib/mysql` 旧备份，`redis-cli LASTSAVE` 后确认快照备份。
- 预期结果：MySQL 数据目录占用下降；`systemctl status mysqld` 仍为 `active`。

**步骤 8：清理 Kubernetes 异常 Pod 与镜像缓存。**

- 操作：`kubectl get pods -A --field-selector=status.phase=Failed`，`kubectl delete pod <Pod名> -n <命名空间>`；节点执行 `docker image prune -f` 或 `crictl images prune`。
- 预期结果：Failed Pod 清零；节点磁盘占用下降 10% 以上。

**步骤 9：压缩归档而非直接删除。**

- 操作：`tar -czf /backup/log-$(date +%F).tar.gz /var/log/app` 后删除原文件，`tar -czf /backup/data-old.tar.gz /data/old`。
- 预期结果：归档文件写入 `/backup`，原目录占用下降；归档文件大小应小于原目录 70%。

**步骤 10：评估是否需要扩容并复核阈值。**

- 操作：`df -h`，`df -i`，`systemctl --failed`。
- 预期结果：挂载点使用率应小于 80%；若清理后仍大于 85%，按 OPS-SRV-003 扩容；服务状态无失败。

## 6 验证方法

- 执行 `df -h` 确认使用率降至 80% 以下，`df -i` 确认 inode 降至 80% 以下。
- 执行 `du -sh /var/log /var/lib/docker /var/lib/mysql` 确认主要目录下降。
- 执行 `systemctl --failed`，`docker ps`，`kubectl get nodes`，确认服务正常。
- 在 Grafana 查看磁盘面板，确认 1 小时趋势下降且无反弹。

## 7 回滚/恢复方法

- 删除文件前先归档至 `/backup`，误删时用 `tar -xzf /backup/xxx.tar.gz -C /` 恢复。
- 若误删日志，执行 `systemctl restart rsyslog`（Rocky）或 `systemctl restart systemd-journald` 后重新生成。
- 若误删 Docker 镜像，执行 `docker pull <镜像名>:<标签>` 重新拉取。
- 若误删 MySQL binlog，先确认备份存在，再从备份恢复并重建复制。
- 回滚后重新执行 `df -h`，确认容量与服务正常。

## 8 异常处理

| 异常现象 | 处理方法 | 阈值/时限 |
| --- | --- | --- |
| 磁盘使用率 ≥ 95% | 紧急清理日志，必要时挂载临时盘 | 15 分钟内处理 |
| inode 使用率 ≥ 90% | 查找小文件 `find / -type f -size -10k` 并清理 | 30 分钟内处理 |
| 删除后空间未释放 | 检查已删除打开文件 `lsof +L1` 并重启服务 | 30 分钟内处理 |
| 清理后仍 ≥ 85% | 执行 OPS-SRV-003 扩容 | 24 小时内完成 |
| 根目录写满无法登录 | 通过救援模式或云控制台挂载处理 | 1 小时内处理 |

## 9 注意事项

- 删除文件前必须列清单并审批，禁止直接 `rm -rf /` 类操作。
- 业务文件、数据库文件与备份文件须经负责人确认后才能删除。
- 清理日志应保留最近 7 天，归档文件保存至少 30 天。
- Docker 清理前确认无正在运行的容器依赖被删镜像。
- 处理后须在 24 小时内更新容量台账与 Grafana 告警阈值。

## 10 执行记录模板

| 日期 | 主机名 | 挂载点 | 处理前使用率 | 主要占用来源 | 清理/扩容措施 | 处理后使用率 | 执行人 | 审核人 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 | srv-web-01 | / | 93% | /var/log 占 45 GB | 清理 30 天日志，释放 28 GB | 68% | 运维工程师 | 运维主管 |
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- [OPS-SRV-001 Linux服务器日常巡检 SOP](./OPS-SRV-001-Linux服务器日常巡检.md)
- [OPS-SRV-002 Linux用户、用户组与权限管理 SOP](./OPS-SRV-002-Linux用户组与权限管理.md)
- [OPS-SRV-003 Linux磁盘扩容与文件系统扩容 SOP](./OPS-SRV-003-Linux磁盘扩容与文件系统扩容.md)
- [DB-014 数据库巡检 SOP](../04-DB数据库运维/DB-014-数据库巡检.md)
- [BKP-005 备份与灾备 SOP](../08-BKP备份与灾备/BKP-005-备份与灾备.md)

处理完成后将记录归档至运维台账，异常项须在 24 小时内闭环。
