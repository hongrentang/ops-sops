# OPS-NET-003 负载均衡（LVS / Nginx / 云 SLB）配置与变更 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-NET-003 |
| 文档名称 | 负载均衡（LVS / Nginx / 云 SLB）配置与变更 SOP |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用环境 | Rocky Linux 9 / Ubuntu 22.04、Nginx 1.24+、LVS (IPVS)、云 SLB（阿里云/腾讯云）、keepalived 2.x |

---

## 1. 目的

规范 Nginx/LVS/云 SLB 的后端节点新增、权重调整、健康检查与 VIP/监听器变更流程，保证变更期间流量不中断、健康检查准确、回滚在 5 分钟内完成。

## 2. 适用范围

适用于七层 Nginx upstream、四层 LVS (IPVS) 与云 SLB 的配置变更；不包含应用本身发布（见 OPS-REL-003）与 DNS 解析变更（见 OPS-NET-004）。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师（执行人） | 执行配置变更、重载、验证 |
| 网络工程师 | LVS/VIP 与 keepalived 主备变更 |
| 运维主管（审核人） | 审批变更并复核验证结果 |

## 4. 前置条件

- **账号**：LB 主机 sudo 账号、云 SLB 控制台账号。
- **工具**：`nginx -t`、`ipvsadm`、`keepalived`、`curl`、`ss`、云控制台。
- **备份**：变更前备份配置文件：`cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak-$(date +%F_%H%M)`；LVS `ipvsadm -L -n > /root/ipvs-backup-$(date +%F_%H%M).txt`；云 SLB 截图/导出监听器配置。
- **变更单**：含后端 IP/端口/权重/健康检查路径/预期影响；维护窗口内执行。
- **窗口**：默认 22:00–06:00；高峰期仅允许“新增后端”类低风险变更。

## 5. 操作步骤

### 步骤 1：确认后端服务健康

- **目的**：避免把不健康节点加入流量。
- **命令/操作**：

```bash
curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" http://<后端IP>:8080/healthz
ss -tlnp | grep -E ":80|:8080"
```

- **预期结果**：后端返回 200，耗时 < 1s；监听端口存在。

### 步骤 2：备份现有配置

- **目的**：提供回滚基准。
- **命令/操作**：

```bash
cp -a /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak-$(date +%F_%H%M)
ipvsadm -L -n > /root/ipvs-backup-$(date +%F_%H%M).txt
cp -a /etc/keepalived/keepalived.conf /etc/keepalived/keepalived.conf.bak-$(date +%F_%H%M)
```

- **预期结果**：备份文件存在且非空。

### 步骤 3：Nginx upstream 新增/调整后端

- **目的**：七层流量分发变更。
- **命令/操作**：编辑 `/etc/nginx/conf.d/upstream.conf`：

```nginx
upstream app_backend {
    server 10.10.1.11:8080 weight=2 max_fails=3 fail_timeout=30s;
    server 10.10.1.12:8080 weight=1 max_fails=3 fail_timeout=30s;
    server 10.10.1.13:8080 backup;   # 备机，仅主节点全挂时接流量
    keepalive 32;
}
```

- **预期结果**：`nginx -t` 输出 `syntax is ok` 与 `test is successful`。

### 步骤 4：重载 Nginx（不中断连接）

- **目的**：使新配置生效且不断开现有连接。
- **命令/操作**：

```bash
nginx -t && systemctl reload nginx
systemctl status nginx --no-pager
curl -s -o /dev/null -w "%{http_code}\n" http://<VIP>/
```

- **预期结果**：服务 `active (running)`；`curl` 返回 200；现有长连接不断开。

### 步骤 5：LVS (IPVS) 新增后端

- **目的**：四层流量分发变更。
- **命令/操作**：

```bash
# 查看现有规则
ipvsadm -L -n --stats
# 新增后端（DR 模式，weight=2）
ipvsadm -a -t <VIP>:80 -r <后端IP>:80 -m -w 2
ipvsadm -L -n --stats
```

- **预期结果**：新后端出现在规则中；`ActiveConn` 初始为 0，流量验证后 > 0。

### 步骤 6：keepalived VIP 主备确认

- **目的**：确保 VIP 在主节点且故障切换正常。
- **命令/操作**：

```bash
ip addr show | grep <VIP>
systemctl status keepalived --no-pager
cat /var/log/messages | grep -i VRRP | tail -20
```

- **预期结果**：VIP 仅存在于主节点；keepalived `active`；日志无 `MASTER -> BACKUP` 抖动。

### 步骤 7：云 SLB 新增后端与健康检查

- **目的**：云环境后端与健康检查配置。
- **命令/操作**：云控制台 → 负载均衡 → 监听器 → 后端服务器 → 添加服务器（IP/端口/权重）；健康检查：协议 HTTP、路径 `/healthz`、间隔 10s、健康阈值 2、不健康阈值 3、超时 5s；保存后等待状态变为“健康”。
- **预期结果**：后端状态全部“健康”，监听器状态正常。

### 步骤 8：验证分发效果

- **目的**：确认流量按权重分发且无 5xx。
- **命令/操作**：

```bash
for i in $(seq 1 20); do curl -s http://<VIP>/whoami; done | sort | uniq -c
# LVS 统计
ipvsadm -L -n --stats
# Nginx access 日志抽样
tail -20 /var/log/nginx/access.log
```

- **预期结果**：各后端命中数与权重大致成正比（允许 ±20% 偏差）；5xx 比例 < 0.5%；无 `502/503` 暴增。

### 步骤 9：观察 15 分钟并记录

- **目的**：确认无延迟上升、连接数异常。
- **命令/操作**：在 Grafana 查看 LB 延迟 P95、5xx 率、后端连接数；15 分钟后复测 `curl` 耗时 < 1s。
- **预期结果**：P95 延迟 < 500ms；5xx 率 < 0.5%；连接数在基线 ±30% 内。

### 步骤 10：变更归档

- **目的**：留痕可追溯。
- **命令/操作**：填写第 10 节表格，附 `nginx -t` 输出与验证截图，审核人复核。
- **预期结果**：记录完整，审批人签字。

## 6. 验证方法

- 连续 20 次请求命中分布符合权重预期。
- `nginx -t` 通过且 `systemctl status nginx` 为 active。
- LVS `ipvsadm -L -n` 与变更单一致；云 SLB 后端全部健康。

## 7. 回滚/恢复方法

- **Nginx**：恢复备份 `cp /etc/nginx/nginx.conf.bak-* /etc/nginx/nginx.conf && nginx -t && systemctl reload nginx`。
- **LVS**：`ipvsadm -C` 清空后按备份 `ipvsadm -L -n` 逐条 `-a` 恢复，或直接 `ipvsadm -D -t <VIP>:80 -r <后端IP>:80` 删除新增后端。
- **keepalived**：恢复 `keepalived.conf` 备份后 `systemctl restart keepalived`，确认 VIP 回主节点。
- **云 SLB**：控制台删除新增后端或恢复权重；健康检查恢复原值。
- 回滚后重复步骤 8 验证，目标回滚总时长 ≤ 5 分钟。

## 8. 异常处理

| 异常 | 处理 |
|---|---|
| reload 后 502 | 查后端 `ss -tlnp` 与健康检查路径；`nginx -t` 报错则恢复备份 |
| VIP 漂移/双主 | 查 keepalived 日志，确认 `state` 与 `priority`，必要时手动 `systemctl stop keepalived` |
| 健康检查误判 | 调整间隔/阈值，确认后端 `/healthz` 返回 200 且 < 1s |
| 权重不生效 | 确认 `keepalive` 与连接复用，检查是否命中缓存/CDN |

## 9. 注意事项

- 变更前必须 `nginx -t`，禁止直接 `systemctl restart nginx`（会断开长连接）。
- 新增后端先以 `weight=1` 灰度 15 分钟，再调至目标权重。
- LVS 删除后端前先确认无 `ActiveConn` 残留，避免半开连接。
- 云 SLB 健康检查路径必须返回 200 且响应 < 1s，否则误判为不健康。

## 10. 执行记录模板

| 执行人 | 执行时间 | 主机/设备 | 变更单号 | 变更内容（后端/权重） | 结果（正常/异常） | 异常描述 | 审批人 |
|---|---|---|---|---|---|---|---|
|  | 2026-12-30 22:15 | lb-01 / SLB | CHG-20261230-002 | 新增 10.10.1.13 weight=1 |  |  |  |

## 11. 相关 SOP 链接

- OPS-NET-001 网络日常巡检
- OPS-NET-002 防火墙规则新增、变更与审计
- OPS-NET-004 DNS 解析新增、变更与故障处理
- OPS-NET-009 端口与服务开放申请
- OPS-MID-001 Nginx 配置、重载与故障处理
- OPS-REL-003 应用标准发布
- OPS-MON-001 监控体系日常巡检
