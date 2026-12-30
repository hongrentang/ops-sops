# OPS-SRV-013 内核升级 SOP

| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-SRV-013 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

规范 Rocky Linux 9 与 Ubuntu 22.04 服务器内核升级流程，降低重启与驱动不兼容风险，确保升级后系统、MySQL 8.0、Redis 7、Docker 及 Kubernetes 1.29 节点服务正常。
本 SOP 适用于安全补丁、驱动或性能需求触发的内核升级，目标是使升级后服务可用率达到 100%，重启时间控制在 15 分钟以内。

## 2 适用范围

- Rocky Linux 9 与 Ubuntu 22.04 物理机、虚拟机及云主机。
- 承载 MySQL 8.0、Redis 7、Docker、Kubernetes 1.29 的主机均适用。
- 需在维护窗口内执行，禁止在业务高峰期直接升级生产数据库主节点。
- BIOS/固件升级、内核模块单独编译不在本 SOP 范围内，按厂商手册执行。

## 3 角色与职责

| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 执行升级、重启、验证并提交执行记录 |
| 运维主管 | 审批变更窗口，确认回滚方案并验收 |
| 应用/DB 负责人 | 确认业务停机窗口与 MySQL/Redis 连通性 |

## 4 前置条件

- 已备份系统分区与关键数据，备份可恢复且校验通过，保留最近 2 个内核版本。
- 已确认新内核版本、来源仓库及驱动（网卡、GPU、Docker/K8s）兼容性。
- 已通知业务方停机时间，准备回滚内核启动项，确认 BMC/IPMI 控制台可用。
- 维护窗口不短于 30 分钟，Prometheus/Grafana 监控在线，告警通道畅通。

## 5 操作步骤

以下步骤按顺序执行，每步完成后核对预期结果再进入下一步。

### 5.1 记录当前内核与服务状态

**操作/命令：** `uname -r`；`systemctl --failed`；`ss -tulpn | head -20`；Rocky 9：`dnf list installed kernel*`；Ubuntu 22.04：`dpkg -l | grep linux-image`。
**预期结果：** 记录当前内核版本号与失败服务数，失败服务为 0，监听端口与基线一致。

### 5.2 备份启动配置与内核相关文件

**操作/命令：** `cp -a /etc/fstab /etc/fstab.bak-$(date +%F)`；`cp -a /boot/grub2/grub.cfg /boot/grub2/grub.cfg.bak-$(date +%F)`（Rocky 9）或 `sudo cp -a /etc/default/grub /etc/default/grub.bak-$(date +%F)`（Ubuntu 22.04）。
**预期结果：** 备份文件存在且大小 > 0，`ls -lh` 可见时间戳文件。

### 5.3 安装新内核（保留旧内核）

**操作/命令：** Rocky 9：`dnf -y install kernel`；Ubuntu 22.04：`sudo apt update && sudo apt install -y linux-generic`。
**预期结果：** 安装无报错，`dnf list installed kernel` 或 `dpkg -l | grep linux-image` 显示新旧两个版本，旧内核未被删除。

### 5.4 确认新内核为默认启动项

**操作/命令：** Rocky 9：`grubby --default-kernel`；Ubuntu 22.04：`grep -E '^MENUENTRY|^submenu' /boot/grub/grub.cfg | head -5` 或 `sudo update-grub` 后查看默认项。
**预期结果：** 默认启动项指向新内核版本，`grubby` 输出与 `uname` 目标版本一致。

### 5.5 重启服务器并观察启动日志

**操作/命令：** `reboot`；控制台或 `journalctl -b 0 -p err --no-pager | head -20` 查看本次启动错误。
**预期结果：** 启动时间 ≤ 5 分钟，`uname -r` 显示新内核，`journalctl` 无内核 panic 与驱动加载失败。

### 5.6 验证网络、存储与硬件驱动

**操作/命令：** `ip a`；`ping -c 3 8.8.8.8`；`df -h`；`lsmod | grep -E 'virtio|nvme'`；`dmesg | grep -i error | head -10`。
**预期结果：** 网卡 IP 与升级前一致，ping 丢包率 0%，磁盘使用率 ≤ 85%，无新增 error 日志。

### 5.7 验证 MySQL 8.0 与 Redis 7 服务

**操作/命令：** `systemctl status mysqld`（Rocky 9）或 `sudo systemctl status mysql`（Ubuntu 22.04）；`mysql -e "SELECT VERSION();"`；`redis-cli ping`。
**预期结果：** MySQL 版本为 8.0.x 且状态 active，Redis 返回 PONG，连接延迟 ≤ 10 ms。

### 5.8 验证 Docker 与 Kubernetes 节点

**操作/命令：** `docker ps`；`docker info | grep Server`；`kubectl get nodes`（如为 K8s 节点）。
**预期结果：** Docker 容器全部 Up，节点状态 Ready，`kubectl get pods -A --field-selector=status.phase!=Running` 无异常 Pod。

### 5.9 清理多余旧内核（保留最近 2 个）

**操作/命令：** Rocky 9：`dnf -y remove $(dnf repoquery --installonly --installonly=2 --installonly-keep=2 -q kernel)`；Ubuntu 22.04：`sudo apt autoremove -y` 并手动保留最近 2 个 `linux-image`。
**预期结果：** 仅保留当前内核与 1 个回滚内核，`/boot` 使用率 ≤ 80%。

### 5.10 监控观察与变更关闭

**操作/命令：** 在 Grafana 查看 CPU、内存、磁盘 I/O 30 分钟曲线；`uptime`；`last reboot | head -3`。
**预期结果：** CPU 利用率 ≤ 80%、内存使用率 ≤ 85%、负载 1 分钟均值 ≤ CPU 核数，监控无新增 Critical 告警。

## 6 验证方法

- `uname -r` 与目标新内核版本一致，`systemctl --failed` 为 0。
- MySQL 8.0、Redis 7、Docker、K8s 节点连通性与状态全部正常。
- Grafana 30 分钟内 CPU、内存、磁盘曲线无突刺，Prometheus 目标状态 UP。

## 7 回滚/恢复方法

- 重启后进入 GRUB 菜单选择旧内核启动，确认 `uname -r` 为旧版本后恢复服务。
- 若新内核无法启动，用 BMC/IPMI 进入救援模式，执行 `grubby --set-default`（Rocky 9）或修改 `/etc/default/grub` 的 `GRUB_DEFAULT` 后 `update-grub`。
- 服务异常时按 5.7–5.8 逐项重启 mysqld、redis、docker；仍异常则回滚内核并保留故障日志。

## 8 异常处理

- 启动卡死：GRUB 选旧内核，检查 `dmesg` 驱动错误，必要时降级内核包版本。
- MySQL/Redis 启动失败：查看 `journalctl -u mysqld` 与 `redis-cli info`，核对端口与数据目录权限。
- Docker/K8s 节点 NotReady：执行 `systemctl restart docker`、`kubeadm` 相关服务，检查 overlay 与 cgroup 驱动。

## 9 注意事项

- 升级前务必保留至少 1 个旧内核，禁止一次性删除所有旧版本。
- 数据库主节点升级前需完成主从切换或业务只读，升级后立即做写事务冒烟测试。
- 升级窗口内禁止并行执行磁盘扩容、固件升级等其他变更。

## 10 执行记录模板

| 日期 | 主机/IP | 执行人 | 旧内核 | 新内核 | 重启时长 | 验证结果 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 | 示例：10.0.0.11 | 张三 | 5.14.0-xxx | 5.14.0-yyy | 8 分钟 | 通过 |

## 11 相关 SOP 链接

- [OPS-SRV-014 服务器上线初始化加固 SOP](OPS-SRV-014-服务器上线初始化加固.md)
- [OPS-SRV-015 服务器下线 SOP](OPS-SRV-015-服务器下线.md)
- [OPS-SRV-016 服务器性能基线采集与分析 SOP](OPS-SRV-016-服务器性能基线采集与分析.md)
