# OPS-SRV-012 Linux系统补丁与软件包升级 SOP
## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SRV-012 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每月/安全公告后 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
## 1 目的

规范 Rocky Linux 9 与 Ubuntu 22.04 系统补丁与软件包升级流程，确保安全补丁及时应用。
保障 MySQL 8.0、Redis 7、Docker 与 Kubernetes 1.29 组件兼容，避免升级导致服务中断。
统一升级窗口、测试与回滚方法，降低内核与 glibc 升级风险。
## 2 适用范围

- 适用系统：Rocky Linux 9（dnf）、Ubuntu 22.04（apt）。
- 适用软件：系统内核、glibc、OpenSSL、systemd、MySQL 8.0、Redis 7、Docker、containerd。
- 适用主机：生产、测试与预发布环境，Kubernetes 1.29 节点需单独排期。
- 不适用：应用层代码升级、数据库大版本升级（MySQL 8.0 → 8.4）与中间件主版本变更。
- 变更范围：安全补丁、次要版本升级与紧急 CVE 修复。
## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 评估补丁、执行升级、验证服务并记录版本清单 |
| 运维主管 | 审批 P0 变更，确认窗口与回滚负责人 |
| 安全工程师 | 提供 CVE 清单，评估严重等级（CVSS ≥ 7.0 优先） |
| 应用负责人 | 确认应用兼容性，参与升级后冒烟测试 |
| 值班工程师 | 变更窗口内值守，30 分钟内处理服务异常 |
## 4 前置条件

- 已取得 root 或 sudo 权限，确认 `dnf` 或 `apt` 命令可用。
- 已在测试机验证同一补丁集：升级耗时不超过 60 分钟，服务全部恢复。
- 已完成全量备份：系统快照、MySQL 全备与 Redis RDB，备份验证可恢复。
- 已确认升级清单：`dnf check-update --security` 或 `apt list --upgradable`。
- 已确认磁盘余量：根分区使用率低于 70%，升级空间不少于 10 GB。
- 变更窗口已审批，Prometheus/Grafana 监控告警正常。
## 5 操作步骤
### 5.1 Rocky 9：查看待升级安全补丁

- 命令：`dnf check-update --security` 与 `dnf updateinfo list --security`。
- 预期结果：待升级安全包数量明确，CVSS ≥ 7.0 的包已单独标记。
### 5.2 Ubuntu 22.04：查看待升级软件包

- 命令：`apt update` 后执行 `apt list --upgradable` 与 `apt changelog` 抽查关键包。
- 预期结果：`apt update` 在 60 秒内完成，待升级包数量与清单一致。
### 5.3 升级前备份与快照

- 命令：`dnf list installed > /root/dnf-before.txt` 或 `dpkg --get-selections > /root/dpkg-before.txt`。
- 预期结果：备份文件行数与当前已安装包数量一致，云快照创建时间已记录。
### 5.4 Rocky 9：执行安全升级

- 命令：`dnf upgrade --security -y`，内核升级时保留旧内核不删除。
- 预期结果：升级在 30 分钟内完成，退出码为 0，`dnf list installed` 版本已更新。
### 5.5 Ubuntu 22.04：执行安全升级

- 命令：`apt upgrade -y` 与 `apt autoremove -y`（仅清理无用包，保留旧内核）。
- 预期结果：升级在 30 分钟内完成，`apt list --upgradable` 输出为空或仅剩非安全包。
### 5.6 升级 MySQL 8.0 与 Redis 7 小版本

- 命令：`dnf upgrade mysql-server redis` 或 `apt upgrade -y mysql-server redis`。
- 预期结果：服务重启后 `mysql --version` 与 `redis-server --version` 显示新版本。
- 验证：`systemctl status mysqld redis` 为 active，连接测试在 2 秒内成功。
### 5.7 升级 Docker 与 containerd

- 命令：`dnf upgrade docker-ce containerd.io` 或 `apt upgrade -y docker-ce containerd`。
- 预期结果：`docker --version` 与 `containerd --version` 更新，现有容器自动恢复。
### 5.8 重启服务与主机（如需）

- 命令：`needrestart -r` 或 `dnf needs-restarting` 检查是否需重启。
- 预期结果：如需重启，在窗口内执行 `reboot`，主机在 5 分钟内恢复 SSH。
### 5.9 升级后冒烟验证

- 命令：`curl -I http://127.0.0.1`、`mysql -e "SELECT 1"` 与 `redis-cli ping`。
- 预期结果：HTTP 返回 200，MySQL 返回 1，Redis 返回 `PONG`，全部在 5 秒内完成。
- 检查 Grafana：CPU、内存、磁盘与服务可用率 30 分钟内无异常。
## 6 验证方法

- 执行 `dnf list installed` 或 `dpkg -l`，核对关键包版本与升级单一致。
- 检查 `systemctl status`：sshd、mysqld、redis、docker 均为 active。
- 执行 `uname -r` 确认内核版本，如升级内核则与新版本一致。
- 检查 `journalctl -p err --since "1 hour ago"`，错误条数不超过 5 条。
- 连续观察 24 小时：服务重启次数为 0，Prometheus 告警无新增 P0。
## 7 回滚/恢复方法

- Rocky 9 回滚：`dnf downgrade <包名>-<旧版本>`，内核回滚为 `grubby --set-default` 指向旧内核。
- Ubuntu 回滚：`apt install <包名>=<旧版本>`，内核回滚为编辑 GRUB 默认项。
- 服务回滚：`systemctl stop` 后恢复备份的配置文件，再 `systemctl start`。
- 数据回滚：恢复升级前 MySQL 全备与 Redis RDB，验证 `SELECT COUNT(*)` 一致。
- 回滚后复测冒烟用例，全部通过方可关闭变更单。
## 8 异常处理

| 异常现象 | 可能原因 | 处理方法 |
|---|---|---|
| 升级后 SSH 断连 | glibc 或内核升级不兼容 | 回滚 glibc 并重启，或通过带外恢复旧内核 |
| MySQL 启动失败 | 配置语法或版本不兼容 | 检查 `mysqld --verbose --help` 并回滚小版本 |
| Docker 容器异常退出 | containerd 版本跳跃 | 回滚 Docker 与 containerd 至升级前版本 |
| 升级中断断电 | 网络或电源故障 | 重新执行 `dnf upgrade` 或 `apt upgrade` 续升 |
| 补丁未生效 | 仅升级未重启 | 执行 `needrestart` 检查并按需重启主机 |
## 9 注意事项

- 内核与 glibc 升级必须先在测试机验证，生产升级保留至少 2 个旧内核版本。
- MySQL 8.0、Redis 7 升级前必须全备，备份后随机抽查 1 个库表数据量。
- Kubernetes 1.29 节点升级前需先升级 kubelet，再升级 kubeadm，顺序不可颠倒。
- 每月常规升级与安全公告后紧急升级分开排期，紧急升级窗口不超过 4 小时。
- 升级后 48 小时内禁止再次升级内核，避免叠加故障难以定位。
## 10 执行记录模板

| 日期 | 执行人 | 主机/IP | 系统 | 升级内容 | 升级前版本 | 升级后版本 | 验证结果 |
|---|---|---|---|---|---|---|---|
| 2026-12-30 | 运维工程师 |  | Rocky 9/Ubuntu 22.04 |  |  |  | 通过/不通过 |
## 11 相关 SOP 链接

- [OPS-SRV-009 Linux防火墙firewalld/iptables配置 SOP](OPS-SRV-009-Linux防火墙配置.md)
- [OPS-SRV-010 定时任务crontab/systemd timer管理 SOP](OPS-SRV-010-定时任务管理.md)
- [OPS-SRV-011 系统日志查看、轮转与清理 SOP](OPS-SRV-011-系统日志管理.md)
- [OPS-BKP-005 备份策略与恢复演练 SOP](../08-BKP备份与灾备/BKP-005-备份策略与恢复演练.md)
