# OPS-SRV-017 Swap配置与调整 SOP

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SRV-017 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P2 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的
规范 Linux 服务器 Swap 分区与 Swap 文件的创建、调整与参数优化方法，避免内存不足导致进程被 OOM Killer 杀死或系统假死。
统一 Swap 容量、swappiness 与 vfs_cache_pressure 的取值标准，保障 MySQL 8.0、Redis 7、Docker 与 Kubernetes 1.29 节点的稳定性。
执行后 Swap 使用率应长期低于 20%，内存水位告警（可用内存 < 10%）应在 5 分钟内得到缓解。

## 2 适用范围
适用于 Rocky Linux 9 与 Ubuntu 22.04 的物理机、虚拟机与云主机，以及运行 MySQL 8.0、Redis 7、Docker、Kubernetes 1.29 的服务器。
适用于新服务器上线、内存频繁不足、Swap 使用率持续高于 30%、出现 OOM 事件的场景。
不适用于 Windows Server（见 OPS-SRV-110），不适用于 ZRAM/ZBSS 专项调优场景。

## 3 角色与职责
| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行 Swap 创建、参数调整、重启验证并记录结果 |
| 运维主管 | 审核容量与参数变更，批准生产环境执行窗口 |
| 系统管理员 | 确认业务低峰期，变更后观察业务指标 24 小时 |
| DBA | 确认 MySQL innodb_buffer_pool_size 与 Swap 的配合关系 |
生产变更须在低峰期（建议 22:00–08:00）进行，并取得运维主管批准。

## 4 前置条件
已通过 SSH 以 root（Rocky 9）或 sudo 免密用户（Ubuntu 22.04）登录，`whoami` 输出为 `root`。
已确认磁盘可用空间：`df -h` 显示目标盘可用空间大于拟建 Swap 容量加 10 GB 余量。
已确认当前状态：`free -h` 与 `swapon --show` 输出可记录。
已备份 `/etc/fstab` 为 `/etc/fstab.bak.YYYY-MM-DD`，并记录原 Swap 设备、容量、swappiness。
已确认业务低峰期，并通知相关运维、DBA 与值班人员。

## 5 操作步骤
### 步骤 1：检查当前内存与 Swap 状态
操作：执行 `free -h`、`swapon --show` 与 `cat /proc/swaps`。
预期结果：记录总内存与已用 Swap；若 Swap 使用率 > 30%，需在步骤 8 后复查。
### 步骤 2：确定 Swap 目标容量
操作：内存 ≤ 8 GB 取内存 2 倍；8–64 GB 取与内存相等；> 64 GB 取 32 GB。
预期结果：16 GB 内存取 16 GB Swap；32 GB 内存取 32 GB Swap；64 GB 以上统一取 32 GB。
### 步骤 3：选择 Swap 类型并准备文件
操作：有空闲分区用分区（`mkswap /dev/vdb2`）；无空闲分区用文件，先 `fallocate -l 16G /swapfile`。
预期结果：文件方式须执行 `chmod 600 /swapfile`，权限为 `-rw-------`。
### 步骤 4：创建并启用 Swap 文件
操作：执行 `mkswap /swapfile`、`swapon /swapfile`。
预期结果：`swapon --show` 显示 `/swapfile` 已启用，`free -h` Swap 总量与设定误差 ≤ 0.5 GB。
### 步骤 5：写入开机自动挂载
操作：在 `/etc/fstab` 追加 `/swapfile none swap sw 0 0`。
预期结果：重启后 `swapon --show` 仍显示该 Swap，挂载无报错。
### 步骤 6：调整 swappiness 参数
操作：新建 `/etc/sysctl.d/99-swap.conf`，写入 `vm.swappiness = 10`（数据库）或 `60`（通用），执行 `sysctl --system`。
预期结果：`sysctl vm.swappiness` 输出与设定一致；数据库取 10，通用取 60。
### 步骤 7：调整 vfs_cache_pressure
操作：在 `/etc/sysctl.d/99-swap.conf` 追加 `vm.vfs_cache_pressure = 50`，执行 `sysctl --system`。
预期结果：`sysctl vm.vfs_cache_pressure` 输出为 `50`，避免交换时过度回收文件缓存。
### 步骤 8：处理已有 Swap 缩容
操作：先 `swapoff /swapfile`，再 `truncate -s 8G /swapfile`，重新 `mkswap` 并 `swapon`。
预期结果：缩容后 Swap 总量误差 ≤ 0.5 GB，且 `free -h` 已用 Swap 为 0 B。
### 步骤 9：验证重启持久性
操作：在维护窗口重启，执行 `free -h`、`swapon --show`、`sysctl vm.swappiness`。
预期结果：重启后 Swap 仍启用、参数仍生效、启动时间 ≤ 3 分钟、无 OOM 日志。
### 步骤 10：配置 Swap 监控告警
操作：在 Prometheus 采集 `node_memory_SwapTotal_bytes` 与 `node_memory_SwapFree_bytes`，Grafana 设阈值。
预期结果：Swap 使用率 > 30% 告警、> 50% 严重告警；24 小时均值应 < 20%。

## 6 验证方法
执行 `free -h`：Swap 总量误差 ≤ 0.5 GB，已用 Swap < 20%。
执行 `swapon --show` 与 `cat /proc/swaps`：设备、容量、优先级与预期一致。
执行 `sysctl vm.swappiness vm.vfs_cache_pressure`：数据库 swappiness=10、通用=60、vfs_cache_pressure=50。
执行 `grep swap /etc/fstab`：开机挂载行存在且无重复行。
执行 `dmesg | grep -i oom`：近 24 小时无 OOM Killer 记录。
在 Grafana 查看 Swap 曲线：24 小时均值 < 20%，峰值 < 50%。

## 7 回滚/恢复方法
若异常，立即执行 `swapoff -a` 关闭全部 Swap，恢复原 Swap 设备。
恢复 fstab 备份：`cp -a /etc/fstab.bak.YYYY-MM-DD /etc/fstab`，并重启验证。
恢复原参数：编辑 `/etc/sysctl.d/99-swap.conf` 改回原值，执行 `sysctl --system`。
删除多余 Swap 文件：`rm -f /swapfile`，并从 `/etc/fstab` 删除对应行。
回滚后执行 `free -h` 与 `swapon --show`，确认与变更前一致并记录回滚时间。

## 8 异常处理
Swap 使用率持续 > 50%：执行 `ps aux --sort=-%mem | head -20` 定位内存大户，必要时扩内存或增大 Swap 至内存 1.5 倍。
`fallocate` 报 `Operation not supported`：改用 `dd if=/dev/zero of=/swapfile bs=1M count=16384`，耗时约 2–5 分钟。
重启后 Swap 未启用：检查 `/etc/fstab` 格式、文件权限 600，并用 `blkid /swapfile` 确认类型。
系统频繁 OOM：执行 `journalctl -k | grep -i oom`，将 swappiness 降至 10，并评估内存扩容 25% 以上。
Swap 文件损坏：`swapoff /swapfile` 后删除重建，按步骤 4 重新创建并验证。

## 9 注意事项
MySQL 8.0 服务器建议 swappiness=1–10，避免 InnoDB Buffer Pool 被换出导致性能骤降。
Redis 7 服务器建议关闭 Swap 或 swappiness=1，防止 fork 时 Copy-on-Write 导致内存翻倍。
Kubernetes 1.29 节点 Swap 须关闭或设为 0，否则 kubelet 默认拒绝启动 Pod；如需保留须加 `--fail-swap-on=false`。
Swap 总量不要超过内存 2 倍，避免磁盘 IO 成为瓶颈。
变更前务必备份 `/etc/fstab`；`sysctl --system` 仅对当前内核生效，重启后靠配置文件持久化。

## 10 执行记录模板
| 执行日期 | 服务器/IP | 内存容量 | 原 Swap | 新 Swap | swappiness | 执行人 | 审核人 | 验证结果 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-30 |  |  |  |  |  |  |  |  |
记录要求：每次变更填写一行，验证结果须写明 `free -h` 与 `swapon --show` 的关键数值。

## 11 相关 SOP 链接
- OPS-SRV-001 服务器上线初始化（Linux）
- OPS-SRV-018 磁盘 SMART 检测与硬盘故障处理
- OPS-SRV-019 内存检测与故障处理
- DB-001 MySQL 8.0 安装与调优
- K8S-001 Kubernetes 1.29 节点运维
