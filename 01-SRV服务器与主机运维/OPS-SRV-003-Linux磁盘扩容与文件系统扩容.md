# OPS-SRV-003 Linux磁盘扩容与文件系统扩容 SOP

| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-SRV-003 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用环境 | Rocky Linux 9 / Ubuntu 22.04，MySQL 8.0、Redis 7、Docker、Kubernetes 1.29、Prometheus/Grafana |

## 1 目的

本 SOP 规定云盘、物理盘与 LVM 扩容及文件系统在线扩容的流程，确保扩容后容量与服务可用。
通过分区、PV、VG、LV 与文件系统五级扩容步骤，避免只扩磁盘未扩文件系统的常见错误。
扩容后文件系统可用容量应与云盘规格一致，且业务服务在扩容期间保持可用。

## 2 适用范围

- 适用 Rocky Linux 9 与 Ubuntu 22.04 的物理机、云主机与虚拟机。
- 适用 XFS 与 ext4 文件系统，分别使用 `xfs_growfs` 与 `resize2fs`。
- 适用 LVM 结构：PV、VG、LV；也适用非 LVM 的独立分区扩容。
- 适用承载 MySQL 8.0、Redis 7、Docker、Kubernetes 1.29 的数据盘与系统盘。
- 本 SOP 不包含 RAID 重建、存储阵列扩容与跨主机迁移，相关事项见第 11 节。

## 3 角色与职责

| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 执行扩容步骤，验证容量与服务状态，填写执行记录。 |
| 运维主管 | 审批扩容工单，审核扩容前后容量对比。 |
| 云平台管理员 | 扩容云盘规格，确认云盘在线状态。 |
| 系统管理员 | 维护分区表、LVM 与 `/etc/fstab`。 |
| DBA | 配合确认 MySQL、Redis 数据盘扩容后服务正常。 |

## 4 前置条件

- 已获得扩容审批单，包含目标容量、挂载点与预计停机窗口。
- 已在云控制台或存储侧将磁盘扩容至目标规格，云盘状态为 `attached`。
- 已备份 `/etc/fstab`、LVM 元数据与关键数据，备份保留至少 7 天。
- 已安装 `lvm2`、`xfsprogs`、`e2fsprogs` 与 `parted` 工具。
- 已确认文件系统类型：`blkid` 显示 `TYPE="xfs"` 或 `TYPE="ext4"`。
- 扩容前磁盘使用率应小于 90%，否则先执行 OPS-SRV-004 清理。

## 5 操作步骤

**步骤 1：确认云盘或物理盘已扩容。**

- 操作：`lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT`。
- 预期结果：磁盘总容量与云端规格一致，偏差应为 0；如未扩容，先在云控制台扩容。

**步骤 2：备份 fstab 与 LVM 元数据。**

- 操作：`cp -a /etc/fstab /etc/fstab.bak.$(date +%F)`，`vgcfgbackup -f /root/vgmeta.$(date +%F).bak`。
- 预期结果：备份文件存在；`ls -l /etc/fstab.bak.*` 可见。

**步骤 3：查看现有分区、PV、VG 与 LV。**

- 操作：`blkid`，`pvs`，`vgs`，`lvs -o lv_name,vg_name,lv_size,fs_type,mount_point`。
- 预期结果：确认目标 LV 与文件系统类型；VG 剩余空间应为 0 或小于 10 GB。

**步骤 4：扩展分区表（非 LVM 或分区未占满时）。**

- 操作：`parted /dev/vda print`，`parted /dev/vda resizepart <分区号> 100%`。
- 预期结果：分区大小与磁盘大小一致，偏差应小于 1 MB；`parted print` 显示新容量。

**步骤 5：扩展物理卷 PV。**

- 操作：`pvresize /dev/vda3`。
- 预期结果：`pvs` 显示 PV 大小与分区大小一致；VG 剩余空间应大于扩容目标值。

**步骤 6：扩展逻辑卷 LV。**

- 操作：`lvextend -L +50G -r /dev/vgdata/lvdata`，或 `lvextend -l +100%FREE /dev/vgdata/lvdata`。
- 预期结果：`lvs` 显示 LV 大小增加指定容量；`-r` 参数自动扩文件系统时应注意第 7 步。

**步骤 7：在线扩展文件系统。**

- 操作：XFS 用 `xfs_growfs /data`；ext4 用 `resize2fs /dev/vgdata/lvdata` 或 `resize2fs /data`。
- 预期结果：`df -h /data` 显示容量与 LV 大小一致；XFS 扩容后 `xfs_info /data` 显示新容量。

**步骤 8：验证挂载点与文件系统完整性。**

- 操作：`df -h`，`mount | grep /data`，`xfs_db -c 'sb 0' -r /dev/vgdata/lvdata`（XFS 可选）。
- 预期结果：挂载点容量与扩容后容量一致；`mount` 显示文件系统类型正确。

**步骤 9：检查 fstab 并验证重启挂载。**

- 操作：`cat /etc/fstab`，确认 UUID 与文件系统类型正确；如需改用 `UUID=`，执行 `blkid` 获取新 UUID。
- 预期结果：`findmnt --verify` 无错误；重启后 `df -h` 容量仍正确。

**步骤 10：验证业务服务与写入测试。**

- 操作：`systemctl status mysqld`，`redis-cli ping`，`dd if=/dev/zero of=/data/testfile bs=1M count=100` 后删除。
- 预期结果：服务状态 `active`；Redis 返回 `PONG`；测试文件写入成功且删除后空间恢复。

## 6 验证方法

- 对比 `lsblk`、`lvs` 与 `df -h` 三处容量，三者偏差应小于 1%。
- 执行 `df -h` 确认挂载点可用容量大于等于扩容目标值。
- 重启主机后再次执行 `df -h`，确认挂载与容量正常。
- 检查 MySQL、Redis、Docker 与 Kubernetes Pod 状态均为正常。

## 7 回滚/恢复方法

- 若扩容后容量异常，先停止写入业务，执行 `df -h` 与 `lvs` 定位层级。
- 分区层回滚：`parted` 缩小分区前须先缩小文件系统，禁止直接缩小分区。
- LV 层回滚：`lvresize -L <原大小> /dev/vgdata/lvdata`，再按文件系统类型缩小。
- XFS 文件系统不支持缩小，须备份数据后重建文件系统再恢复。
- 恢复 `/etc/fstab` 备份后执行 `mount -a`，验证挂载正常。

## 8 异常处理

| 异常现象 | 处理方法 | 阈值/时限 |
| --- | --- | --- |
| `pvresize` 无空间 | 先扩展分区，再执行 `pvresize` | 30 分钟内处理 |
| `xfs_growfs` 报错 | 确认挂载点正确，改用设备名重试 | 15 分钟内处理 |
| `df` 容量未变 | 文件系统未扩，执行第 7 步 | 15 分钟内处理 |
| 重启后未挂载 | 检查 fstab UUID 与 `findmnt --verify` | 30 分钟内处理 |
| 扩容后服务异常 | 重启对应服务并查看日志 | 30 分钟内处理 |

## 9 注意事项

- XFS 与 ext4 扩容方式不同，禁止混用 `xfs_growfs` 与 `resize2fs`。
- 扩容期间禁止对同一文件系统执行写操作，MySQL 数据盘扩容前建议先备份。
- LVM 扩容顺序不可颠倒：分区 → PV → LV → 文件系统。
- 扩容前须确认云盘 IOPS 与吞吐未成为瓶颈，容量扩容不等于性能扩容。
- 扩容完成后须在 24 小时内更新容量台账与 Grafana 面板阈值。

## 10 执行记录模板

| 日期 | 主机名 | 磁盘设备 | 扩容前容量 | 扩容后容量 | 文件系统 | 挂载点 | 服务验证 | 执行人 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 | srv-db-01 | /dev/vda3 | 100 GB | 200 GB | xfs | /data | MySQL/Redis 正常 | 运维工程师 |
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- [OPS-SRV-001 Linux服务器日常巡检 SOP](./OPS-SRV-001-Linux服务器日常巡检.md)
- [OPS-SRV-002 Linux用户、用户组与权限管理 SOP](./OPS-SRV-002-Linux用户组与权限管理.md)
- [OPS-SRV-004 磁盘空间不足处理 SOP](./OPS-SRV-004-磁盘空间不足处理.md)
- [DB-014 数据库巡检 SOP](../04-DB数据库运维/DB-014-数据库巡检.md)
- [BKP-005 备份与灾备 SOP](../08-BKP备份与灾备/BKP-005-备份与灾备.md)

扩容完成后将记录归档至运维台账，扩容前后容量截图一并保存。
