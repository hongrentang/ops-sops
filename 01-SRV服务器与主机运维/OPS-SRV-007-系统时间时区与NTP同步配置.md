# OPS-SRV-007 系统时间、时区与 NTP 同步配置 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SRV-007 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

统一 Rocky Linux 9 与 Ubuntu 22.04 的系统时间、时区与 NTP 同步标准，保障日志、证书、MySQL 8.0 与 Redis 7 数据一致性。目标为时区为 Asia/Shanghai，NTP 偏移 ≤ 100ms，chronyd/systemd-timesyncd 服务自动运行。

## 2 适用范围

- 适用于 Rocky Linux 9（chronyd）与 Ubuntu 22.04（systemd-timesyncd 或 chrony）。
- 适用于新建主机、时区错误、NTP 失步与时钟漂移 ≥ 1 秒的场景。
- 适用于 MySQL、Redis、Kubernetes 1.29 节点与 Prometheus/Grafana 主机。
- 不适用于 Windows 主机，相关主机按 Windows 时间服务规范执行。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 配置时区、NTP 服务器、同步服务与自启动 |
| 运维主管 | 审批生产主机时间回拨与 NTP 源变更 |
| DBA | 确认 MySQL `time_zone` 与日志时间一致 |
| 值班人员 | 监控 NTP 偏移告警并通报 |

## 4 前置条件

- 已获得 root 或 sudo 权限，可执行 `timedatectl` 与 `chronyc`。
- 已确认 NTP 源可达：`ping -c 3 ntp.aliyun.com` 或 `ntp.ntsc.ac.cn`。
- 已确认业务时区为 Asia/Shanghai（UTC+8），证书与日志均按此标准。
- 已备份原时区：`timedatectl` 输出与 `/etc/localtime` 软链接状态。

## 5 操作步骤

### 步骤 1：查看当前时间与时区
- 操作：执行 `timedatectl` 与 `date`，记录 Time zone、NTP service 与偏移。
- 预期结果：若时区非 Asia/Shanghai 或 NTP 为 inactive，进入后续配置。

### 步骤 2：设置时区为 Asia/Shanghai

- 操作：执行 `sudo timedatectl set-timezone Asia/Shanghai`，再执行 `date`。
- 预期结果：输出 `CST` 且日期为北京时间，`/etc/localtime` 指向 `Asia/Shanghai`。

### 步骤 3：开启硬件时钟同步

- 操作：执行 `sudo timedatectl set-local-rtc 0`，并执行 `timedatectl` 确认 RTC in local TZ 为 no。
- 预期结果：硬件时钟使用 UTC，避免双系统时间偏差 ≥ 1 小时。

### 步骤 4：Rocky 9 配置 chronyd

- 操作：编辑 `/etc/chrony.conf`，设置 `server ntp.aliyun.com iburst` 与 `server ntp.ntsc.ac.cn iburst`，执行 `systemctl restart chronyd`。
- 预期结果：`chronyc tracking` 显示 Leap status 为 Normal，Offset 绝对值 ≤ 100ms。

### 步骤 5：Ubuntu 配置 timesyncd 或 chrony

- 操作：优先执行 `sudo timedatectl set-ntp true`；若偏移 > 100ms，安装 chrony 并按第 4 步配置后 `systemctl enable --now chrony`。
- 预期结果：`timedatectl` 显示 NTP service 为 active，`chronyc sources` 状态为 `^`。

### 步骤 6：设置 NTP 自启动

- 操作：执行 `systemctl enable --now chronyd`（Rocky）或 `systemctl enable --now systemd-timesyncd`（Ubuntu）。
- 预期结果：`systemctl is-enabled` 返回 enabled，重启后自动同步。

### 步骤 7：手动同步一次验证

- 操作：Rocky 执行 `chronyc makestep 1.0`；Ubuntu 执行 `systemd-timesyncd` 后等待 30 秒，执行 `date` 与 `timedatectl`。
- 预期结果：时间与 `date -d @$(date +%s)` 一致，偏移 ≤ 50ms。

### 步骤 8：校准 MySQL 与 Redis 时间

- 操作：MySQL 执行 `SELECT @@global.time_zone, NOW();`；Redis 执行 `TIME`，对比系统时间。
- 预期结果：MySQL 为 `+08:00` 且 NOW 与系统时间差 ≤ 2 秒，Redis TIME 差 ≤ 2 秒。

### 步骤 9：配置 Grafana 与 Prometheus 告警

- 操作：在 Prometheus 增加 `node_time_offset_seconds` 告警，阈值 > 1 秒持续 5 分钟触发 P1。
- 预期结果：Grafana 面板可见偏移曲线，告警测试可触发并恢复。

## 6 验证方法

- 执行 `timedatectl`，时区为 Asia/Shanghai、NTP 为 active。
- 执行 `chronyc tracking`（或 `timedatectl show --property=NTPSynchronized`），同步状态为 yes。
- 执行 `date` 与 `hwclock --show` 对比，差值 ≤ 2 秒。
- MySQL 与 Redis 时间差 ≤ 2 秒，日志时间与系统时间一致。
- 重启主机后 3 分钟内自动同步，偏移 ≤ 100ms。

## 7 回滚/恢复方法

- 时区误改时执行 `timedatectl set-timezone <原时区>` 恢复。
- NTP 源失效时恢复备份 `/etc/chrony.conf`，执行 `systemctl restart chronyd`。
- 时间回拨导致服务异常时，先停 MySQL 与 Redis，再回拨后重启服务。
- 回滚后重新执行第 6 节验证，确认 10 分钟无偏移告警。

## 8 异常处理

- chronyd 启动失败：执行 `chronyc -n tracking` 与 `journalctl -u chronyd -n 50`，检查端口 123 UDP 是否被防火墙拦截。
- 偏移持续 > 1 秒：更换 NTP 源为 `ntp1.aliyun.com`，执行 `chronyc makestep` 后观察 5 分钟。
- 虚拟机时钟漂移：开启宿主机时间同步，虚拟机设置 `systemd-timesyncd` 为 enabled。
- MySQL 时区不一致：执行 `SET GLOBAL time_zone = '+08:00';` 并重启 mysqld 生效。

## 9 注意事项

- 禁止在业务高峰直接 `date -s` 回拨时间，优先用 NTP 平滑同步。
- 生产主机时间回拨前须 DBA 确认，避免事务与日志错乱。
- NTP 源至少配置 2 个，避免单点失效。
- 所有操作需记录前后偏移值与时区。

## 10 执行记录模板

| 日期 | 主机 | 系统 | 时区 | NTP 源 | 偏移（ms） | 执行人 | 审核人 |
|---|---|---|---|---|---|---|---|
| 2026-12-30 | srv-01 | Rocky 9 | Asia/Shanghai | ntp.aliyun.com | 23 | 张三 | 李四 |
|  |  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- OPS-SRV-005 CPU/内存占用过高排查与处理
- OPS-SRV-006 Linux 系统服务启停、重启与自启动配置
- OPS-SRV-008 SSH 密钥登录与免密登录
- OPS-DB-001 MySQL 8.0 日常巡检与慢查询处理
- OPS-MON-001 Prometheus/Grafana 监控部署
