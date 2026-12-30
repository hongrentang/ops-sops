# OPS-SRV-015 服务器下线 SOP

| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-SRV-015 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

规范服务器退役下线流程，确保业务流量、数据、证书与监控在关机前全部迁移或归档，避免数据丢失与业务中断，并使资产状态及时更新。
本 SOP 适用于到期、故障替换或架构调整导致的主机下线，目标是将业务切换完成率达到 100%，关机后无遗留生产流量。

## 2 适用范围

- Rocky Linux 9 与 Ubuntu 22.04 物理机、虚拟机及云主机。
- 承载 MySQL 8.0、Redis 7、Docker、Kubernetes 1.29 节点或 Web 服务的主机。
- 仅含系统盘数据的空闲测试机可简化为关机与资产注销，但仍需执行本 SOP 第 5.1–5.4 步。
- 涉及核心数据库主节点下线时，必须先完成主从切换并由 DB 负责人签字确认。

## 3 角色与职责

| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 执行流量切换、数据备份、关机与资产注销 |
| 运维主管 | 审批下线申请，确认下线后验收并归档 |
| 应用/DB 负责人 | 确认业务已切换、数据已备份且可恢复 |

## 4 前置条件

- 已取得下线审批单，明确下线时间、接替主机与业务负责人。
- 已完成全量数据备份并校验，备份保留周期不低于 30 天，校验通过率 100%。
- 已确认 DNS、负载均衡、Kubernetes Service 与防火墙规则的新目标主机。
- 已通知业务方与值班人员，准备回滚主机 IP 与服务恢复方案。

## 5 操作步骤

以下步骤按顺序执行，每步完成后核对预期结果再进入下一步。

### 5.1 盘点主机资产与运行服务

**操作/命令：** `hostname`；`uname -r`；`systemctl --type=service --state=running`；`ss -tulpn`；`docker ps -a`；`kubectl get pods -o wide --all-namespaces`（如为 K8s 节点）。
**预期结果：** 形成服务与端口清单，生产服务数与台账一致，遗留服务已逐项标记去向。

### 5.2 全量备份数据并校验恢复

**操作/命令：** MySQL：`mysqldump --all-databases > /backup/all-$(date +%F).sql`；Redis：`redis-cli --rdb /backup/dump.rdb`；文件：`tar -czf /backup/data-$(date +%F).tar.gz /data`；校验：`md5sum /backup/*` 与 `ls -lh /backup/`。
**预期结果：** 备份文件大小 > 0，校验和记录归档，抽样恢复 1 张表或 1 个文件成功。

### 5.3 停止新增流量并切换负载均衡

**操作/命令：** 在负载均衡/Nginx 中将该主机权重设为 0；`nginx -t && systemctl reload nginx`；Kubernetes：`kubectl drain <node> --ignore-daemonsets --delete-emptydir-data`。
**预期结果：** 新请求不再到达该主机，现有连接数在 5 分钟内降至 0，`kubectl get nodes` 显示该节点为 Draining。

### 5.4 迁移或归档业务数据与证书

**操作/命令：** `rsync -avz /data/ <新主机>:/data/`；`scp /etc/ssl/certs/* <新主机>:/etc/ssl/cf/`（按实际证书目录）；核对 `diff -r` 或新主机文件数。
**预期结果：** 新主机数据文件数与源主机一致（差异 0），证书有效期 ≥ 30 天且可正常访问。

### 5.5 停止业务服务并确认无写入

**操作/命令：** `systemctl stop mysqld redis docker`（按实际服务名）；`lsof +D /data | head`；`redis-cli info persistence`；`docker ps`。
**预期结果：** 所有业务服务状态为 inactive，`/data` 无打开写句柄，Docker 容器全部 Exited。

### 5.6 卸载监控、日志与备份任务

**操作/命令：** `systemctl disable --now node_exporter`；从 Prometheus `prometheus.yml` 删除该 target 并 `systemctl reload prometheus`；删除 crontab：`crontab -l` 后 `crontab -e` 移除备份任务。
**预期结果：** Prometheus 中该 target 状态为 Down/已删除，Grafana 面板数据停止更新，crontab 无遗留备份任务。

### 5.7 清理防火墙与安全组规则

**操作/命令：** Rocky 9：`firewall-cmd --permanent --remove-service=<业务端口>`；Ubuntu 22.04：`sudo ufw delete allow <端口>/tcp`；云主机在控制台删除安全组入方向规则。
**预期结果：** 外网扫描该 IP 业务端口返回 closed/filtered，仅保留 22 端口直至关机。

### 5.8 优雅关机并断电

**操作/命令：** `sync`；`shutdown -h now`；物理机再执行 BMC/IPMI 断电或拔电源。
**预期结果：** 主机在 3 分钟内关机，`ping <IP>` 丢包率 100%，控制台显示 Power Off。

### 5.9 注销资产与回收 IP

**操作/命令：** 在资产台账将状态改为“已下线”，回收 IP 至 IP 地址池；云主机执行控制台释放实例与弹性 IP。
**预期结果：** 台账状态更新时间与实际关机时间一致，IP 池中该 IP 状态为“空闲”。

### 5.10 下线验收与归档

**操作/命令：** `curl -I https://<域名>`；`kubectl get nodes`；`systemctl status mysqld`（新主机）；检查 Grafana 新主机面板数据。
**预期结果：** 业务域名返回 200，新主机服务全部 active，验收单由运维主管签字归档。

## 6 验证方法

- 业务域名、MySQL、Redis、Docker/K8s 均指向新主机，旧主机流量为 0。
- 备份文件校验和与抽样恢复成功，数据差异为 0。
- Prometheus 中旧 target 已删除，新主机面板数据延迟 ≤ 60 秒。

## 7 回滚/恢复方法

- 切换后 30 分钟内业务异常：恢复负载均衡权重与 DNS 指向旧主机，`systemctl start` 相关服务并重新开机验证。
- 数据迁移遗漏：从 `/backup/` 全量备份恢复至旧主机，重新执行 5.3–5.5 步。
- 关机后无法开机：用 BMC/IPMI 上电，检查电源与硬盘 SMART 状态，必要时更换硬件后重走本 SOP。

## 8 异常处理

- 关机后仍有流量：检查 DNS TTL 未过期与负载均衡缓存，等待 TTL（≤ 300 秒）或强制刷新。
- 备份校验失败：重新备份并比对 md5sum，失败文件重新传输，校验通过后方可关机。
- K8s Pod 无法驱逐：`kubectl drain --force --delete-emptydir-data` 后复查 `kubectl get pods -A`。

## 9 注意事项

- 下线前必须完成备份校验，禁止仅凭“备份已执行”直接关机。
- 数据库主节点下线前必须完成主从切换，禁止直接关机导致业务中断。
- 保留备份 30 天，期间禁止格式化磁盘或销毁云硬盘。

## 10 执行记录模板

| 日期 | 主机/IP | 执行人 | 备份校验 | 流量切换 | 关机时间 | 验收结论 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 | 示例：10.0.0.11 | 张三 | 通过 | 已切换 | 2026-12-30 22:00 | 通过 |

## 11 相关 SOP 链接

- [OPS-SRV-014 服务器上线初始化加固 SOP](OPS-SRV-014-服务器上线初始化加固.md)
- [OPS-SRV-013 内核升级 SOP](OPS-SRV-013-内核升级.md)
- [OPS-SRV-016 服务器性能基线采集与分析 SOP](OPS-SRV-016-服务器性能基线采集与分析.md)
