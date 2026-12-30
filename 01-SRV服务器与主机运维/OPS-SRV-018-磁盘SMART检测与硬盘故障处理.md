# OPS-SRV-018 磁盘SMART检测与硬盘故障处理 SOP

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SRV-018 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的
规范磁盘 SMART 健康检测与硬盘故障处理流程，在硬盘坏道、温度过高或 SMART 报警前发现风险并更换，避免数据丢失。
统一 SMART 阈值判定标准，保障 MySQL 8.0、Redis 7、Docker 与 Kubernetes 1.29 服务器磁盘可靠性。
执行后 SMART 健康状态应为 `PASSED`，温度应 ≤ 50°C，坏道相关指标应为 0。

## 2 适用范围
适用于 Rocky Linux 9 与 Ubuntu 22.04 的 SATA、NVMe、SAS 硬盘及 RAID 磁盘阵列服务器。
适用于例行巡检（建议每月 1 次）、温度告警、系统 I/O 错误、RAID 降级、磁盘掉线等异常场景。
适用于单盘服务器与 RAID 1/5/10 服务器；不适用于 SSD 寿命专项评估（见 OPS-SRV-020）。

## 3 角色与职责
| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行 SMART 检测、自检、备份、换盘与 RAID 重建 |
| 运维主管 | 审核故障判定与换盘方案，批准生产停机窗口 |
| 系统管理员 | 确认业务低峰期，变更后观察 I/O 指标 24 小时 |
| DBA | 确认 MySQL/Redis 数据已备份，备份校验通过后方可换盘 |
换盘与重建须在低峰期进行，RAID 重建期间 I/O 性能下降约 30%–50%。

## 4 前置条件
已通过 SSH 以 root（Rocky 9）或 sudo 免密用户（Ubuntu 22.04）登录，`whoami` 输出为 `root`。
已确认服务器型号、磁盘数量与 RAID 控制器型号（`lsscsi` 或 `lsblk` 输出可记录）。
已安装 smartmontools：Rocky 9 执行 `dnf install -y smartmontools`；Ubuntu 22.04 执行 `apt install -y smartmontools`。
已确认数据备份：MySQL 8.0 全备与 Redis 7 RDB/AOF 备份校验通过，备份可用且恢复时间 ≤ 30 分钟。
已准备同型号备件硬盘，容量不小于原盘，固件版本一致。

## 5 操作步骤
### 步骤 1：列出所有磁盘设备
操作：执行 `lsblk -d`、`lsscsi` 与 `smartctl --scan`。
预期结果：列出全部物理盘，`smartctl --scan` 每块盘输出 1 行，数量与服务器实际一致。
### 步骤 2：检查 SMART 总体健康状态
操作：对每块盘执行 `smartctl -H /dev/sda`。
预期结果：输出 `SMART overall-health self-assessment test result: PASSED`；若为 `FAILED`，立即进入步骤 8 备份。
### 步骤 3：查看 SMART 属性与温度
操作：执行 `smartctl -a /dev/sda`，重点看 `Reallocated_Sector_Ct`、`Pending_Sector`、`Temperature_Celsius`。
预期结果：`Reallocated_Sector_Ct` = 0、`Pending_Sector` = 0、温度 ≤ 50°C；任一 > 0 或温度 > 55°C 判为预警。
### 步骤 4：执行 SMART 短自检
操作：执行 `smartctl -t short /dev/sda`，等待约 2 分钟后执行 `smartctl -l selftest /dev/sda`。
预期结果：自检结果为 `Completed without error`，耗时 ≤ 5 分钟。
### 步骤 5：执行 SMART 长自检
操作：在低峰期执行 `smartctl -t long /dev/sda`，等待约 1–3 小时后执行 `smartctl -l selftest /dev/sda`。
预期结果：长自检结果为 `Completed without error`，无 `Error` 与 `General Failures`。
### 步骤 6：查看错误日志与 NVMe 健康
操作：执行 `smartctl -l error /dev/sda`；NVMe 执行 `smartctl -H -A /dev/nvme0` 查看 `Percentage Used` 与 `Available Spare`。
预期结果：错误日志为空或最近 30 天无新增；NVMe `Percentage Used` < 90%、`Available Spare` ≥ 10%。
### 步骤 7：配置 smartd 定时自检与告警
操作：编辑 `/etc/smartd.conf`，设置 `DEVICESCAN -a -d removable -n standby,10 -m root -M exec /etc/smartd-runner`，执行 `systemctl restart smartd`。
预期结果：`systemctl status smartd` 为 `active (running)`，Cron 每日短自检、每周长自检可生效。
### 步骤 8：故障盘数据备份与校验
操作：执行 `mysqldump --all-databases` 或 `xtrabackup` 全备 Redis 执行 `BGSAVE`，并校验备份文件大小与校验和。
预期结果：备份文件大小与上次误差 ≤ 20%，`sha256sum` 校验通过，恢复演练 ≤ 30 分钟。
### 步骤 9：更换故障硬盘
操作：停机或热插拔下更换同型号硬盘，上电后执行 `smartctl -H /dev/sdX` 确认新盘 `PASSED`。
预期结果：新盘 SMART 为 `PASSED`、温度 ≤ 50°C，`dmesg | grep -i sd` 无 I/O 错误。
### 步骤 10：RAID 重建与验证
操作：软件 RAID 执行 `mdadm --add /dev/md0 /dev/sdX`；硬件 RAID 用控制器工具（`megacli -PD -Rebuild`）重建，执行 `watch -n 10 cat /proc/mdstat`。
预期结果：`cat /proc/mdstat` 显示 `recovery = 100%`，`mdadm --detail /dev/md0` 显示所有盘为 `active sync`。

## 6 验证方法
执行 `smartctl -H /dev/sdX`：所有盘均为 `PASSED`。
执行 `smartctl -a /dev/sdX | grep -E 'Reallocated|Pending|Temperature'`：坏道为 0，温度 ≤ 50°C。
执行 `smartctl -l selftest /dev/sdX`：最近一次自检为 `Completed without error`。
执行 `cat /proc/mdstat` 与 `mdadm --detail /dev/md0`：RAID 恢复为 `active sync`，无 `faulty`。
执行 `dmesg | grep -iE 'error|I/O'`：近 24 小时无新增 I/O 错误。
在 Prometheus/Grafana 查看磁盘 I/O：`node_disk_io_time_seconds_total` 均值 < 10%，无突增。

## 7 回滚/恢复方法
若新盘 SMART 仍为 `FAILED`，立即换回原盘或换另一块备件盘，重新执行步骤 2。
若 RAID 重建失败，执行 `mdadm --stop /dev/md0` 后用备份恢复数据，恢复时间目标 ≤ 30 分钟。
若重建后数据校验异常，用最近一次全备恢复 MySQL 8.0 与 Redis 7 数据，校验行数误差 ≤ 0.1%。
回滚后执行 `smartctl -H` 与 `cat /proc/mdstat`，确认状态与变更前一致并记录。

## 8 异常处理
`Reallocated_Sector_Ct` > 0 或 `Pending_Sector` > 0：立即备份并换盘，勿做长自检以免扩大坏道。
温度 > 55°C：检查风扇与散热，执行 `smartctl -a` 复测；> 60°C 立即降载并换盘。
`UDMA_CRC_Error_Count` > 10：更换 SATA 数据线与电源线，复测后应恢复为不增长。
RAID 降级（`mdadm --detail` 显示 `faulty`）：先备份，再按步骤 9–10 换盘重建，重建期间避免大批量写入。
NVMe `Percentage Used` ≥ 90%：计划换盘，`Available Spare` < 10% 时立即换盘。

## 9 注意事项
长自检（`smartctl -t long`）会占用磁盘 IO，生产环境必须在低峰期执行，单盘耗时 1–3 小时。
换盘前必须完成数据备份与校验，未校验通过不得断电或拔盘。
RAID 重建期间不要同时执行 `fstrim`、大文件拷贝与数据库大批量导入。
`smartd` 告警邮件须配置可达邮箱，测试发送后 5 分钟内应收到邮件。
SSD 与 HDD 阈值不同：SSD 重视 `Percentage Used` 与 `Available Spare`，HDD 重视坏道与温度。

## 10 执行记录模板
| 执行日期 | 服务器/IP | 磁盘设备 | SMART 状态 | 温度(°C) | 坏道数 | 自检结果 | 执行人 | 审核人 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-30 |  |  |  |  |  |  |  |  |
记录要求：每次检测填写一行，换盘时补充新盘型号与 RAID 重建完成时间。

## 11 相关 SOP 链接
- OPS-SRV-017 Swap 配置与调整
- OPS-SRV-019 内存检测与故障处理
- OPS-SRV-020 SSD 寿命与性能检测
- DB-001 MySQL 8.0 安装与调优
- BKP-001 磁盘数据备份与恢复
