# OPS-BKP-002 服务器文件备份 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-BKP-002 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每日（增量），每周全量（周六 00:00） |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Rocky Linux 9 / CentOS Stream 9、Ubuntu 22.04、Windows Server 2019/2022、Nginx、Docker |

## 1. 目的

保证服务器文件（系统配置、应用文件、上传数据、日志归档、Docker 镜像与卷）每日可恢复，RPO ≤ 1 小时（P0 增量）、RTO ≤ 2 小时。

## 2. 适用范围

所有生产 Linux/Windows 服务器；备份源包括 `/etc`、`/data`、`/var/www`、Nginx 配置与日志、Docker 卷（`/var/lib/docker/volumes`）、Windows `C:\Data` 与系统状态。临时目录 `/tmp`、缓存不备份。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 编写/维护备份脚本，执行每日增量与周全量，处理告警 |
| 运维主管 | 审核备份清单与保留策略，审批恢复 |
| 应用负责人 | 确认应用停止写入的窗口（如需一致性） |
| 安全工程师 | 确认备份加密与异地权限 |

## 4. 前置条件

- 账号：Linux `root`/`sudo`；Windows 域管理员；备份目标账号 `backup`（目标目录写权限）。
- 工具：`rsync`、`tar`、`zstd`、`sha256sum`、`rclone`；Windows：PowerShell、`robocopy`、`wbadmin`。
- 备份：首次全量前，先手动备份 `/etc` 与应用配置到本地 `tar` 包并校验。
- 变更单：新增备份目录或改窗口须有变更单 `CHG-YYYYMMDD-NNN`。
- 窗口：每日增量 01:00–03:00；周全量周六 00:00–04:00；禁止在业务高峰（09:00–22:00）执行全量。

## 5. 操作步骤

### 步骤 1：确认备份清单与磁盘空间

- **目的**：避免漏备与空间不足。
- **命令或操作**：

```bash
df -h /backup; du -sh /data /var/www /etc 2>/dev/null
# Windows
Get-PSDrive -PSProvider FileSystem | Format-Table Name,Free,Used
```

- **预期结果**：备份目标剩余空间 ≥ 源数据量 × 1.5；磁盘使用率 <80%。

### 步骤 2：停止或降低写入（按需）

- **目的**：保证一致性。
- **命令或操作**：对需停写的应用，先优雅停服：

```bash
systemctl stop nginx   # 仅在维护窗口内
# Windows
Stop-Service -Name W3SVC -Force
```

- **预期结果**：`systemctl status` 显示 inactive；不需停服的目录直接备份。

### 步骤 3：执行 Linux 全量备份

- **目的**：生成可恢复的压缩包。
- **命令或操作**：

```bash
tar --numeric-owner --acls --xattrs --exclude='/tmp' --exclude='*.cache' \
  -I 'zstd -19' -cf /backup/weekly/web01_full_20261230_000000.tar.zst \
  /etc /data /var/www
```

- **预期结果**：退出码 0，文件大小与上次偏差 <30%。

### 步骤 4：执行每日增量备份（rsync）

- **目的**：快速同步变更文件。
- **命令或操作**：

```bash
rsync -aHAX --delete --link-dest=/backup/daily/web01_20261229_010000 \
  /data/ /backup/daily/web01_20261230_010000/
```

- **预期结果**：增量包仅含变更文件，耗时 <10 分钟（10 GB 数据基线）。

### 步骤 5：备份 Docker 镜像与卷

- **目的**：容器数据可恢复。
- **命令或操作**：

```bash
docker image ls --format '{{.Repository}}:{{.Tag}}' > /backup/docker-images.txt
tar -cf /backup/docker-volumes_20261230.tar /var/lib/docker/volumes
```

- **预期结果**：镜像清单与卷归档完整。

### 步骤 6：Windows 文件备份（robocopy）

- **目的**：Windows 数据同步。
- **命令或操作**：

```powershell
robocopy C:\Data D:\Backup\daily\WIN01_20261230_010000 /MIR /R:3 /W:5 /LOG:D:\Backup\log.txt /NP
# 系统状态备份
wbadmin start backup -backupTarget:D: -include:C: -allCritical -quiet
```

- **预期结果**：`robocopy` 退出码 <8；`wbadmin get versions` 有当日记录。

### 步骤 7：生成校验和

- **目的**：校验完整性。
- **命令或操作**：

```bash
cd /backup/daily && sha256sum web01_* > SHA256SUMS && sha256sum -c SHA256SUMS
```

- **预期结果**：全部 `OK`。

### 步骤 8：配置定时任务

- **目的**：自动化执行。
- **命令或操作**：

```bash
# 每日 01:00 增量，周六 00:00 全量
0 1 * * * /usr/local/bin/backup_daily.sh >> /var/log/backup.log 2>&1
0 0 * * 6 /usr/local/bin/backup_weekly.sh >> /var/log/backup.log 2>&1
```

- **预期结果**：`crontab -l` 可见，`systemctl status cron`/`crond` 为 active。

### 步骤 9：清理过期备份

- **目的**：控制存储。
- **命令或操作**：

```bash
find /backup/daily -maxdepth 1 -type d -name 'web01_*' -mtime +7 -print  # 先预览
find /backup/daily -maxdepth 1 -type d -name 'web01_*' -mtime +7 -exec rm -rf {} +
```

- **预期结果**：日备保留 7 天，周备保留 4 周，清理后磁盘 <80%。

### 步骤 10：验证与告警

- **目的**：确认备份成功。
- **命令或操作**：

```bash
tar -I zstd -tf /backup/weekly/web01_full_*.tar.zst | head -20
ls -lth /backup/daily | head -10
```

- **预期结果**：可列出文件；失败时脚本 `exit 1` 并发邮件/钉钉告警。

## 6. 验证方法

1. `sha256sum -c` 全部 OK。
2. 随机抽取 3 个文件恢复到 `/tmp/restore_test` 并比对 `diff -r`。
3. 检查近 7 天备份文件连续无缺失。
4. Grafana 备份面板“最近备份时间”在 24 小时内。

## 7. 回滚/恢复方法

恢复文件到原路径前，先备份当前状态：

```bash
tar -I zstd -xf /backup/weekly/web01_full_20261230_000000.tar.zst -C /
# 或增量
rsync -aHAX /backup/daily/web01_20261230_010000/ /data/
```

Windows 用 `robocopy D:\Backup\daily\WIN01_20261230_010000 C:\Data /MIR`。恢复后重启服务并验证业务。

## 8. 异常处理

| 异常 | 处理 |
|---|---|
| `rsync` 退出码 ≠0 | 查 `/var/log/backup.log`，磁盘 >90% 先扩容（OPS-SRV-003） |
| 备份文件 0 字节 | 检查源目录权限与 `tar` 退出码，重跑 |
| `robocopy` 退出码 ≥8 | 查日志，复制失败文件重试 |
| 备份耗时 >30 分钟 | 检查 I/O，改用 `zstd -3` 降低压缩比 |

## 9. 注意事项

- **危险操作前强调备份、维护窗口、双人复核**：`--delete`、`rm -rf` 清理前先预览并双人确认。
- 备份期间禁止修改源目录结构（新增/删除顶级目录）。
- 备份目标与源不可在同一磁盘（至少不同分区，重要数据异地，见 OPS-BKP-007）。
- 排除 `*.cache`、日志滚动文件，避免备份膨胀。

## 10. 执行记录模板

| 执行人 | 执行时间 | 主机 | 备份类型 | 文件大小 | 结果 | 异常 | 审批 |
|---|---|---|---|---|---|---|---|
|  | 2026-12-30 01:00 | web01 | 增量/全量 |  | 通过/未通过 |  | 运维主管 |

## 11. 相关 SOP 链接

- OPS-BKP-001 备份策略总则 SOP
- OPS-BKP-003 数据库备份策略 SOP
- OPS-BKP-004 备份校验 SOP
- OPS-BKP-005 备份恢复演练 SOP
- OPS-BKP-007 异地备份 SOP
- OPS-BKP-008 备份介质与保留周期管理 SOP
