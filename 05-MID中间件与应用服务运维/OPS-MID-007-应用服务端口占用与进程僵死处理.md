# OPS-MID-007 应用服务端口占用与进程僵死处理 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-MID-007 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

规范应用服务端口占用与进程僵死（僵尸进程、D 状态、失联进程）的排查与处理流程，保障服务在异常后 30 分钟内恢复监听与响应。
通过标准化定位方法，避免误杀父进程导致服务雪崩，保障 MySQL 8.0、Redis 7、Docker/Kubernetes 1.29 等中间件端口可用。
本 SOP 适用于 Rocky 9 与 Ubuntu 22.04 上运行的应用服务（Java、Python、Go、Node.js）与中间件端口运维。

## 2 适用范围

- 适用系统：Rocky 9、Ubuntu 22.04，内核 4.18 及以上。
- 适用服务：应用服务端口（8080、8443、3000 等）、MySQL 3306、Redis 6379、Docker 2375、Kubernetes API 6443。
- 适用场景：服务启动报 `Address already in use`、端口 `LISTEN` 但连接超时、进程状态为 `Z`（僵尸）或 `D`（不可中断睡眠）、`systemctl restart` 后仍不监听。
- 不适用场景：防火墙策略变更（见网络 SOP）、内核参数调优、容器编排故障（见 Kubernetes SOP）、中间件版本升级（见 OPS-MID-008）。
- 处理范围：端口占用定位、进程树确认、僵尸进程回收、端口监听验证与服务健康检查。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行端口与进程排查、处理僵死进程、验证服务恢复并记录 |
| 运维主管 | 审核 P0 级端口占用事件，审批 `kill -9` 与重启操作 |
| 应用负责人 | 确认服务正常 PID 与启动参数，避免误杀业务进程 |
| DBA / 中间件负责人 | 确认 MySQL 3306、Redis 6379 等中间件端口归属 |

## 4 前置条件

- 已获得目标服务器 SSH 权限（root 或 sudo），并确认可执行 `ss`、`lsof`、`ps`、`kill` 等命令。
- 已明确异常端口号、服务名与预期 PID（如 `systemctl show -p MainPID <service>`）。
- 已准备工具：`ss -tlnp`、`lsof -i :<port>`、`ps -ef --forest`、`pstree -p`。
- 已确认服务日志路径（如 `/var/log/app/app.log`），便于核查启动失败原因。
- 已通知应用负责人当日处理窗口，避免与发布任务冲突；处理 P0 事件时应在 15 分钟内完成定位。
- 已确认系统负载正常：`uptime` 负载 ≤ CPU 核数 × 0.7，内存可用 ≥ 2 GB。

## 5 操作步骤

### 步骤 1：确认端口监听状态

- 操作：执行 `ss -tlnp | grep -E ':(8080|3306|6379|6443)\b'`。
- 预期结果：目标端口显示 `LISTEN` 且进程 PID 可见；若无 `LISTEN`，说明服务未启动或端口被其他进程占用，需继续排查。

### 步骤 2：定位端口占用进程

- 操作：执行 `lsof -i :<port> -n -P` 与 `sudo ss -tlnp 'sport = :<port>'`。
- 预期结果：唯一占用进程 PID 与服务名匹配；若出现 2 个以上 PID，记录全部 PID，确认主进程后再处理。

### 步骤 3：检查进程树与父进程

- 操作：执行 `ps -ef --forest | grep -A 5 -B 5 <PID>` 与 `pstree -p <PID>`。
- 预期结果：确认父进程 PID（PPID）与服务归属，僵尸进程状态为 `Z` 时父进程存活，正常进程状态为 `S` 或 `R`。

### 步骤 4：识别僵尸进程（Z 状态）

- 操作：执行 `ps aux | awk '$8 ~ /Z/ {print}'` 与 `ps -o pid,ppid,stat,cmd -p <僵尸PID>`。
- 预期结果：僵尸进程数量 ≤ 5 个为正常；若 > 10 个，记录其父进程 PID，优先处理父进程回收。

### 步骤 5：识别 D 状态进程

- 操作：执行 `ps aux | awk '$8 ~ /D/ {print}'` 并查看 `cat /proc/<PID>/stack`。
- 预期结果：D 状态进程数量为 0；若存在，记录磁盘/网络等待原因，等待 60 秒后复查是否转为 S 状态。

### 步骤 6：优雅终止占用进程

- 操作：先执行 `kill -TERM <PID>`，等待 10 秒后执行 `ss -tlnp | grep :<port>` 确认端口释放。
- 预期结果：10 秒内端口释放，进程状态消失；若仍占用，执行 `kill -KILL <PID>` 并在 5 秒内确认释放。

### 步骤 7：回收僵尸进程的父进程

- 操作：对僵尸父进程执行 `kill -TERM <PPID>`，等待 15 秒后执行 `ps aux | awk '$8 ~ /Z/'` 复查。
- 预期结果：僵尸进程数量降至 0，父进程状态恢复为 `S`；若父进程为 `systemd`（PID 1），执行 `systemctl restart <service>` 强制回收。

### 步骤 8：重新启动服务并验证监听

- 操作：执行 `systemctl restart <service>` 后 30 秒内执行 `ss -tlnp | grep :<port>` 与 `curl -s -o /dev/null -w "%{http_code}" http://localhost:<port>/health`。
- 预期结果：端口恢复 `LISTEN`，健康检查返回 `200`，启动日志无 `Address already in use` 错误。

### 步骤 9：验证中间件端口连通性

- 操作：执行 `mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT 1"` 与 `redis-cli -p 6379 PING`。
- 预期结果：MySQL 返回 `1`，Redis 返回 `PONG`，响应时间 ≤ 100 ms，确认中间件端口正常。

### 步骤 10：记录处理结果并复盘

- 操作：将端口、PID、处理动作与恢复时间填入第 10 节执行记录模板，P0 事件在 30 分钟内完成记录。
- 预期结果：记录包含占用 PID、僵尸数量、处理命令与恢复验证结果，归档至故障工单。

## 6 验证方法

- 重新执行 `ss -tlnp`，确认目标端口仅有 1 个 `LISTEN` 进程且 PID 与服务一致。
- 执行 `ps aux | awk '$8 ~ /Z/'`，确认僵尸进程数量为 0。
- 执行健康检查 `curl -s http://localhost:<port>/health`，确认返回 `200` 且响应时间 ≤ 500 ms。
- 在 Grafana 中查看端口与进程指标，确认处理后 30 分钟内无重复占用峰值。

## 7 回滚/恢复方法

- 若误杀业务进程：执行 `systemctl start <service>` 重新启动，并从日志确认启动成功（`Active: active (running)`）。
- 若误杀父进程导致子进程孤儿：执行 `systemctl restart <service>` 重建进程树，确认子进程 PPID 恢复正常。
- 若端口仍被占用：执行 `fuser -k <port>/tcp` 强制释放后重新启动服务，并检查 `systemd` 服务文件 `ExecStart` 参数。
- 若服务启动失败：查看 `journalctl -u <service> --since "10 minutes ago"`，按日志修复后重新启动。

## 8 异常处理

| 异常现象 | 处理方法 |
|---|---|
| 端口占用进程未知 | 执行 `lsof -i :<port> -n -P` 确认归属，必要时查应用负责人 |
| 僵尸进程 >20 个 | 立即处理父进程，`kill -TERM <PPID>` 后 15 秒复查 |
| D 状态进程不释放 | 等待磁盘/IO 恢复 60 秒，仍不释放则重启服务 |
| kill -9 后端口仍占用 | 执行 `fuser -k <port>/tcp`，检查 TIME_WAIT 并调大 `net.ipv4.tcp_fin_timeout` |
| 重启后仍不监听 | 查看 `journalctl -u <service>`，按日志修复配置后重试 |

## 9 注意事项

- 必须先确认 PID 归属再执行 `kill`，禁止直接 `kill -9` 父进程，避免子进程雪崩。
- 优雅终止优先用 `kill -TERM`，等待 10 秒后再用 `kill -KILL`，减少数据丢失风险。
- 处理 MySQL 3306、Redis 6379 时需先通知 DBA，避免误杀导致主从中断。
- 僵尸进程本身不占资源，关键是回收父进程，禁止只杀僵尸 PID。
- 所有 `kill` 操作均需记录 PID、命令与时间，便于复盘与审计。

## 10 执行记录模板

| 处理时间 | 目标端口 | 占用 PID | 僵尸数量 | 处理动作 | 恢复结果 | 执行人 |
|---|---|---|---|---|---|---|
| 2026-12-30 |  |  |  |  |  |  |
|  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- [OPS-MID-006 应用日志集中查看与异常定位](OPS-MID-006-应用日志集中查看与异常定位.md)
- [OPS-MID-005 Elasticsearch日常巡检与磁盘满处理](OPS-MID-005-Elasticsearch日常巡检与磁盘满处理.md)
- [OPS-MID-008 中间件版本升级](OPS-MID-008-中间件版本升级.md)
- [DB-014 MySQL 主从切换与故障恢复](../04-DB数据库运维/DB-014-MySQL主从切换与故障恢复.md)
