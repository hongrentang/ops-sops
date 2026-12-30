# OPS-MID-004 RabbitMQ 日常巡检与队列积压处理

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-MID-004 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 每日 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | RabbitMQ 3.12+（Erlang 26+）、Rocky Linux 9 / Ubuntu 22.04、Management 插件 |

## 1 目的

每日巡检 RabbitMQ 节点健康、队列积压（Ready/Unacked）、连接与 Channel 数、磁盘告警（disk free）、内存水位与集群成员，量化阈值告警，及时处理队列积压与节点掉线，保障消息投递与消费时效。

## 2 适用范围

适用于生产 RabbitMQ 单机与集群（≥3 节点）的日常巡检与队列积压、磁盘告警、节点恢复；不适用于 RabbitMQ 升级（见 OPS-MID-008）与 vhost/权限新增（按需变更走 OPS-REL-001）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 执行人（运维工程师） | 执行巡检、处理积压、记录指标 |
| 审核人（运维主管） | 复核磁盘/内存告警、批准队列清理与 purge |
| 开发负责人 | 消费滞后时确认消费端代码与 ack 策略 |

## 4 前置条件

- 账号：`rabbitmq` 用户 + sudo；Management API 账号（`guest` 仅本机，生产用专属只读账号）。
- 工具：`rabbitmqctl`、`rabbitmq-diagnostics`、`curl`（Management API）、`df`。
- 备份：巡检只读；`purge` 队列前先 `rabbitmqctl list_queues name messages` 记录并导出队列定义。
- 变更单：节点重启、队列 purge、vhost 变更须走 OPS-REL-001；窗口外仅只读巡检。
- 基线：确认关键队列名、正常 Ready 阈值、磁盘告警阈值（默认 `disk_free_limit.absolute` 50MB）。

## 5 操作步骤

巡检类共 **11 个检查项**，逐项记录实际值与阈值判定。

### 5.1 节点存活与集群成员

- **目的**：确认全部节点在线且为集群成员。
- **命令或操作**：
  ```bash
  sudo rabbitmqctl cluster_status
  sudo rabbitmqctl ping
  ```
- **预期结果**：`Cluster status` 中所有节点 `running`；`ping` 返回 `pong`。阈值：任一节点 `stopped` 立即告警。

### 5.2 队列积压（Ready / Unacked）

- **目的**：发现消费滞后队列。
- **命令或操作**：
  ```bash
  sudo rabbitmqctl list_queues name messages_ready messages_unacknowledged messages consumers state --formatter table
  ```
- **预期结果**：关键队列 `messages_ready` < 1000，`consumers` > 0。阈值：Ready > 10000 或 Unacked > 5000 告警；持续上升 10 分钟 P0。

### 5.3 连接与 Channel 数

- **目的**：发现连接泄漏与 Channel 爆炸。
- **命令或操作**：
  ```bash
  sudo rabbitmqctl list_connections name state channels pid --formatter table
  sudo rabbitmqctl list_channels connection_name consumer_count unacknowledged --formatter table
  ```
- **预期结果**：连接数与基线偏差 < 50%；单连接 Channel < 100。阈值：连接 > 1000 告警。

### 5.4 磁盘告警状态

- **目的**：磁盘告警会阻断持久化消息写入。
- **命令或操作**：
  ```bash
  sudo rabbitmqctl list_disk_alarm
  df -h /var/lib/rabbitmq /var/log/rabbitmq
  ```
- **预期结果**：`disk_free_limit` 未触发（`false`）；磁盘 < 80%（>80% 告警、>90% 立即处理）。

### 5.5 内存水位

- **目的**：内存水位过高触发 flow control，生产变慢。
- **命令或操作**：
  ```bash
  sudo rabbitmqctl status | grep -iE 'memory|total.*memory'
  sudo rabbitmqctl list_nodes --formatter table
  ```
- **预期结果**：内存使用率 < 70%；`memory_high_watermark` 未触发。阈值：> 85% 持续 5 分钟告警。

### 5.6 进程状态与端口

- **目的**：确认 beam.smp 进程与 5672/15672 监听。
- **命令或操作**：
  ```bash
  ps aux | grep '[b]eam.smp'
  ss -tlnp | grep -E ':5672|:15672|:4369'
  ```
- **预期结果**：每个节点 1 个 beam 进程；5672（AMQP）、15672（Management）监听。

### 5.7 Management API 可用性

- **目的**：确认管理界面与 API 正常。
- **命令或操作**：
  ```bash
  curl -s -u guest:guest http://127.0.0.1:15672/api/overview | head -c 200
  ```
- **预期结果**：返回 JSON，含 `rabbitmq_version`、`message_stats`。生产用专属账号替换 guest。

### 5.8 错误日志

- **目的**：发现 `connection_closed`、`handshake` 刷屏。
- **命令或操作**：
  ```bash
  sudo tail -n 100 /var/log/rabbitmq/rabbit@$(hostname).log | grep -iE 'error|warning' | tail -20
  ```
- **预期结果**：无持续 ERROR；偶发连接关闭可记录。

### 5.9 队列定义完整性（durable / quorum）

- **目的**：确认关键队列为 durable / quorum queue，避免重启丢消息。
- **命令或操作**：
  ```bash
  sudo rabbitmqctl list_queues name durable type --formatter table | grep -E 'quorum|classic'
  ```
- **预期结果**：关键业务队列 `durable=true`，重要队列为 `quorum` 类型。

### 5.10 积压处理（仅积压时）

- **目的**：积压时先扩消费、再考虑 purge。
- **命令或操作**：
  ```bash
  # 先扩消费实例；确认无消费者时再 purge（高危，窗口内双人复核）
  sudo rabbitmqctl purge_queue <队列名>
  ```
- **预期结果**：purge 后 `messages_ready` = 0；业务负责人确认无在途消息。

### 5.11 巡检结论汇总

- **目的**：形成可追溯记录。
- **命令或操作**：按第 10 章模板填写，附 Ready 最大值、磁盘、内存三项关键数值。
- **预期结果**：记录已归档，异常项已建工单。

## 6 验证方法

1. `cluster_status` 全部节点 `running`，`ping` 返回 `pong`。
2. 关键队列 Ready < 1000、Unacked < 1000。
3. 磁盘 < 80%，`list_disk_alarm` 未触发。
4. Management API 返回 200，`ss` 确认 5672/15672 监听。

## 7 回滚 / 恢复方法

- **节点掉线**：`sudo systemctl start rabbitmq-server`；等待 2 分钟后 `cluster_status` 复核；若仍 `stopped`，`sudo rabbitmqctl stop_app; sudo rabbitmqctl reset; sudo rabbitmqctl join_cluster <种子节点>; sudo rabbitmqctl start_app`（**先备份 `/var/lib/rabbitmq/mnesia`**）。
- **磁盘告警**：按 OPS-SRV-004 清理日志；或调大 `disk_free_limit.absolute`（改 `/etc/rabbitmq/rabbitmq.conf` 后重启，窗口内）。
- **误 purge**：无法直接恢复，须从生产端重投或备份队列导出恢复（purge 前导出 `rabbitmqctl export` 或用 `rabbitmqadmin` 备份）。
- **内存水位**：调大 `total_memory_available_override` 或扩机器内存，重启后复核。

## 8 异常处理

| 现象 | 可能原因 | 处理 |
|---|---|---|
| Ready 持续上升 | 消费端宕机 / ack 未确认 | 扩消费实例；查消费端日志；`list_channels` 看 unacked |
| 磁盘告警触发 | 磁盘满 / 阈值过小 | 清理日志与旧队列；调大 `disk_free_limit.absolute` |
| 节点 `stopped` | 进程被杀 / Erlang cookie 不一致 | 重启服务；核对 `.erlang.cookie` 权限 400 |
| 连接数暴涨 | 客户端未复用连接 | 通知开发改连接池；临时调大 `heartbeat` |
| Management 15672 不通 | 插件未启用 | `sudo rabbitmq-plugins enable rabbitmq_management` |

## 9 注意事项

- **purge_queue 不可逆**：执行前必须导出队列消息并经业务确认。
- 生产禁止用 `guest` 远程登录（默认仅 localhost），创建专属账号并限制 vhost。
- 关键队列建议用 quorum queue（替代镜像队列），`durable=true`。
- Erlang cookie 文件 `/var/lib/rabbitmq/.erlang.cookie` 权限必须 `400`，属主 `rabbitmq`。
- 升级 Erlang/RabbitMQ 前先备份 mnesia 目录，见 OPS-MID-008。

## 10 执行记录模板

| 字段 | 内容 |
|---|---|
| 执行人 | |
| 时间 | YYYY-MM-DD HH:mm |
| 主机 / 集群 | 节点名 / IP 列表 |
| 检查项（11 项） | 逐项：正常 / 异常（附数值） |
| Ready 最大值 / 磁盘 / 内存 | 数值 |
| 结果 | 正常 / 异常已处理 / 异常待跟进 |
| 异常 | 现象与处理 |
| 审批 | 运维主管签字 |

## 11 相关 SOP 链接

- OPS-MID-003 Kafka 日常巡检与故障处理
- OPS-MID-008 中间件版本升级
- OPS-MID-006 应用日志集中查看与异常定位
- OPS-SRV-004 磁盘空间不足处理
- OPS-MON-001 监控体系日常巡检
