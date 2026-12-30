# OPS-INC-006 系统宕机应急 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-INC-006 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 存放位置 | `ops/sops/10-INC故障处理与应急响应/` |

---

## 1 目的

主机宕机（Ping 不通、SSH 不通、服务全停）时，按固定顺序在 15 分钟内恢复业务：先判活、再判硬件、再重启、再验证，避免盲目断电导致数据损坏。

## 2 适用范围

适用于 Rocky 9 / CentOS Stream 9 / Ubuntu 22.04 物理机与云主机、Windows Server 2019/2022、K8s Node、MySQL/Redis/Nginx 主机。K8s 集群宕机时联动 `OPS-CLOUD-009`。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 值班工程师 | 判活、重启、验证 |
| 运维主管 | P1 指挥，决定是否切换备用机 |
| 云平台/硬件负责人 | 处理云侧/硬件侧故障 |
| DBA | 确认 MySQL 数据完整性 |

## 4 前置条件

- **账号/工具**：堡垒机、云控制台（ECS/CVM）、带外管理（iDRAC/iLO）、Prometheus/Grafana、工单系统。
- **备份**：重启前确认最近备份时间（`OPS-BKP-002`、`OPS-DB-002`）；断电前尽量 `sync`。
- **变更单**：P1 宕机处置记工单，事后 2 小时补临时变更单。
- **窗口**：宕机不受窗口限制；断电操作须双人复核。

## 5 操作步骤

### 步骤 1：确认宕机（目的：排除网络误判）

- **操作**：从两个不同出口 Ping + SSH + 云控制台状态。
- **命令（示例）**：

```bash
ping -c 3 <主机IP>; ssh -o ConnectTimeout=5 <主机IP> 'echo ok'
curl -s -o /dev/null -w '%{http_code}\n' http://<主机IP>:80/
```

- **预期结果**：确认为主机宕机而非本机网络问题。

### 步骤 2：查带外与云侧状态（目的：定位硬件/云层）

- **操作**：云控制台看实例状态、磁盘健康；物理机看 iDRAC 告警、电源灯。
- **预期结果**：硬件/云层无异常则为系统层宕机。

### 步骤 3：尝试软重启（目的：先温柔）

- **操作**：云控制台“重启”或带外发送电源循环；等待 3 分钟。
- **预期结果**：主机恢复或仍无响应。

### 步骤 4：查启动日志与内核错误（目的：找宕机原因）

- **操作**：恢复后立即看上次关机原因。
- **命令（示例）**：

```bash
# Rocky 9 / Ubuntu 22.04
last reboot -n 5; who -b
journalctl -b -1 -p err --no-pager | tail -50
journalctl -b -1 --no-pager | grep -iE 'kernel panic|oom|hung_task' | tail -20
dmesg | grep -iE 'panic|oom' | tail -20
```

- **预期结果**：原因初步明确（OOM、内核 panic、磁盘满等）。

### 步骤 5：检查磁盘与文件系统（目的：防止二次宕机）

- **命令（示例）**：

```bash
df -h; lsblk -f; smartctl -H /dev/sda 2>/dev/null || true
# 磁盘 >90% 必须先处理（OPS-SRV-004）
```

- **预期结果**：磁盘 <90%，文件系统无错误。

### 步骤 6：逐个拉起服务（目的：有序恢复）

- **命令（示例）**：

```bash
systemctl status nginx mysql redis --no-pager
systemctl start nginx mysql redis
# Windows Server：PowerShell
# Get-Service | Where-Object {$_.Status -ne 'Running'} | Select Name,Status
```

- **预期结果**：服务全部 Running。

### 步骤 7：验证业务（目的：恢复不等于可用）

- **命令（示例）**：

```bash
curl -s -o /dev/null -w '%{http_code} %{time_total}s\n' http://127.0.0.1:80/
mysql -uroot -p -e "SELECT 1; SHOW GLOBAL STATUS LIKE 'Threads_connected';"
redis-cli PING
kubectl get nodes  # 若为 K8s Node
```

- **预期结果**：HTTP 200、MySQL/Redis 响应、K8s Node Ready。

### 步骤 8：若 15 分钟未恢复，切换备用（目的：止损）

- **操作**：切流量至备用机/备用 AZ（`OPS-DB-004` 主从切换、`OPS-CLOUD-006` 负载均衡），宕机机降为从机排查。
- **预期结果**：业务恢复，宕机机离线排查。

### 步骤 9：观察与复盘（目的：防复发）

- **操作**：恢复后观察 30 分钟 Grafana 曲线（CPU/内存 <85%、磁盘 <80%）；P1 触发 `OPS-INC-005` 复盘。
- **预期结果**：无复发，复盘任务已建。

## 6 验证方法

1. `uptime`、服务状态、业务探活全部正常 15 分钟。
2. Grafana 无新增告警；磁盘 <80%、CPU/内存 <85%。
3. MySQL Binlog 连续、Redis `PING` 正常。

## 7 回滚/恢复方法

重启后服务异常：恢复重启前配置备份（`nginx -t` 后重载）；数据损坏：从最近备份恢复（`OPS-DB-003`、`OPS-BKP-005`）；硬件故障：换盘后重装并从备份恢复。

## 8 异常处理

- 软重启无效：双人复核后硬断电 30 秒再上电，记录时间。
- 启动后立即宕机：单用户模式排查，必要时救援模式修复文件系统。
- MySQL 启动失败：查 `journalctl -u mysqld` 与 `/var/log/mysql/error.log`。

## 9 注意事项

- 断电前尽量 `sync`，数据盘勿在未卸载时断电。
- 重启不是根因，恢复后必须查 `journalctl -b -1`。
- 宕机期间禁止多人同时改配置，IC 统一指挥。
- 磁盘 >90% 或 SMART 异常时先处理再谈恢复。

## 10 执行记录模板

| 执行人 | 执行时间 | 主机/系统 | 工单号 | 宕机时长 | 恢复方式 | 结果 | 异常 | 审批 |
|---|---|---|---|---|---|---|---|---|
|  | 2026-12-30 10:15 |  | INC-2026-XXX | 12 分钟 | 软重启 | 已恢复 |  | 运维主管 |

## 11 相关 SOP 链接

- OPS-INC-001 故障分级标准
- OPS-INC-004 故障定位通用方法
- OPS-INC-005 故障复盘（RCA）
- OPS-SRV-004 磁盘空间不足处理
- OPS-DB-004 MySQL 主从切换
- OPS-BKP-002 服务器文件备份
