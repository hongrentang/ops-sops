# OPS-SRV-014 服务器上线初始化加固 SOP

| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-SRV-014 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 新服务器上线时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

规范新服务器交付上线的初始化与安全加固流程，确保主机在接入生产环境前完成账号、网络、防火墙、补丁、监控与备份配置，消除默认口令与开放端口等高危风险。
本 SOP 适用于所有新购或重装服务器，目标是将上线准备时间控制在 2 小时以内，并使安全基线检查通过率达到 100%。

## 2 适用范围

- Rocky Linux 9 与 Ubuntu 22.04 物理机、虚拟机及云主机。
- 承载 MySQL 8.0、Redis 7、Docker、Kubernetes 1.29 节点或 Web 服务的主机。
- 不适用于已在生产运行超过 30 天的主机；此类主机按 OPS-SRV-013 内核升级 SOP 及定期巡检执行。
- 嵌入式、工控及第三方托管设备除外，由设备厂商负责初始化。

## 3 角色与职责

| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 执行初始化、加固、基线检查并提交执行记录 |
| 运维主管 | 审核加固结果与上线申请，批准服务器投产 |
| 应用/DB 负责人 | 确认业务端口、数据目录与备份策略需求 |

## 4 前置条件

- 已取得服务器资产编号、IP、网关、DNS 与 root 初始口令，并登记资产台账。
- Rocky 9 / Ubuntu 22.04 最小化镜像已就绪，磁盘容量不低于 100 GB，内存不低于 8 GB。
- 已准备 SSH 公钥、sudo 账号、业务端口清单及 Prometheus/Grafana 监控接入信息。
- 已确认变更窗口与回滚联系人，业务方已书面确认上线时间。

## 5 操作步骤

以下步骤按顺序执行，每步完成后核对预期结果再进入下一步。

### 5.1 记录资产信息并设置主机名

**操作/命令：** `hostnamectl set-hostname <主机名>`（Rocky 9）；`sudo hostnamectl set-hostname <主机名>`（Ubuntu 22.04），并核对 `/etc/hosts`。
**预期结果：** `hostname` 输出与资产台账一致，格式为 `srv-<环境>-<序号>`，无空格与中文。

### 5.2 配置时区、时间同步与 Locale

**操作/命令：** `timedatectl set-timezone Asia/Shanghai`；`chronyc sources`（Rocky 9）或 `timedatectl status`（Ubuntu 22.04）。
**预期结果：** 时区为 Asia/Shanghai，NTP 同步状态为同步，时钟偏差 ≤ 1 秒。

### 5.3 更新系统补丁并重启确认

**操作/命令：** Rocky 9：`dnf -y update`；Ubuntu 22.04：`sudo apt update && sudo apt upgrade -y`。
**预期结果：** 补丁安装无报错，可用更新数清零，`uptime` 显示正常运行。

### 5.4 创建运维账号并配置 sudo 与 SSH 公钥

**操作/命令：** `useradd -m -s /bin/bash ops`；`usermod -aG wheel ops`（Rocky 9）或 `sudo usermod -aG sudo ops`（Ubuntu 22.04）；将公钥写入 `/home/ops/.ssh/authorized_keys` 并设置权限 600。
**预期结果：** ops 可免密登录并执行 `sudo -l` 验证，目录权限 700、文件权限 600。

### 5.5 加固 SSH：禁用 root 与密码登录

**操作/命令：** 编辑 `/etc/ssh/sshd_config`：`PermitRootLogin no`、`PasswordAuthentication no`、`PubkeyAuthentication yes`、`Port 22`；重启：`systemctl restart sshd`（Rocky 9）或 `sudo systemctl restart ssh`（Ubuntu 22.04）。
**预期结果：** 新开终端用密钥登录成功，root 密码登录失败，`sshd -t` 无语法错误。

### 5.6 配置防火墙仅开放必要端口

**操作/命令：** Rocky 9：`firewall-cmd --permanent --add-service=ssh` 并按业务开放 3306/6379/6443 等；Ubuntu 22.04：`sudo ufw allow 22/tcp && sudo ufw enable`。
**预期结果：** `firewall-cmd --list-all` 或 `sudo ufw status` 仅显示批准端口，未批准端口从外网不可达。

### 5.7 配置 fail2ban 与自动安全更新

**操作/命令：** `dnf install -y fail2ban`（Rocky 9）或 `sudo apt install -y fail2ban`（Ubuntu 22.04）；`systemctl enable --now fail2ban`；Rocky 9：`dnf install -y dnf-automatic` 并 `systemctl enable --now dnf-automatic.timer`。
**预期结果：** `systemctl status fail2ban` 为 active，SSH 爆破锁定阈值 ban 次数 ≥ 5 次/10 分钟。

### 5.8 配置磁盘、Swap 与系统极限参数

**操作/命令：** `free -h`；`sysctl -w vm.swappiness=10`；编辑 `/etc/security/limits.d/ops.conf` 设置 `* soft nofile 65536` 与 `* hard nofile 65536`。
**预期结果：** Swap ≤ 内存的 50%，`ulimit -n` ≥ 65536，`df -h` 根分区使用率 ≤ 80%。

### 5.9 安装并接入 Prometheus Node Exporter 与日志采集

**操作/命令：** 解压 node_exporter 至 `/usr/local/bin`，创建 systemd 服务并 `systemctl enable --now node_exporter`；验证 `curl http://127.0.0.1:9100/metrics | head`。
**预期结果：** Node Exporter 监听 9100，Prometheus 目标状态为 UP，Grafana 面板数据延迟 ≤ 60 秒。

### 5.10 执行安全基线自检并归档

**操作/命令：** `sudo dnf install -y Lynis`（Rocky 9）或 `sudo apt install -y lynis`（Ubuntu 22.04）；`sudo lynis audit system --quick`；核对口令过期（`chage -l ops`）与历史命令保留。
**预期结果：** Lynis hardening index ≥ 75，root 口令过期 ≤ 90 天，检查报告归档至 `/var/log/ops/`。

## 6 验证方法

- 用 ops 密钥登录、sudo、SSH 密码登录失败三项实测全部通过。
- 防火墙从外网仅能访问批准端口，扫描未开放端口返回 filtered/closed。
- Node Exporter 在 Prometheus 中状态 UP，Grafana CPU/内存/磁盘面板有数据。
- `systemctl --failed` 无失败服务，`journalctl -p err --since today` 无致命错误。

## 7 回滚/恢复方法

- SSH 或防火墙误配置导致锁定时，使用 BMC/IPMI 或云厂商控制台以 root 重新登录，恢复 `sshd_config` 与防火墙默认规则后重启服务。
- 账号/权限异常时，控制台执行 `usermod -aG wheel/sudo ops` 并恢复 `.ssh` 权限 700/600。
- 补丁导致服务异常时，按发行版包管理回退上一版本并重启验证；无法恢复则重装镜像重走本 SOP。

## 8 异常处理

- 无法 SSH 登录：检查 22 端口、sshd 状态与 authorized_keys 权限，必要时用控制台修复。
- 时钟偏差 > 1 秒：重启 chronyd/systemd-timesyncd 并检查 NTP 源可达性。
- Lynis 评分 < 75：逐项整改高危项，复测后方可上线，运维主管复核签字。

## 9 注意事项

- 全程禁止共享 root 口令，初始口令首次登录后立即更换并妥善保管。
- 禁止在未确认业务端口清单前开放 3306、6379、6443 等数据端口至公网。
- 加固后务必保留一条已验证的密钥登录会话，避免在唯一会话中修改 SSH 配置。

## 10 执行记录模板

| 日期 | 主机/IP | 执行人 | 系统版本 | 加固项完成数 | 基线评分 | 上线结论 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 | 示例：10.0.0.11 | 张三 | Rocky 9.4 | 10/10 | 82 | 通过 |

## 11 相关 SOP 链接

- [OPS-SRV-013 内核升级 SOP](OPS-SRV-013-内核升级.md)
- [OPS-SRV-015 服务器下线 SOP](OPS-SRV-015-服务器下线.md)
- [OPS-SRV-016 服务器性能基线采集与分析 SOP](OPS-SRV-016-服务器性能基线采集与分析.md)
