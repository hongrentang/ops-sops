# OPS-BKP-004 备份校验 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-BKP-004 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每周（周日 02:00），重大变更后立即校验 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Rocky Linux 9 / Ubuntu 22.04、MySQL 8.0、Redis 7、Windows Server 2019/2022 |

## 1. 目的

发现“备份成功但无法恢复”的问题：校验文件完整性、校验和、抽样恢复，并将校验结果告警化。

## 2. 适用范围

所有备份：文件备份（tar/zstd/robocopy）、MySQL 全量与 Binlog、Redis RDB、K8s etcd 快照、Windows wbadmin。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行校验脚本，记录结果，处理损坏备份 |
| 运维主管 | 审核校验报告，决定是否重新备份 |
| DBA | 抽样恢复数据库并验证数据 |

## 4. 前置条件

- 账号：`root`/`sudo`、MySQL `backup`、Windows 域管理员。
- 工具：`sha256sum`、`tar`、`zstd`、`gzip -t`、`xtrabackup`、`redis-check-rdb`、`rclone check`。
- 备份：校验前确认备份已完成且磁盘剩余 ≥20%。
- 变更单：校验失败导致重备须有变更单。
- 窗口：每周周日 02:00–04:00，抽样恢复使用独立测试实例，禁止在生产库上恢复。

## 5. 操作步骤

### 步骤 1：盘点待校验备份

- **目的**：确定校验范围。
- **命令或操作**：

```bash
ls -lth /backup/daily | head -20; ls -lth /backup/mysql | head -20
find /backup -type f -mtime -7 | wc -l
```

- **预期结果**：近 7 天备份清单完整，无缺失日期。

### 步骤 2：校验校验和

- **目的**：快速发现传输/存储损坏。
- **命令或操作**：

```bash
cd /backup/daily && sha256sum -c SHA256SUMS
rclone check local:/backup/mysql remote:backup/mysql --one-way
```

- **预期结果**：全部 `OK`，差异数 0。

### 步骤 3：校验压缩包完整性

- **目的**：保证包可解压。
- **命令或操作**：

```bash
tar -I zstd -tf /backup/weekly/web01_full_*.tar.zst | head -20
gzip -t /backup/mysql/appdb_*.sql.gz && echo OK
```

- **预期结果**：退出码 0，无 `corrupt` 报错。

### 步骤 4：校验 MySQL 全量备份

- **目的**：保证 XtraBackup 可恢复。
- **命令或操作**：

```bash
xtrabackup --prepare --target-dir=/backup/mysql/full_20261230_020000 --apply-log-only
cat /backup/mysql/full_20261230_020000/xtrabackup_info | grep -i status
```

- **预期结果**：`status: backup_completed`。

### 步骤 5：校验 Binlog 连续性

- **目的**：保证 PITR 无断点。
- **命令或操作**：

```bash
mysql -uroot -p -e "SHOW BINARY LOGS;"
ls -1 /backup/mysql/binlog/mysql-bin.* | sort
mysqlbinlog --base64-output=DECODE-ROWS -vv /backup/mysql/binlog/mysql-bin.000001 | head -20
```

- **预期结果**：序号连续，`mysqlbinlog` 可解析。

### 步骤 6：校验 Redis RDB

- **目的**：保证 RDB 可加载。
- **命令或操作**：

```bash
redis-check-rdb /backup/redis/dump_20261230_020000.rdb
```

- **预期结果**：`Checksum OK`，退出码 0。

### 步骤 7：抽样恢复文件（≥10 个检查项）

- **目的**：验证真实可恢复性。
- **命令或操作**：抽样恢复并逐项检查：

| # | 检查项 | 方法 | 通过标准 |
|---|---|---|---|
| 1 | 压缩包解压 | `tar -xf` 到 `/tmp/restore_test` | 退出码 0 |
| 2 | 文件数量 | `find /tmp/restore_test -type f \| wc -l` | 与清单差 <1% |
| 3 | 关键文件存在 | `ls -l /etc/nginx/nginx.conf /data/app.jar` | 存在 |
| 4 | 内容比对 | `diff -r /data /tmp/restore_test/data` | 无差异（排除日志） |
| 5 | 权限与属主 | `stat -c '%U %a %n' /tmp/restore_test/etc/*` | 与源一致 |
| 6 | MySQL 行数 | 恢复测试库 `SELECT COUNT(*)` | 与生产差 <5% |
| 7 | Binlog 恢复 | 恢复到指定时间点抽查 10 条 | 数据一致 |
| 8 | Redis 启动 | 用备份 RDB 启动临时实例 `PING` | `PONG` |
| 9 | Windows 恢复 | `robocopy` 恢复抽样文件比对 | 退出码 <8 |
| 10 | 异地副本 | `rclone ls remote:backup` 抽查 5 个文件 | 存在且大小一致 |
| 11 | etcd 快照 | `etcdctl snapshot status` | 无错误 |
| 12 | 备份时长 | 对比脚本日志 | <基线 ×1.5 |

- **预期结果**：12 项全部通过，记录到校验报告。

### 步骤 8：处理损坏备份

- **目的**：及时重备。
- **命令或操作**：损坏文件立即重跑备份脚本并重新校验；连续 2 次失败升级运维主管。
- **预期结果**：重备后校验通过，备份时间在 24 小时内。

### 步骤 9：记录与告警

- **目的**：留痕与可视化。
- **命令或操作**：将结果写入 `/backup/reports/verify_20261230.md`，失败时触发邮件/钉钉告警；Grafana 面板更新“最后校验时间”。
- **预期结果**：报告归档，告警已发送。

## 6. 验证方法

1. 复核 12 项抽样结果签字。
2. 检查校验报告与实际文件时间一致。
3. 随机再抽 1 个备份手动校验，确认无误报。

## 7. 回滚/恢复方法

校验本身不改生产数据；抽样恢复使用测试实例，完成后清理：

```bash
rm -rf /tmp/restore_test
mysql -uroot -p -e "DROP DATABASE IF EXISTS restore_test;"
```

若校验发现生产数据异常，按 OPS-BKP-005 恢复演练流程处理。

## 8. 异常处理

| 异常 | 处理 |
|---|---|
| 校验和不匹配 | 重传/重备，查磁盘 SMART（OPS-SRV-018） |
| `xtrabackup` 状态非 completed | 重新 `--prepare`，不行则全量重备 |
| Binlog 断号 | 从主库补 `FLUSH BINARY LOGS` 并归档缺失段 |
| 抽样恢复失败 | 按 OPS-BKP-005 演练定位，24 小时内重备 |

## 9. 注意事项

- **危险操作前强调备份、维护窗口、双人复核**：删除损坏备份前，先确认有更新的可用备份并双人确认。
- 校验 ≠ 恢复演练：校验看完整性，演练看业务可用性（OPS-BKP-005）。
- 校验脚本失败必须 `exit 1`，禁止静默成功。
- 校验结果保留 1 年。

## 10. 执行记录模板

| 执行人 | 执行时间 | 校验范围 | 12 项通过数 | 结果 | 异常 | 审批 |
|---|---|---|---|---|---|---|
|  | 2026-12-30 02:00 | 文件/MySQL/Redis/异地 | 12/12 | 通过/未通过 |  | 运维主管 |

## 11. 相关 SOP 链接

- OPS-BKP-001 备份策略总则 SOP
- OPS-BKP-002 服务器文件备份 SOP
- OPS-BKP-003 数据库备份策略 SOP
- OPS-BKP-005 备份恢复演练 SOP
- OPS-BKP-007 异地备份 SOP
- OPS-BKP-008 备份介质与保留周期管理 SOP
