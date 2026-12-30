# OPS-AUTO-004 自动化巡检脚本 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-AUTO-004 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每日 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 存放路径 | `11-AUTO自动化与脚本运维/OPS-AUTO-004-自动化巡检脚本SOP.md` |

---

## 1 目的

用自动化脚本每日巡检 Linux 主机（Rocky 9 / Ubuntu 22.04）、MySQL 8.0、Redis 7、Nginx、Docker/Kubernetes 1.29 的健康状态，按量化阈值生成报告并告警，替代人工逐台登录，降低漏检与误判。

## 2 适用范围

适用于生产服务器日常巡检：主机、数据库、中间件、容器、日志、端口、进程、磁盘、时间同步、证书等共 12 个检查项；报告输出文本/HTML 并推送至值班群或邮件。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 编制人（运维工程师） | 编写/维护巡检脚本与阈值 |
| 审核人（运维主管） | 评审阈值与告警分级，批准上线 |
| 执行人 | 每日 08:00 执行并确认报告 |
| 值班工程师 | 响应告警并处理 >90% 磁盘、服务 DOWN 等严重项 |

## 4 前置条件

- **账号**：`ops` 运维账号（只读巡检，不改数据）；MySQL 只读账号 `readonly`、Redis 只读账号。
- **工具**：Bash 5.x 或 Python 3.11、`ssh` 免密、`mysql` 客户端 8.0、`redis-cli` 7、`docker`、`kubectl` 1.29、`curl`、`jq`。
- **备份**：巡检脚本只读，不涉及数据备份；但脚本本身修改前备份。
- **变更单**：新增/修改检查项走 OPS-REL-001。
- **窗口**：每日 08:00 自动执行（systemd timer），不占用维护窗口；阈值调整需审批。

## 5 操作步骤

### 步骤 1：确定检查项与阈值

- **目的**：量化判定，避免主观。
- **操作**：检查项与阈值表如下（共 12 项）：

| # | 检查项 | 阈值（告警 / 严重） | 采集命令示例 |
|---|---|---|---|
| 1 | 磁盘使用率 | >80% / >90% | `df -P` |
| 2 | 内存使用率 | 持续 >85% 5 分钟 / >95% | `free -m` |
| 3 | CPU 负载（1 分钟） | > CPU 核数×0.8 / > 核数×1.5 | `uptime` / `top -bn1` |
| 4 | Swap 使用率 | >50% / >80% | `free -m` |
| 5 | 关键服务状态 | 非 `active` | `systemctl is-active nginx/mysql/redis` |
| 6 | 端口监听 | 80/3306/6379/6443 未监听 | `ss -tlnp` |
| 7 | 进程僵死/异常 | 僵尸进程 >0 / 关键进程缺失 | `ps aux \| grep defunct` |
| 8 | 系统时间同步 | 偏差 >5 秒 / NTP 未同步 | `chronyc tracking` / `timedatectl` |
| 9 | 日志错误 | ERROR/CRITICAL >10 条/小时 | `journalctl --since` |
| 10 | MySQL 连接/慢查询 | 连接 >80% max_connections / 慢查询 >20/min | `SHOW GLOBAL STATUS` |
| 11 | Redis 内存/连接 | 内存 >80% maxmemory / 连接 >500 | `redis-cli INFO memory` |
| 12 | Docker/K8s Pod 状态 | 容器非 running / Pod 非 Running | `docker ps` / `kubectl get pods` |

- **预期结果**：阈值表已评审并写入脚本常量。

### 步骤 2：编写巡检脚本骨架

- **目的**：统一日志、退出码、报告格式。
- **操作**：

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
export PATH=/usr/local/sbin:/usr/local/bin:/usr/bin:/bin
REPORT="/var/log/ops/inspect/$(hostname)-$(date +%F).txt"
mkdir -p "$(dirname "$REPORT")"
exec 9>"/var/lock/ops-inspect.lock"; flock -n 9 || exit 3
log() { printf '[%s] %s\n' "$(date '+%F %T')" "$*" | tee -a "$REPORT"; }
```

- **预期结果**：报告路径含主机名与日期，防并发重入。

### 步骤 3：采集主机指标（磁盘/内存/CPU/Swap）

- **目的**：量化主机资源。
- **操作**：

```bash
df -P -x tmpfs -x devtmpfs | awk 'NR>1 {gsub(/%/,"",$5); if($5>=90) print "CRITICAL 磁盘 "$6" 使用率 "$5"%"; else if($5>=80) print "WARNING 磁盘 "$6" 使用率 "$5"%"}'
free -m | awk '/Mem:/ {printf "内存使用率 %.1f%%\n", $3/$2*100}'
uptime  # load average 与核数对比
```

- **预期结果**：磁盘 ≥90% 记 CRITICAL，≥80% 记 WARNING；内存持续 >85% 5 分钟记 WARNING。

### 步骤 4：采集服务、端口与进程

- **目的**：确认关键服务存活。
- **操作**：

```bash
for svc in nginx mysqld redis-server docker kubelet; do
  systemctl is-active --quiet "$svc" || log "CRITICAL 服务 $svc 非 active"
done
ss -tlnp | grep -E ':(80|3306|6379|6443) ' || log "WARNING 端口未监听"
ps aux | awk '$8 ~ /Z/ {print "僵尸进程: "$0}'
```

- **预期结果**：服务非 active、端口缺失、僵尸进程均记入报告。

### 步骤 5：采集时间同步与日志错误

- **目的**：防止时钟漂移与日志堆积。
- **操作**：

```bash
timedatectl | grep -E 'Synchronized|NTPSynchronized'
chronyc tracking | grep -E 'System time|Stratum'
journalctl --since "1 hour ago" -p err --no-pager | wc -l   # >10 记 WARNING
```

- **预期结果**：NTP 未同步或偏差 >5 秒记 WARNING；1 小时 ERROR >10 记 WARNING。

### 步骤 6：采集 MySQL 指标

- **目的**：数据库连接与慢查询监控。
- **操作**：

```bash
mysql -uroot -p"$MYSQL_PWD" -N -e "
SELECT 'Threads_connected', @@max_connections, Threads_connected;
SHOW GLOBAL STATUS LIKE 'Slow_queries';"
# 连接 > max_connections*0.8 记 WARNING, 慢查询 >20/min 记 WARNING
```

- **预期结果**：连接数与慢查询写入报告；密码用环境变量，不硬编码。

### 步骤 7：采集 Redis 与 Nginx 指标

- **目的**：中间件健康确认。
- **操作**：

```bash
redis-cli -a "$REDIS_PWD" INFO memory | grep -E 'used_memory|maxmemory'
redis-cli -a "$REDIS_PWD" INFO clients | grep connected_clients
curl -s -o /dev/null -w "Nginx HTTP %{http_code}\n" http://127.0.0.1/
nginx -t 2>&1 | tail -1
```

- **预期结果**：Redis 内存 >80% maxmemory 记 WARNING；Nginx 非 200 记 CRITICAL。

### 步骤 8：采集 Docker / Kubernetes 状态

- **目的**：容器与 Pod 健康确认。
- **操作**：

```bash
docker ps --format '{{.Names}} {{.Status}}' | grep -v Up || log "WARNING 容器非 Up"
kubectl get pods -A --field-selector=status.phase!=Running -o wide 2>/dev/null || true
kubectl get nodes -o wide
```

- **预期结果**：非 Running Pod 与 NotReady 节点记入报告。

### 步骤 9：生成报告、推送告警并归档

- **目的**：报告可查、可推送。
- **操作**：

```bash
# 报告尾部汇总: 总数/ WARNING 数/ CRITICAL 数; CRITICAL>0 退出码 10, WARNING>0 退出码 1
# 推送: mail -s "巡检报告 $(hostname)" ops@example.com < "$REPORT"
# 或用 webhook: curl -X POST -d @"$REPORT" "$WEBHOOK_URL"
find /var/log/ops/inspect -name '*.txt' -mtime +30 -delete
```

- **预期结果**：报告已推送，退出码 0/1/10 与严重程度一致，保留 30 天。

### 步骤 10：配置每日定时执行

- **目的**：每日自动巡检。
- **操作**：

```bash
sudo install -m 0755 ops-inspect.sh /usr/local/bin/ops-inspect.sh
sudo cp inspect.service inspect.timer /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now inspect.timer
systemctl list-timers --all | grep inspect
```

- **预期结果**：timer 每日 08:00 执行，`OnCalendar=*-*-* 08:00:00`。

## 6 验证方法

```bash
/usr/local/bin/ops-inspect.sh; echo "退出码: $?"
grep -cE 'WARNING|CRITICAL' /var/log/ops/inspect/$(hostname)-$(date +%F).txt
systemctl status inspect.timer --no-pager
```

## 7 回滚/恢复方法

```bash
sudo cp -a /usr/local/bin/ops-inspect.sh.bak.2026-12-30 /usr/local/bin/ops-inspect.sh
sudo systemctl disable --now inspect.timer
# 阈值回滚: 恢复脚本常量 ALERT_THRESH=80 / CRIT_THRESH=90
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 巡检误报磁盘满 | 先 `df -i` 查 inode，再查大文件 `du -xah / \| sort -hr \| head` |
| 内存 >85% 持续 5 分钟 | 用 `top -o %MEM` 定位进程，见 OPS-SRV-005 |
| MySQL 连接 >80% | 见 OPS-DB-013 |
| Pod 非 Running | `kubectl describe pod` + `kubectl logs`，见 OPS-CLOUD-011 |
| 报告未推送 | 检查 `mail` / webhook 连通性，`curl -v` 测试 |

## 9 注意事项

- 巡检脚本只读，不得删数据、改配置。
- 阈值调整必须审批并升版本号。
- 密码用环境变量或 `0600` 密钥文件。
- 报告保留 ≥ 30 天；CRITICAL 项须 30 分钟内处理，>90% 磁盘须当日处理。
- 每日 08:30 值班工程师确认报告，缺失报告视为异常。

## 10 执行记录模板

| 执行人 | 执行时间 | 主机 | 检查项数 | WARNING | CRITICAL | 结果（成功/失败） | 异常描述 | 审批人 |
|---|---|---|---|---|---|---|---|---|
|  | 2026-12-30 08:00 |  | 12 |  |  |  |  | 运维主管 |

## 11 相关 SOP 链接

- OPS-SRV-001 Linux 服务器日常巡检 SOP
- OPS-DB-001 MySQL 日常巡检 SOP
- OPS-DB-009 Redis 日常巡检 SOP
- OPS-MID-001 Nginx 配置、重载与故障处理 SOP
- OPS-CLOUD-009 Kubernetes 集群日常巡检 SOP
- OPS-MON-001 监控体系日常巡检 SOP
- OPS-AUTO-007 自动化任务失败处理 SOP
