# OPS-INC-004 故障定位通用方法 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-INC-004 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 故障时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 存放位置 | `ops/sops/10-INC故障处理与应急响应/` |

---

## 1 目的

提供一套从现象到根因的通用定位框架（自底向上 + 自顶向下结合），覆盖主机、网络、服务、数据库、容器五层，避免“重启碰运气”。目标：P1 定位 ≤30 分钟、P2 ≤1 小时。

## 2 适用范围

适用于生产环境所有故障：Rocky 9 / CentOS Stream 9 / Ubuntu 22.04、Windows Server 2019/2022、MySQL 8.0、Redis 7、Nginx、Docker、Kubernetes 1.29、Prometheus/Grafana。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 值班工程师（L1/L2） | 执行五层排查，记录证据 |
| 故障总指挥（IC） | 决定是否并行分工、是否升级 |
| DBA / 网络 / 开发 | 负责对应层深度定位 |

## 4 前置条件

- **账号/工具**：堡垒机 root/Administrator、Prometheus/Grafana、工单系统、`kubectl`、`docker`、`mysql`、`redis-cli`、`ss`/`netstat`、`journalctl`、`top`/`htop`。
- **备份**：定位阶段只读；任何写操作（kill、重启、删文件）前先备份或记录原状态。
- **变更单**：处置动作记入工单；P1/P2 事后补临时变更单。
- **窗口**：故障不受窗口限制；写操作前双人复核。

## 5 操作步骤

### 步骤 1：冻结现场（目的：证据不被覆盖）

- **操作**：先记录时间、告警、最近变更（`git log`/发布记录），再动任何服务。
- **命令（示例）**：

```bash
date '+%F %T %Z'; hostname; uptime
journalctl --since "30 minutes ago" -p err --no-pager | tail -50
```

- **预期结果**：证据包已保存。

### 步骤 2：五层自底向上检查（目的：先排硬件/系统）

1. **主机层**：CPU/内存/磁盘/负载。

```bash
df -h; free -m; uptime
# 阈值：磁盘 >80% 告警、>90% 处理；CPU/内存持续 >85% 5 分钟告警
smartctl -H /dev/sda 2>/dev/null || echo "无 smartctl"
```

2. **网络层**：连通性与端口。

```bash
ping -c 3 8.8.8.8; ping -c 3 <上游IP>
ss -tlnp | head -30; ss -s
curl -s -o /dev/null -w '%{http_code} %{time_total}s\n' http://127.0.0.1:80/
```

3. **服务层**：进程与 systemd。

```bash
systemctl --failed --no-pager
systemctl status nginx mysql redis --no-pager
ps aux --sort=-%cpu | head -10; ps aux --sort=-%mem | head -10
```

4. **数据库层**：MySQL/Redis。

```bash
mysql -uroot -p -e "SHOW GLOBAL STATUS LIKE 'Threads_connected'; SHOW PROCESSLIST;"
redis-cli INFO stats | grep -E 'keyspace_hits|keyspace_misses'; redis-cli INFO memory | grep used_memory_human
```

5. **容器层**：K8s/Docker。

```bash
kubectl get pods -A --field-selector=status.phase!=Running
kubectl get events --sort-by=.lastTimestamp | tail -20
docker ps --format '{{.Names}} {{.Status}}'; docker logs --tail 50 <容器>
```

- **预期结果**：五层中异常层已圈定。

### 步骤 3：时间线对齐（目的：找触发点）

- **操作**：将异常时间与最近变更、发布、流量峰值、定时任务对齐。
- **命令（示例）**：

```bash
# Rocky 9 / Ubuntu：最近变更与定时任务
journalctl --since "2 hours ago" --no-pager | grep -E 'Started|Stopped|error' | tail -30
crontab -l; systemctl list-timers --no-pager | head -20
```

- **预期结果**：疑似触发点（变更/发布/任务）明确。

### 步骤 4：二分隔离（目的：缩小范围）

- **操作**：单变量验证：停一个服务看症状是否消失；换一台主机/一个节点复现；用 `curl`/`mysql` 直连绕过中间层。
- **预期结果**：范围缩小到单个服务/主机/查询。

### 步骤 5：量化验证假设（目的：假设要有证据）

- **操作**：用 Grafana 看 CPU/内存/磁盘 IO/连接数曲线，确认假设与数据吻合（阈值：持续 >85% 5 分钟）。
- **预期结果**：假设有曲线或命令输出支撑。

### 步骤 6：最小修复验证（目的：先止血）

- **操作**：只做一个最小动作（kill 长事务、清磁盘、重启单服务），验证 5 分钟。
- **命令（示例）**：

```bash
# MySQL：杀长事务（先备份确认）
mysql -uroot -p -e "SHOW PROCESSLIST;"  # 记下 ID
mysql -uroot -p -e "KILL <ID>;"
# Nginx：配置校验后重载
nginx -t && systemctl reload nginx
```

- **预期结果**：症状消失或明显缓解。

### 步骤 7：根因确认（目的：止血不等于根因）

- **操作**：回答“为什么”三层：直接原因 → 触发原因 → 根本原因（如磁盘满是因为日志未轮转，而非“流量大”）。
- **预期结果**：根因写入工单，待复盘验证。

### 步骤 8：并行分工（目的：P1 加速）

- **操作**：IC 按层分工（主机/DB/网络/应用），每人 15 分钟汇报一次，汇合于故障群。
- **预期结果**：多线并进，定位时间减半。

### 步骤 9：记录定位路径（目的：沉淀方法）

- **操作**：把有效路径写入工单与 `OPS-INC-010` 知识库（现象 → 检查命令 → 根因）。
- **预期结果**：下次同类故障可复用。

## 6 验证方法

1. 恢复后观察 15 分钟：五层指标全部回落正常（磁盘 <80%、CPU/内存 <85%、成功率 >99%）。
2. 复现测试：重复触发条件（如重跑慢查询）不再出现故障。
3. 工单含完整证据链：每层检查命令输出已附。

## 7 回滚/恢复方法

误操作回滚：kill 错进程 → 重启服务；删错文件 → 从备份恢复（`OPS-BKP-002`、`OPS-DB-003`）；改配置 → 恢复备份并 `nginx -t` 后重载。

## 8 异常处理

- 五层全正常：怀疑上游（云厂商、DNS、CDN），联系供应商并查 `OPS-NET-007`。
- 证据被轮转覆盖：用 Prometheus 历史 + `journalctl --since` 补证。
- 定位 1 小时无进展：升级 L3 并引入开发/DBA。

## 9 注意事项

- 先只读、后写操作；危险操作前备份 + 双人复核。
- 禁止同时改多个变量，否则无法归因。
- 重启不是定位，重启后必须解释“为什么重启能好”。
- 定位过程全程记工单，口头结论无效。

## 10 执行记录模板

| 执行人 | 执行时间 | 主机/系统 | 工单号 | 排查层 | 关键证据 | 结果 | 异常 | 审批 |
|---|---|---|---|---|---|---|---|---|
|  | 2026-12-30 10:10 |  | INC-2026-XXX | 数据库层 | Threads_connected=452 | 已定位 |  | IC |

## 11 相关 SOP 链接

- OPS-INC-001 故障分级标准
- OPS-INC-002 故障受理与升级
- OPS-INC-005 故障复盘（RCA）
- OPS-SRV-004 磁盘空间不足处理
- OPS-DB-005 MySQL 慢查询排查与优化
- OPS-CLOUD-011 Kubernetes Pod 异常排查
