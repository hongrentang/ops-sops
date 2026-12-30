# OPS-NET-008 交换机/路由器配置备份与恢复 SOP

| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-NET-008 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 每周 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

本规程规范核心交换机、汇聚交换机与路由器的运行配置（running-config）与启动配置（startup-config）备份、校验、异地归档与故障恢复流程，避免配置丢失、误改或设备更换后业务中断。

备份文件须可独立恢复，恢复后关键业务流量应在 30 分钟内恢复，配置差异检查时间不超过 10 分钟。

## 2 适用范围

适用于生产环境 H3C、华为、思科、Cisco Nexus 及锐捷等品牌二层/三层交换机和路由器设备，管理网段为 10.0.0.0/8 与 172.16.0.0/12。

适用于 Rocky Linux 9 / Ubuntu 22.04 运维跳板机、NFS 归档服务器与对象存储，备份数据保留 90 天，重大变更后保留 180 天。

不适用于防火墙策略备份（见 OPS-NET-007）、服务器操作系统镜像备份（见 BKP 类 SOP）。

## 3 角色与职责

| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 执行备份、校验、归档与恢复操作，填写执行记录 |
| 运维主管 | 审核备份完整性，批准恢复操作与重大变更 |
| 网络安全工程师 | 审核特权口令、SNMPv3 凭据与备份文件访问权限 |
| 业务负责人 | 确认恢复窗口，验收业务流量恢复情况 |

执行人须持有设备特权级账号，账号口令不少于 12 位且每 90 天更换一次。

## 4 前置条件

1. 已确认设备管理 IP 可达：`ping -c 3 <管理IP>` 丢包率 0%，延迟不超过 50 ms。
2. 运维跳板机 Rocky 9 / Ubuntu 22.04 已安装 `sshpass`、`tftp`、`sftp`、`diff`、`sha256sum`。
3. 备份目录 `/data/netbackup/` 已创建，磁盘可用空间不低于 20 GB，权限为 750。
4. 已获取设备型号、版本与序列号清单，清单更新时间不超过 7 天。
5. 已确认备份窗口不与业务高峰重叠，窗口时长预留 60 分钟，告警通道 Prometheus / Grafana 正常。

## 5 操作步骤

**步骤 1：登录设备并确认运行状态。**

```bash
ssh admin@<管理IP>
display version   # 华为/H3C 示例；思科用 show version
```

预期结果：登录成功，版本信息完整，CPU 利用率低于 80%，内存占用低于 85%，无硬件告警。

**步骤 2：导出运行配置。**

```bash
display current-configuration > /data/netbackup/<设备名>-running-20261230.txt
# 思科：show running-config | redirect /data/netbackup/<设备名>-running-20261230.txt
```

预期结果：文件大小不低于 10 KB，包含接口、路由、VLAN、ACL 全部条目，无 `Incomplete` 标记。

**步骤 3：导出启动配置。**

```bash
display saved-configuration > /data/netbackup/<设备名>-startup-20261230.txt
```

预期结果：文件与步骤 2 差异条目数不超过 5 条，如差异超限须记录原因并经运维主管确认。

**步骤 4：计算校验值并生成索引。**

```bash
sha256sum /data/netbackup/<设备名>-*-20261230.txt > /data/netbackup/<设备名>-sha256-20261230.txt
ls -lh /data/netbackup/ | tee /data/netbackup/index-20261230.txt
```

预期结果：SHA256 长度为 64 位十六进制，索引文件包含全部设备条目，条目数不少于当期设备总数。

**步骤 5：压缩与加密归档。**

```bash
tar -czf /data/netbackup/<设备名>-20261230.tar.gz -C /data/netbackup <设备名>-*-20261230.txt
gpg --symmetric --cipher-algo AES256 /data/netbackup/<设备名>-20261230.tar.gz
```

预期结果：加密文件后缀为 `.tar.gz.gpg`，大小不低于 5 KB，`gpg --list-packets` 可正常列出。

**步骤 6：异地同步至归档服务器。**

```bash
rsync -avz /data/netbackup/*.gpg backup@172.16.10.20:/archive/netbackup/
```

预期结果：传输成功，`rsync` 返回码为 0，异地文件 SHA256 与本地一致，传输时长不超过 10 分钟/台。

**步骤 7：配置差异比对。**

```bash
diff -u /data/netbackup/<设备名>-running-20261223.txt /data/netbackup/<设备名>-running-20261230.txt > /data/netbackup/<设备名>-diff-20261230.txt
```

预期结果：差异文件已生成；若差异条目超过 20 条，须逐条标注变更单号并在 24 小时内补录。

**步骤 8：执行恢复演练（每月一次）。**

```bash
# 在测试设备上执行
system-view
# 华为/H3C
startup saved-configuration backup /data/netbackup/<设备名>-startup-20261230.txt
# 思科
configure replace tftp://172.16.10.20/<设备名>-running-20261230.txt force
```

预期结果：配置加载成功，`display current-configuration` 与备份文件一致率 100%，演练时长不超过 30 分钟。

**步骤 9：清理过期备份。**

```bash
find /data/netbackup/ -name "*.gpg" -mtime +90 -delete
find /archive/netbackup/ -name "*.gpg" -mtime +180 -delete
```

预期结果：90 天以上本地文件与 180 天以上归档文件已清理，剩余文件数与保留策略一致。

**步骤 10：登记与告警确认。**

在 Prometheus / Grafana 备份面板确认 `netbackup_age_seconds` 指标小于 604800 秒（7 天），Grafana 面板状态为绿色。

预期结果：面板显示全部设备最新备份时间，告警条目为 0 条，执行记录已填写并提交审核。

## 6 验证方法

1. 随机抽取 2 台设备，用备份文件恢复至测试设备，接口状态与 VLAN 表一致率 100%。
2. 执行 `sha256sum -c` 校验，全部文件返回 `OK`，失败文件数 0。
3. 检查归档服务器文件数与本地一致，差异 0 台。
4. Grafana 面板 `netbackup_age_seconds` 最大值小于 604800 秒。
5. 抽查 1 份差异报告，条目数与实际变更单一致，误差 0 条。

## 7 回滚/恢复方法

1. 停止业务流量，记录当前 `display current-configuration` 作为回滚点。
2. 上传最近一份经校验的备份文件至设备 TFTP / SFTP 目录。
3. 执行配置加载命令（见步骤 8），等待设备自动重载，时长不超过 10 分钟。
4. 检查接口状态：`display interface brief`，Up 接口数与备份一致率 100%。
5. 检查路由表：`display ip routing-table`，默认路由与静态路由条目数与备份一致。
6. 业务负责人验收 Ping 与业务流量，恢复时长目标不超过 30 分钟。

## 8 异常处理

| 异常现象 | 处理方法 | 阈值/时限 |
| --- | --- | --- |
| SSH 登录超时 | 检查管理口连通性，切换 Console 口登录 | 5 分钟内定位 |
| 备份文件为空 | 重新导出并检查磁盘剩余空间不低于 20 GB | 15 分钟内重做 |
| SHA256 不一致 | 重新传输并比对，连续 2 次失败更换链路 | 30 分钟内解决 |
| 差异条目超过 20 条 | 核对变更单，补录差异说明并报备主管 | 24 小时内 |
| 恢复后接口 Down | 检查物理链路与光模块，`display transceiver` | 30 分钟内恢复 |

## 9 注意事项

1. 备份文件含特权口令与 SNMP 凭据，存放权限须为 750，访问人员不少于 2 人审批。
2. 每周备份不得跳过，连续 2 周缺失触发 P1 告警并通报运维主管。
3. 恢复操作前必须保存当前运行配置，禁止直接覆盖未备份设备。
4. 设备固件升级后须在 24 小时内重新备份，备份文件命名须含日期。
5. 加密口令存放于密码柜，禁止与备份文件存放在同一目录。

## 10 执行记录模板

| 日期 | 设备名称 | 设备型号 | 备份类型 | 文件大小 | SHA256 前 8 位 | 执行人 | 审核人 | 结果 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 | SW-CORE-01 | S6730-H48X6C | running+startup | 128 KB | a1b2c3d4 | 张三 | 李四 | 成功 |

## 11 相关 SOP 链接

- [OPS-NET-007 防火墙策略备份与恢复](OPS-NET-007-防火墙策略备份与恢复.md)
- [OPS-NET-009 端口与服务开放申请](OPS-NET-009-端口与服务开放申请.md)
- [OPS-NET-010 CDN 配置与缓存刷新](OPS-NET-010-CDN配置与缓存刷新.md)
- [OPS-DB-014 数据库版本升级](../04-DB数据库运维/OPS-DB-014-数据库版本升级.md)
- [OPS-BKP-005 数据备份与灾备演练](../08-BKP备份与灾备/OPS-BKP-005-数据备份与灾备演练.md)
