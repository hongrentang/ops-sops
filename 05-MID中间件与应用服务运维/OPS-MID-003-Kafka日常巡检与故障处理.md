# OPS-MID-003 Kafka 日常巡检与故障处理

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-MID-003 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 每日 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Apache Kafka 3.6+（KRaft 模式优先，ZooKeeper 模式亦适用）、Rocky Linux 9 / Ubuntu 22.04、Java 11/17 |

## 1 目的

每日巡检 Kafka 集群 Broker、Controller、Topic 分区副本、Consumer Group 消费滞后与磁盘/日志，量化阈值告警，及时处理 Under Replicated Partitions、ISR 收缩、消费积压等故障，保障消息可靠投递。

## 2 适用范围

适用于生产 Kafka 集群（≥3 Broker）的日常巡检与常见故障处理：Broker 宕机、分区副本落后、消费滞后、磁盘满、日志积压。升级见 OPS-MID-008，ZooKeeper 巡检见 OPS-MON-001。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 执行人（运维工程师） | 执行巡检、记录指标、处理一般故障 |
| 审核人（运维主管） | 复核 P0 指标（URP、ISR）、批准分区/副本变更 |
| 开发负责人 | 消费滞后 > 阈值时确认消费端代码 |

## 4 前置条件

- 账号：`kafka` 用户 + sudo；`kafka-topics.sh`、`kafka-consumer-groups.sh`、`kafka-broker-api-versions.sh` 在 PATH 或 `$KAFKA_HOME/bin`。
- 工具：`df`、`ss`、`jstat`（可选）、`kafka-dump-log.sh`。
- 备份：巡检不改配置；若涉及 `kafka-configs.sh` 变更，先导出 `kafka-topics.sh --describe` 与 `kafka-configs.sh --describe`。
- 变更单：新增/删除 Topic、调整副本因子、重启 Broker 须走 OPS-REL-001；窗口外仅做只读巡检。
- 基线：确认集群 Broker 数、关键 Topic 副本因子（生产建议 ≥3）、消费组关键 Topic 列表。

## 5 操作步骤

巡检类共 **12 个检查项**，逐项记录实际值与阈值判定。

### 5.1 Broker 存活与版本

- **目的**：确认全部 Broker 在线。
- **命令或操作**：
  ```bash
  $KAFKA_HOME/bin/kafka-broker-api-versions.sh --bootstrap-server localhost:9092 2>/dev/null | grep -c '^id:'
  $KAFKA_HOME/bin/kafka-topics.sh --bootstrap-server localhost:9092 --list | head
  ```
- **预期结果**：Broker 数 = 集群规划数（≥3）；Topic 列表可返回。阈值：少 1 个 Broker 立即告警。

### 5.2 Under Replicated Partitions（URP）

- **目的**：副本未同步的分区是最危险指标。
- **命令或操作**：
  ```bash
  $KAFKA_HOME/bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe --under-replicated-partitions
  ```
- **预期结果**：输出为空。阈值：URP > 0 告警，> 10 或持续 > 5 分钟 P0 处理。

### 5.3 ISR 收缩 / Offline Partitions

- **目的**：ISR 低于副本因子说明副本落后；Offline 分区不可写。
- **命令或操作**：
  ```bash
  $KAFKA_HOME/bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe --unavailable-partitions
  $KAFKA_HOME/bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic <关键Topic> | head -20
  ```
- **预期结果**：`--unavailable-partitions` 为空；各分区 `Isr` 数量 = `Replicas` 数量。阈值：任一分区 ISR < Replicas 告警。

### 5.4 Consumer Group 消费滞后（LAG）

- **目的**：消费积压直接影响业务时效。
- **命令或操作**：
  ```bash
  $KAFKA_HOME/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list
  $KAFKA_HOME/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group <组名>
  ```
- **预期结果**：关键组 LAG < 1000 且呈下降趋势。阈值：LAG > 10000 或持续上升 10 分钟告警；> 100000 P0。

### 5.5 磁盘使用率（数据目录）

- **目的**：Kafka 数据目录写满会导致 Broker 停写。
- **命令或操作**：
  ```bash
  df -h /var/lib/kafka/data /var/lib/kafka/logs
  du -sh /var/lib/kafka/data/*
  ```
- **预期结果**：磁盘 < 80%；>80% 告警、>90% 立即清理/扩容（见 OPS-SRV-004）。

### 5.6 Broker 进程与端口

- **目的**：确认 JVM 进程与监听端口。
- **命令或操作**：
  ```bash
  ps -ef | grep '[k]afka'
  ss -tlnp | grep ':9092'
  ```
- **预期结果**：每个 Broker 1 个 JVM 进程，9092 监听正常。

### 5.7 日志级别与错误日志

- **目的**：发现 `NotLeaderForPartition`、`ReplicaNotAvailable` 刷屏。
- **命令或操作**：
  ```bash
  sudo tail -n 100 /var/log/kafka/server.log | grep -iE 'ERROR|WARN' | tail -20
  ```
- **预期结果**：无持续 ERROR；偶发 WARN 可记录。

### 5.8 Topic 数量与分区数异常

- **目的**：防止误建 Topic 泛滥、分区数爆炸。
- **命令或操作**：
  ```bash
  $KAFKA_HOME/bin/kafka-topics.sh --bootstrap-server localhost:9092 --list | wc -l
  $KAFKA_HOME/bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic <关键Topic> | grep -c 'Partition:'
  ```
- **预期结果**：Topic 数与基线偏差 < 20%；关键 Topic 分区数符合规划。

### 5.9 堆内存与 GC

- **目的**：JVM 频繁 Full GC 会导致副本落后。
- **命令或操作**：
  ```bash
  ps -ef | grep '[k]afka' | tr ' ' '\n' | grep -E '^-X'
  jstat -gc <PID> 1000 3
  ```
- **预期结果**：`-Xms` = `-Xmx`（如 4g）；Full GC 频率 < 1 次/10 分钟。

### 5.10 KRaft 模式 Controller 状态（KRaft 集群）

- **目的**：确认 Controller quorum 健康。
- **命令或操作**：
  ```bash
  $KAFKA_HOME/bin/kafka-broker-api-versions.sh --bootstrap-server localhost:9092 2>&1 | head
  grep -E 'process.roles|node.id' /etc/kafka/server.properties
  ```
- **预期结果**：Controller 角色进程在线；若为 ZooKeeper 模式则执行 `echo ruok | nc localhost 2181` 返回 `imok`。

### 5.11 消息积压清理前检查（仅积压处理时）

- **目的**：积压时确认生产速率与消费速率。
- **命令或操作**：
  ```bash
  $KAFKA_HOME/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group <组名> --offsets
  ```
- **预期结果**：记录 CURRENT-OFFSET 与 LOG-END-OFFSET 差值，制定扩容消费实例或重置位点方案。

### 5.12 巡检结论汇总

- **目的**：形成可追溯记录。
- **命令或操作**：按第 10 章模板填写，附 URP、LAG、磁盘三项关键数值。
- **预期结果**：记录已归档至值班日志，异常项已建工单。

## 6 验证方法

1. URP 与 Unavailable Partitions 均为空。
2. 关键 Consumer Group LAG < 1000 且下降。
3. 磁盘 < 80%，Broker 进程数 = 规划数。
4. `kafka-topics.sh --list` 正常返回，耗时 < 5s。

## 7 回滚 / 恢复方法

- **Broker 宕机**：`sudo systemctl start kafka`；等待 2 分钟后复查 URP/ISR；若仍 URP > 0，执行 `kafka-reassign-partitions.sh --bootstrap-server ... --verify`。
- **消费滞后**：先扩消费实例；若位点错误，`kafka-consumer-groups.sh --reset-offsets --to-earliest --execute`（**先备份当前 offset，窗口内双人复核**）。
- **磁盘满**：按 OPS-SRV-004 清理旧 segment（`log.retention.hours` 调整前先备份配置），或扩容后 `kafka-topics.sh --alter --config log.retention.ms=...`。
- **Topic 误改**：恢复前备份的 `--describe` 输出，用 `kafka-topics.sh --alter --config` 逐项回滚。

## 8 异常处理

| 现象 | 可能原因 | 处理 |
|---|---|---|
| URP > 0 持续 | Broker 宕机 / 磁盘慢 / 副本落后 | 重启 Broker；检查磁盘 I/O；`kafka-reassign-partitions.sh` |
| LAG 持续上升 | 消费端慢 / 实例不足 | 扩消费实例；查消费端日志；必要时暂停生产 |
| `NotLeaderForPartition` | Leader 选举频繁 | 查 Broker 负载与 GC；调大 `replication-lag-time-max.ms` |
| 磁盘 > 90% | retention 过长 / segment 未清理 | 缩短 `log.retention.hours`；清理旧数据（先备份） |
| Controller 选举反复 | 网络抖动 / 延迟高 | `ping` 互通测试；查 `server.log` 延迟指标 |

## 9 注意事项

- **巡检只读**：`--describe`/`--list` 不改数据；`--reset-offsets`、`--delete` 属高危操作，须窗口内双人复核。
- 生产 `replication.factor` ≥ 3，`min.insync.replicas` ≥ 2，`acks=all` 关键 Topic。
- Broker 堆建议 4–8g，`-Xms = -Xmx`；数据盘用 SSD/独立盘，避免与系统盘共用。
- KRaft 升级前确认 `kafka-storage.sh format` 已完成，勿重复 format。

## 10 执行记录模板

| 字段 | 内容 |
|---|---|
| 执行人 | |
| 时间 | YYYY-MM-DD HH:mm |
| 主机 / 集群 | 集群名 / Broker IP 列表 |
| 检查项（12 项） | 逐项：正常 / 异常（附数值） |
| URP / LAG / 磁盘 | 数值 |
| 结果 | 正常 / 异常已处理 / 异常待跟进 |
| 异常 | 现象与处理 |
| 审批 | 运维主管签字 |

## 11 相关 SOP 链接

- OPS-MID-008 中间件版本升级
- OPS-MID-004 RabbitMQ 日常巡检与队列积压处理
- OPS-MON-001 监控体系日常巡检
- OPS-SRV-004 磁盘空间不足处理
- OPS-DB-009 Redis 日常巡检
