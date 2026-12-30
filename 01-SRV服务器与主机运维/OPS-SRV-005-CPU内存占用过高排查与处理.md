# OPS-SRV-005 CPU/内存占用过高排查与处理 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SRV-005 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

当服务器 CPU 或内存占用持续过高、负载异常或出现 OOM 时，按本 SOP 快速定位占用进程，采取限流、重启或扩容措施，保障业务可用性。目标为 15 分钟内定位、30 分钟内使 CPU 利用率降至 80% 以下、可用内存恢复至 20% 以上。

## 2 适用范围

- 适用于 Rocky Linux 9 与 Ubuntu 22.04 物理机与虚拟机。
- 适用于 CPU 利用率 ≥ 85% 持续 5 分钟、内存可用比例 ≤ 15% 或出现 OOM Killer 的场景。
- 涉及 MySQL 8.0、Redis 7、Docker/Kubernetes 1.29 宿主机进程的排查。
- 不适用于应用层慢查询与代码优化，相关问题转交开发与 DBA。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行排查、记录数据、执行降级与重启操作 |
| 运维主管 | 审批 P0 处置、确认扩容与发布窗口 |
| DBA / 开发 | 确认 MySQL、Redis、应用进程是否可重启 |
| 值班人员 | 触发告警、通报影响范围、跟进恢复 |

## 4 前置条件

- 已获得 root 或 sudo 权限，可执行 `top`、`free`、`ps`、`systemctl`。
- 已确认 Prometheus/Grafana 告警面板可访问，记录告警时间与主机名。
- 已备份关键进程 PID 与启动命令，避免误杀业务进程。
- 准备好替代方案：备用节点、扩容资源或最近一次可用快照。

## 5 操作步骤

### 步骤 1：确认告警与基线
- 操作：查看 Prometheus/Grafana 告警，记录主机、时间、CPU 与内存曲线；执行 `uptime` 查看 load average。
- 预期结果：load1 应低于 CPU 核数 × 1.5；若 load1 ≥ 核数 × 2，判定为严重过载。

### 步骤 2：查看整体 CPU 与内存

- 操作：执行 `top -bn1 | head -20` 与 `free -h`，观察 `%Cpu` 与 `available` 列。
- 预期结果：正常时 CPU idle ≥ 20%，内存 available ≥ 20%；异常时记录 us、sy、wa 占比，wa ≥ 20% 提示 I/O 瓶颈。

### 步骤 3：定位 CPU 占用 Top 进程

- 操作：执行 `ps aux --sort=-%cpu | head -10`，并用 `top -o %CPU` 动态观察 30 秒。
- 预期结果：单个进程 CPU ≥ 80% 持续 2 分钟即为首要嫌疑进程，记录 PID 与启动命令。

### 步骤 4：定位内存占用 Top 进程

- 操作：执行 `ps aux --sort=-%mem | head -10` 与 `smem -P -k`（如已安装）。
- 预期结果：单个进程 RSS ≥ 总内存 30% 或 Swap 使用率 ≥ 50% 时，判定内存泄漏或配置过大。

### 步骤 5：区分用户态、系统态与 I/O 等待

- 操作：执行 `vmstat 1 5` 与 `iostat -x 1 3`，观察 si、so、wa 与 await。
- 预期结果：si/so 频繁不为 0 表示 Swap 抖动；await ≥ 20ms 表示磁盘瓶颈，需先处理存储。

### 步骤 6：检查容器与 Pod 资源占用

- 操作：执行 `docker stats --no-stream` 与 `kubectl top pods -A --sort-by=cpu`（如适用）。
- 预期结果：单个容器 CPU ≥ 80% 或内存 ≥ 限额 90% 时，记录容器/Pod 名称并优先限流。

### 步骤 7：检查僵尸与线程数异常

- 操作：执行 `ps -eo stat,pid,ppid,cmd | grep '^Z'` 与 `ps -eLf | awk '{print $2}' | sort | uniq -c | sort -nr | head`。
- 预期结果：僵尸进程 > 10 个或单进程线程 > 500 个时，记录父进程 PID 并联系应用负责人。

### 步骤 8：执行降级处置

- 操作：对嫌疑进程执行 `nice -n 10` 调低优先级，或 `systemctl restart <服务名>`；MySQL 优先执行 `SHOW PROCESSLIST;` 杀慢查询，Redis 执行 `INFO memory`。
- 预期结果：5 分钟内 CPU 降至 80% 以下、内存 available 恢复至 20% 以上。

### 步骤 9：必要时重启或扩容

- 操作：若仍 OOM，执行 `journalctl -k | grep -i oom` 确认后重启服务；扩容时将内存调至原值 × 1.5 并重启。
- 预期结果：重启后 3 分钟内无新 OOM 记录，业务健康检查返回 200。

## 6 验证方法

- 执行 `top -bn1` 与 `free -h`，CPU idle ≥ 20%、available ≥ 20%。
- 执行 `systemctl status <服务名>`，状态为 active（running）。
- 在 Grafana 中观察 10 分钟曲线，CPU 与内存均回落至阈值内。
- 执行业务健康检查接口或 `curl -I http://127.0.0.1:8080/health`，返回 200。
- 检查 `dmesg | tail -20` 无新 OOM 记录。

## 7 回滚/恢复方法

- 若误杀进程，执行 `systemctl start <服务名>` 或按原启动命令重新拉起。
- 若调小 nice 或限额导致性能下降，执行 `renice -n 0 -p <PID>` 恢复优先级。
- 若扩容配置回退，恢复原 `innodb_buffer_pool_size` 或 Redis `maxmemory` 后重启服务。
- 回滚后重新执行第 6 节验证，确认 10 分钟无复发。

## 8 异常处理

- CPU 100% 但无 Top 进程：检查内核线程，执行 `ps aux --sort=-%cpu | head` 含 `kworker` 时重启主机。
- 内存已满但无大进程：执行 `cat /proc/meminfo | grep -E 'Slab|PageTables'`，Slab ≥ 2GB 时联系内核与运维主管。
- 重启后立即复发：保留 `journalctl -b` 日志，升级为 P0 故障并扩容 50%。
- 业务不可降级：立即切换至备用节点，执行流量回切后继续排查。

## 9 注意事项

- 禁止直接 `kill -9` MySQL 与 Redis 主进程，优先用 `systemctl` 或客户端命令。
- 处置前截图或记录 Grafana 曲线，处置后保留 30 分钟观察期。
- 异常时先保业务、后追根因；根因未明时不得关闭告警。
- 所有操作需在执行记录中写明 PID、命令与前后数值。

## 10 执行记录模板

| 日期 | 主机 | 告警指标 | Top 进程 PID | 处置命令 | 处置后 CPU/内存 | 执行人 | 审核人 |
|---|---|---|---|---|---|---|---|
| 2026-12-30 | srv-01 | CPU 92% / 内存 8% | 12345 | systemctl restart mysqld | 45% / 55% | 张三 | 李四 |
|  |  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- OPS-SRV-006 Linux 系统服务启停、重启与自启动配置
- OPS-SRV-007 系统时间、时区与 NTP 同步配置
- OPS-SRV-008 SSH 密钥登录与免密登录
- OPS-DB-001 MySQL 8.0 日常巡检与慢查询处理
- OPS-BKP-001 备份与灾备恢复
