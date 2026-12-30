# OPS-SEC-008 勒索病毒应急 SOP
## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SEC-008 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

本规程规定勒索病毒（Ransomware）爆发后的隔离、止损、解密与恢复流程，目标是将数据丢失控制在最小范围，将业务恢复时间（RTO）控制在 4 小时内。发现加密文件、勒索信或异常 mass 进程时立即启动本规程，不得先尝试解密再隔离。恢复后须验证备份完整率 100%，且病毒特征库更新至最新。
## 2 适用范围

- Rocky Linux 9 与 Ubuntu 22.04 服务器（Web、数据库、文件、跳板机）。
- MySQL 8.0、Redis 7 的数据目录与备份目录。
- Docker、Kubernetes 1.29 的镜像层、PVC 与共享存储。
- 备份存储（NAS、对象存储）及 Prometheus/Grafana 采集节点。
- 不适用于普通病毒感染（无加密行为），普通病毒按杀毒专项处理。
## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 现场运维工程师 | 执行断网隔离、快照、杀毒与恢复，30 分钟内到场。 |
| 安全运维工程师 | 判定病毒家族、样本哈希，确认 IOC 并指导清理。 |
| 运维主管 | 宣布应急启动，批准恢复版本与业务上线。 |
| DBA | 负责 MySQL 8.0 数据恢复与一致性校验。 |
| 备份管理员 | 提供最近可用备份并验证其未被加密。 |
## 4 前置条件

- 已确认备份策略：3-2-1 备份、异地副本与不可变（immutable）备份开启。
- 应急工具包就绪：ClamAV、rkhunter、chkrootkit、离线 ISO、备用网线与电源。
- 已准备干净介质：未被感染的 U 盘、光盘或救援 Live 系统。
- 已确认最近一次备份时间与校验和，备份年龄 ≤24 小时。
- 已开通应急通讯群，电话、值班表与供应商热线可达。

## 5 操作步骤

### 5.1 判定与宣布

- 操作：确认出现 `.locked`、`.enc`、`.crypto` 后缀文件或 `README_DECRYPT` 勒索信，执行 `ls -la /data | head -20` 与 `ps aux --sort=-%cpu | head -10`。
- 预期结果：加密文件数 ≥10 个或勒索信存在即判定爆发，15 分钟内宣布 P0 并拉群。

### 5.2 立即断网隔离

- 操作：拔网线或执行 `ip link set eth0 down` 与 `iptables -P INPUT DROP -P OUTPUT DROP`，保留管理口单 IP。
- 预期结果：主机外网 ping 丢包率 = 100%，内网仅应急 IP 可达，隔离在 10 分钟内完成。

### 5.3 快照与取证

- 操作：对虚拟机做只读快照，执行 `sha256sum /data/* | head -20 > /tmp/evidence.sha256` 并拍照勒索信。
- 预期结果：快照状态为已完成，证据哈希文件 ≥10 条，原始文件只读保留 ≥30 天。

### 5.4 停写与杀毒

- 操作：执行 `systemctl stop nginx mysql redis-server docker kubelet`，再以离线介质启动 ClamAV：`clamscan -r --remove / --log=/tmp/clamav.log`。
- 预期结果：病毒进程清零，ClamAV 检出数与清除数一致，特征库版本为当日最新。

### 5.5 恢复数据目录

- 操作：从异地不可变备份恢复，执行 `rsync -av --delete /backup/immutable/ /data/`，并校验 `du -sh /data` 与备份清单。
- 预期结果：恢复文件数与备份清单偏差 = 0，恢复耗时 ≤2 小时，校验和匹配率 = 100%。

### 5.6 恢复 MySQL 8.0

- 操作：执行 `mysqld --initialize-insecure`（全新）或 `mysql -uroot -p < backup.sql`，再查 `SHOW TABLE STATUS;` 与 `SELECT COUNT(*) FROM <核心表>;`。
- 预期结果：核心表行数与备份前基线偏差 ≤0.1%，`mysqlcheck -A` 错误数 = 0。

### 5.7 恢复 Redis 7 与容器

- 操作：恢复 `dump.rdb`/`appendonly.aof` 后执行 `redis-cli INFO persistence`；Kubernetes 执行 `kubectl rollout restart deployment -n <ns>`。
- 预期结果：Redis `loading:0`，Pod Ready 数 = 期望数，CrashLoopBackOff = 0 个。

### 5.8 加固与复测

- 操作：修改全部口令（长度 ≥16 位）、重置 SSH 密钥，执行 `rkhunter --check --sk` 与 `clamscan -r /`。
- 预期结果：rootkit 检出 = 0，病毒检出 = 0，防火墙仅放行白名单 IP（≤10 个）。

### 5.9 业务上线与复盘

- 操作：执行 `curl -I http://localhost/`、MySQL 连接测试与 Grafana 看板核对，填写复盘报告。
- 预期结果：业务可用率 ≥99.9%，RTO ≤4 小时，复盘在 48 小时内完成并归档。

## 6 验证方法

- 抽查 20 个恢复文件 `sha256sum` 与备份清单逐一比对，匹配率 = 100%。
- 执行 `find / -name '*.locked' -o -name '*.enc' | wc -l`，结果 = 0。
- MySQL 执行 `SELECT COUNT(*) FROM information_schema.TABLES;` 与备份前一致。
- Prometheus 指标 `up{job="node"}` 恢复为 1，Grafana 面板无红色告警 ≥30 分钟。

## 7 回滚/恢复方法

- 若恢复版本错误，立即回滚至上一快照：`virsh snapshot-revert <vm> <snap>` 或 `kubectl rollout undo deployment/<name>`，5 分钟内完成。
- 若恢复后仍检出病毒，重新断网隔离，回到 5.2 步，不得带毒上线。
- 备份本身被加密时改用异地不可变副本，RTO 延长至 8 小时并升级通报。

## 8 异常处理

| 异常现象 | 处理方法 |
|---|---|
| 备份也被加密 | 切换异地 immutable 副本，核对 `immutable` 属性 `lsattr`。 |
| 勒索信要求赎金 | 严禁付款，先联系安全厂商，保留谈判记录。 |
| 恢复后病毒复发 | 判定为残留进程，`ps aux` 查 PPID=1 的异常进程并杀毒。 |
| MySQL 恢复行数偏差 >0.1% | 换用更早备份并做 binlog 增量恢复。 |
| 断网后仍有流量 | 检查无线网卡与 Docker bridge，执行 `ip link set wlan0 down`。 |

## 9 注意事项

- 隔离前禁止登录被感染主机执行写操作，取证优先于修复。
- 严禁使用被感染主机的备份覆盖干净介质，备份须异地隔离 ≥24 小时。
- 恢复期间禁止开启自动备份，防止病毒二次扩散至备份。
- 所有口令、密钥在恢复后必须全部更换，不得沿用旧口令。
- 应急演练每季度至少 1 次，演练 RTO 须 ≤4 小时。

## 10 执行记录模板

| 发现时间 | 报告人 | 感染主机 | 病毒家族 | 隔离完成时间 | 恢复备份时间 | RTO | 业务上线时间 | 审核人 |
|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  | 运维主管 |

## 11 相关 SOP 链接

- [OPS-SEC-007 安全日志审计](./OPS-SEC-007-安全日志审计.md)
- [OPS-SEC-009 等保/合规检查](./OPS-SEC-009-等保合规检查.md)
- [DB-014 数据库备份与恢复](../04-DB数据库运维/DB-014-数据库备份与恢复.md)
- [BKP-005 备份策略与验证](../08-BKP备份与灾备/BKP-005-备份策略与验证.md)
