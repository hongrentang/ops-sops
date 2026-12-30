# OPS-SRV-016 服务器性能基线采集与分析 SOP

| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-SRV-016 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 每季度 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

建立服务器性能基线并定期采集分析，识别 CPU、内存、磁盘 I/O 与网络瓶颈，为扩容、调优与容量规划提供量化依据。
本 SOP 适用于 Rocky Linux 9 与 Ubuntu 22.04 生产主机，目标是使基线数据完整率达到 100%，并在季度报告中给出明确的扩容或调优建议。

## 2 适用范围

- 承载 MySQL 8.0、Redis 7、Docker、Kubernetes 1.29 的所有生产服务器。
- 采集指标包括 CPU、内存、磁盘、网络、进程与应用层（MySQL/Redis）关键指标。
- 测试与开发环境可按周采集，但不强制出具季度基线报告。
- 采集窗口为业务相对平稳时段（建议凌晨 02:00–04:00），避免高峰数据失真。

## 3 角色与职责

| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 执行采集、整理数据并编制基线分析报告 |
| 运维主管 | 审核基线阈值与扩容建议，批准调优计划 |
| 应用/DB 负责人 | 结合业务数据解释 MySQL/Redis 指标异常 |

## 4 前置条件

- Prometheus、Grafana、Node Exporter 已部署且采集正常，目标状态为 UP。
- 已安装 sysstat、iostat、vmstat、sar 工具（`dnf install -y sysstat` 或 `sudo apt install -y sysstat`）。
- 已确定采集周期（默认 7 天，采样间隔 ≤ 60 秒），并准备基线模板与历史数据。
- 已确认业务平稳窗口与采集期间禁止大版本变更的要求。

## 5 操作步骤

以下步骤按顺序执行，每步完成后核对预期结果再进入下一步。

### 5.1 确认监控与采集工具就绪

**操作/命令：** `systemctl status prometheus node_exporter`；`curl -s http://127.0.0.1:9100/metrics | head -5`；`which sar iostat vmstat`。
**预期结果：** 两个服务均为 active，metrics 输出正常，三个工具路径均存在。

### 5.2 采集 CPU 与负载基线

**操作/命令：** `sar -u 1 5`；`vmstat 1 5`；`uptime`；`top -bn1 | head -15`。
**预期结果：** 采样 5 次，`%user + %system` 平均 ≤ 80%，1 分钟负载 ≤ CPU 核数，`wa`（I/O 等待）≤ 10%。

### 5.3 采集内存与 Swap 基线

**操作/命令：** `free -h`；`sar -r 1 5`；`cat /proc/meminfo | grep -E 'MemAvailable|SwapTotal|SwapFree'`。
**预期结果：** MemAvailable ≥ 总内存的 20%，Swap 使用率 ≤ 10%，无频繁 OOM 日志（`dmesg | grep -i oom` 为空）。

### 5.4 采集磁盘容量与 I/O 基线

**操作/命令：** `df -h`；`iostat -x 1 5`；`lsblk -o NAME,SIZE,TYPE,MOUNTPOINT`。
**预期结果：** 根分区使用率 ≤ 80%、数据分区 ≤ 85%，`%util` 平均 ≤ 70%，`await` ≤ 20 ms。

### 5.5 采集网络基线

**操作/命令：** `sar -n DEV 1 5`；`ss -s`；`ip -s link show`；`netstat -i`（如可用）。
**预期结果：** 网卡丢包率 ≤ 0.1%，TCP ESTABLISHED 连接数波动 ≤ 20%，`tx dropped` 与 `rx dropped` 为 0。

### 5.6 采集 MySQL 8.0 与 Redis 7 应用指标

**操作/命令：** MySQL：`mysql -e "SHOW GLOBAL STATUS LIKE 'Threads_connected'; SHOW GLOBAL STATUS LIKE 'Slow_queries';"`；Redis：`redis-cli info stats` 与 `redis-cli info memory`。
**预期结果：** MySQL 连接数 ≤ 最大连接数的 80%，慢查询占比 ≤ 1%，Redis 内存使用率 ≤ 80%、命中率 ≥ 95%。

### 5.7 从 Prometheus 导出 7 天历史数据

**操作/命令：** 在 Grafana 面板导出 CPU、内存、磁盘、网络曲线 CSV；或用 PromQL 查询 `avg_over_time(node_cpu_seconds_total[7d])` 与 `node_memory_MemAvailable_bytes`。
**预期结果：** 导出数据覆盖完整 7 天（缺失点 ≤ 1%），时间戳连续无断档。

### 5.8 计算基线均值、峰值与 P95

**操作/命令：** 使用表格/脚本计算 CPU、内存、磁盘 I/O、网络的均值、峰值与 P95；记录公式与时间范围。
**预期结果：** P95 CPU ≤ 80%、P95 内存 ≤ 85%、磁盘 %util P95 ≤ 70%，指标口径与上季度一致。

### 5.9 对比上季度基线并定位异常

**操作/命令：** 将本期 P95 与上期对比，差异 > 15% 的指标标记为异常；`journalctl -p err --since "7 days ago"` 交叉验证。
**预期结果：** 异常指标有明确业务或变更关联原因，报告列出 Top 3 瓶颈。

### 5.10 出具报告并给出扩容/调优建议

**操作/命令：** 编制《服务器性能基线报告》：含基线表、趋势图、瓶颈分析与建议（扩容/调优/观察），归档至 `/var/log/ops/baseline/`。
**预期结果：** 报告经运维主管审核签字，扩容建议包含预计可支撑业务量与执行时间（≤ 30 天跟进）。

## 6 验证方法

- 采集数据完整率 100%，Grafana 与导出 CSV 时间范围一致。
- P95、均值计算经复核无误，异常指标均有原因说明。
- 报告建议可量化：如“CPU P95 达 85%，建议 30 天内扩容至 8 核”。

## 7 回滚/恢复方法

- 采集工具误配置导致服务异常时，`systemctl restart node_exporter` 并恢复 `prometheus.yml` 备份。
- 误采集高峰数据导致基线失真时，延长采集至 14 天重算 P95，并标注采集窗口。
- 调优参数回退：恢复 `/etc/sysctl.conf` 备份并 `sysctl --system`，观察 24 小时。

## 8 异常处理

- CPU P95 > 85%：先查 Top 进程与 MySQL 慢查询，必要时扩容或优化 SQL。
- 磁盘 %util > 80%：检查 I/O 峰值时段，评估 SSD 升级或分区分散写入。
- Redis 命中率 < 95%：检查过期策略与缓存预热，必要时扩容内存或调整 maxmemory。

## 9 注意事项

- 基线采集期间禁止重启、升级内核与大批量数据导入，以免污染数据。
- 指标口径（均值/P95/采样间隔）每季度保持一致，变更时在报告中注明。
- 基线报告仅作容量决策依据，扩容前仍需结合业务增长预测。

## 10 执行记录模板

| 季度 | 主机/IP | 执行人 | 采集周期 | CPU P95 | 内存 P95 | 磁盘 %util P95 | 结论 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026 Q4 | 示例：10.0.0.11 | 张三 | 2026-12-23 至 2026-12-30 | 62% | 71% | 45% | 正常 |

## 11 相关 SOP 链接

- [OPS-SRV-013 内核升级 SOP](OPS-SRV-013-内核升级.md)
- [OPS-SRV-014 服务器上线初始化加固 SOP](OPS-SRV-014-服务器上线初始化加固.md)
- [OPS-SRV-015 服务器下线 SOP](OPS-SRV-015-服务器下线.md)
