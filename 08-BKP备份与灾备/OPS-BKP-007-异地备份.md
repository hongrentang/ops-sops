# OPS-BKP-007 异地备份 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-BKP-007 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 每日 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

本 SOP 用于将生产数据每日备份至异地灾备中心，保障主中心损毁后仍可恢复。
备份覆盖 MySQL 8.0、Redis 7、文件系统与 Kubernetes 1.29 配置，异地传输后须校验完整性。
目标：异地备份完成率 100%，传输耗时 ≤4 小时，校验失败率 ≤0.5%，RPO ≤24 小时（核心库 ≤1 小时）。

## 2 适用范围

适用于 Rocky 9 与 Ubuntu 22.04 服务器，含 MySQL 8.0、Redis 7、Docker 卷与 Kubernetes 持久化卷（PV）。
异地目标包括异地 NAS、对象存储（S3 兼容）与异地备中心服务器，链路带宽建议 ≥100 Mbps。
不适用于本地增量备份（见 OPS-BKP-001）与介质归档（见 OPS-BKP-008）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 配置与执行备份脚本、传输与校验、处理失败告警 |
| 运维主管 | 每周抽查备份成功率与校验结果，批准保留策略变更 |
| DBA | 确认 MySQL 全量+binlog 备份窗口与一致性快照 |
| 网络工程师 | 保障异地链路带宽与延迟，排查传输中断 |
| 安全工程师 | 管理异地存储访问密钥与加密校验 |

## 4 前置条件

- 异地存储空间剩余 ≥500 GB 且可用率 ≥90%，可用空间 ≥预计备份量 2 倍。
- SSH 免密登录、rclone/rsync 与 `xtrabackup` 工具版本已核对：MySQL 8.0 兼容版本、Redis 7 客户端。
- 异地链路延迟 ≤50 ms，丢包率 ≤1%，连续 10 分钟测速 ≥50 Mbps。
- Prometheus 备份指标采集正常，Grafana 备份面板可查看最近 24 小时数据。

## 5 操作步骤

### 步骤 1：检查本地备份源状态

命令：`df -h /backup`；`mysqladmin -u root -p ping`；`redis-cli PING`
预期结果：本地备份盘可用空间 ≥200 GB，MySQL 与 Redis 均返回正常响应（`mysqld is alive` / `PONG`）。

### 步骤 2：执行 MySQL 8.0 全量备份

命令：`xtrabackup --backup --user=root --password=<密码> --target-dir=/backup/mysql/$(date +%F)`
预期结果：备份完成，`xtrabackup_checkpoints` 存在且 `backup_end` 时间戳距今 ≤30 分钟，压缩比 ≥30%。

### 步骤 3：导出 MySQL binlog 增量

命令：`mysql -e "SHOW MASTER STATUS\\G"`；`tar czf /backup/mysql/binlog-$(date +%F).tar.gz /var/lib/mysql/binlog*`
预期结果：binlog 文件时间戳距今 ≤10 分钟，归档大小 ≥1 KB，文件数与主库一致。

### 步骤 4：执行 Redis 7 快照备份

命令：`redis-cli BGSAVE`；`redis-cli LASTSAVE`；`cp -a /var/lib/redis/dump.rdb /backup/redis/dump-$(date +%F).rdb`
预期结果：`BGSAVE` 返回 `Background saving started`，快照文件大小 ≥1 KB 且与源文件 `sha256sum` 一致。

### 步骤 5：备份文件系统与配置

命令：`tar czf /backup/files/app-$(date +%F).tar.gz /data/app /etc/redis /etc/mysql`
预期结果：归档生成成功，`tar tzf` 可列出 ≥100 个文件，无 `gzip: stdin: not in gzip format` 错误。

### 步骤 6：生成校验和清单

命令：`cd /backup && find . -type f -exec sha256sum {} + > SHA256SUMS`
预期结果：`SHA256SUMS` 行数与备份文件数一致（差值 ≤0），文件大小 ≥1 KB。

### 步骤 7：导出 Kubernetes 配置

命令：`kubectl get all -A -o yaml > /backup/k8s/k8s-$(date +%F).yaml`；`kubectl get pv -A`
预期结果：YAML 行数 ≥500 行，关键命名空间资源齐全，PV 绑定状态为 `Bound`。

### 步骤 8：异地传输至备中心

命令：`rsync -avz --progress /backup/ <异地IP>:/backup/remote/`；或 `rclone sync /backup/ remote:backup/ --progress`
预期结果：传输耗时 ≤4 小时，退出码为 0，异地文件数与本地一致（差值 ≤0）。

### 步骤 9：异地校验完整性

命令：`sha256sum -c /backup/remote/SHA256SUMS`；`xtrabackup --prepare --target-dir=/backup/remote/mysql/<日期>`
预期结果：校验全部 `OK`，失败数 ≤1 个文件且已重传，prepare 完成无错误。

### 步骤 10：更新索引与告警

命令：`echo "$(date +%F) OK $(du -sh /backup/remote | awk '{print $1}')" >> /backup/remote/index.log`；`curl -s http://<PrometheusIP>:9090/-/ready`
预期结果：索引日志写入成功，Prometheus 指标 `backup_last_success_timestamp` 更新，Grafana 面板显示当日备份 `success`。

## 6 验证方法

- 抽查异地目录：`ls -lh /backup/remote/`，确认当日 MySQL、Redis、文件归档齐全，大小偏差 ≤5%。
- 执行 `sha256sum -c` 抽查 10 个文件，全部 `OK`。
- 随机恢复演练：每月将 1 份 MySQL 全量备份恢复至测试库，`SELECT COUNT(*)` 与生产偏差 ≤0.1%。
- Prometheus 查询 `backup_last_success_timestamp`，距今 ≤26 小时；Grafana 备份成功率 ≥99%（近 7 天）。

## 7 回滚/恢复方法

- 传输失败时：保留本地备份不删除，重新执行步骤 8，`rsync` 自动断点续传，耗时 ≤剩余量/50 Mbps。
- 校验失败时：删除异地损坏文件，重新执行对应备份步骤并重传，校验通过后方可标记当日完成。
- 若异地存储误删：从本地 `/backup/` 全量重传，耗时 ≤4 小时，完成后重新生成 `SHA256SUMS`。

## 8 异常处理

| 异常 | 处理方法 |
|---|---|
| 传输中断 | 检查链路 `ping -c 20 <异地IP>`，恢复后 `rsync` 断点续传 |
| 空间不足 | 清理 30 天前旧备份（按 OPS-BKP-008），扩容至 ≥500 GB |
| 校验失败 | 重新备份并重传该文件，连续 2 次失败则更换异地存储节点 |
| 备份超时 >4 小时 | 增大压缩级别或拆分大文件，次日改用增量优先策略 |

## 9 注意事项

- 备份窗口避开业务高峰（建议 02:00–04:00），单次备份 CPU 占用 ≤50%、IO 占用 ≤60%。
- 异地传输使用 SSH 加密，密钥存放密码库，禁止明文密码写入脚本。
- 每日备份保留本地 7 天、异地 30 天，过期清理按 OPS-BKP-008 执行。
- 备份成功后须在执行记录中登记校验结果，失败当日 12 小时内重做。

## 10 执行记录模板

| 字段 | 内容 |
|---|---|
| 执行日期 |  |
| 备份类型 | 全量 / 增量 |
| 备份范围 | MySQL / Redis / 文件 / K8s |
| 异地存储位置 |  |
| 传输耗时（分钟） |  |
| 校验结果 | 通过 / 失败 |
| 执行人 |  |
| 审核人 |  |

## 11 相关 SOP 链接

- [OPS-BKP-006 灾难恢复（DR）切换](OPS-BKP-006-灾难恢复切换.md)
- [OPS-BKP-008 备份介质与保留周期管理](OPS-BKP-008-备份介质与保留周期管理.md)
- OPS-BKP-001 数据库全量备份
- OPS-BKP-002 Redis 持久化备份
- OPS-MON-001 Prometheus 与 Grafana 监控部署
