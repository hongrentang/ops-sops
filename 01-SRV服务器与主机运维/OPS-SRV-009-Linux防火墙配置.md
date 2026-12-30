# OPS-SRV-009 Linux防火墙firewalld/iptables配置 SOP
## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SRV-009 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
## 1 目的

规范 Linux 主机防火墙（firewalld 与 iptables/nftables）的配置、变更与验证流程。
确保仅开放业务必需端口，防止未授权访问影响 MySQL 8.0、Redis 7、Docker 与 Kubernetes 1.29 服务。
统一 Rocky Linux 9 与 Ubuntu 22.04 两类主机的防火墙基线，减少安全审计与入侵风险。
## 2 适用范围

- 适用系统：Rocky Linux 9（firewalld）、Ubuntu 22.04（iptables/nftables 与 UFW）。
- 适用主机：物理机、虚拟机、云主机及 Docker/Kubernetes 1.29 节点。
- 适用端口：SSH（22）、HTTP/HTTPS（80/443）、MySQL（3306）、Redis（6379）等。
- 不适用：云厂商安全组、Kubernetes NetworkPolicy、主机级 SELinux 策略。
- 变更范围：新增/删除端口、服务、区域（zone）、富规则（rich rule）与默认策略。
## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 编制变更单、执行配置、验证端口连通性并记录结果 |
| 运维主管 | 审批 P0 变更、确认端口清单与回滚方案 |
| 安全工程师 | 审核防火墙基线、复核扫描结果并给出整改意见 |
| 应用负责人 | 提供业务端口清单，确认变更窗口内服务可达 |
| 值班工程师 | 变更后 24 小时内值守，处理 SSH 断连与业务超时 |
## 4 前置条件

- 已取得 root 或 sudo 权限，SSH 备用会话保持登录状态。
- 已确认当前防火墙状态：`firewall-cmd --state` 或 `iptables -L -n -v`。
- 已准备端口清单：来源 IP、目的端口、协议、业务用途与到期时间。
- 已备份现有规则：`firewall-cmd --list-all` 与 `iptables-save > /root/iptables.bak`。
- 已确认管理通道：除 22 端口外保留至少一个带外或跳板机访问路径。
- 变更窗口已审批，Prometheus/Grafana 监控告警处于正常状态。
## 5 操作步骤
### 5.1 Rocky 9：检查 firewalld 状态

- 命令：`systemctl status firewalld` 与 `firewall-cmd --state`。
- 预期结果：服务为 `active (running)`，状态输出 `running`，启动耗时不超过 30 秒。
### 5.2 Rocky 9：查看默认区域与已开放端口

- 命令：`firewall-cmd --get-default-zone` 与 `firewall-cmd --list-all`。
- 预期结果：默认区域为 `public`，已开放端口数量不超过变更单清单数量。
### 5.3 Rocky 9：开放业务端口（运行时与永久）

- 命令：`firewall-cmd --permanent --add-service=http` 与 `firewall-cmd --permanent --add-port=3306/tcp`。
- 预期结果：两条命令均返回 `success`，`--list-all` 中可看到对应服务与端口。
### 5.4 Rocky 9：重载并验证永久规则

- 命令：`firewall-cmd --reload` 后执行 `firewall-cmd --list-ports`。
- 预期结果：重载在 10 秒内完成，3306/tcp 仍存在，SSH 22/tcp 未被删除。
### 5.5 Ubuntu 22.04：检查 iptables/nftables 规则

- 命令：`iptables -L -n -v` 与 `nft list ruleset`。
- 预期结果：INPUT 链默认策略为 `DROP` 或 `ACCEPT` 与基线一致，规则条数不超过 50 条。
### 5.6 Ubuntu 22.04：放行 SSH 并开放业务端口

- 命令：`iptables -A INPUT -p tcp --dport 22 -j ACCEPT` 与 `iptables -A INPUT -p tcp --dport 443 -j ACCEPT`。
- 预期结果：新增规则位于 ACCEPT 之前，`iptables -L` 可见，SSH 会话不中断。
### 5.7 Ubuntu 22.04：保存 iptables 规则

- 命令：`apt install -y iptables-persistent` 后执行 `iptables-save > /etc/iptables/rules.v4`。
- 预期结果：保存文件行数与 `iptables -S` 输出一致，重启后规则自动恢复。
### 5.8 限制来源 IP 与设置默认拒绝

- 命令（firewalld）：`firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.0.0.0/8" port port="6379" protocol="tcp" accept'`。
- 预期结果：Redis 6379 仅允许 10.0.0.0/8 访问，外部探测 6379 超时超过 3 秒。
- 命令（iptables）：`iptables -A INPUT -p tcp --dport 6379 -s 10.0.0.0/8 -j ACCEPT`。
- 预期结果：非白名单来源访问 6379 返回超时，DROP 计数在 60 秒内增长不少于 1 次。
### 5.9 验证连通性与监控告警

- 命令：`ss -tlnp`、`curl -I https://example.com` 与 `nc -vz 127.0.0.1 3306`。
- 预期结果：监听端口与防火墙放行端口一致，3306 连接在 2 秒内成功。
- 检查 Grafana 面板：防火墙丢包率与 SSH 登录失败数 5 分钟内无异常突增。
## 6 验证方法

- 执行 `firewall-cmd --list-all` 或 `iptables -S`，逐项核对端口与来源 IP。
- 从白名单外 IP 探测 3306、6379，应超时或拒绝，耗时不超过 5 秒。
- 从白名单内 IP 探测 22、80、443、3306，应在 2 秒内建立连接。
- 重启主机后再次检查规则，确认永久规则未丢失。
- 检查 `journalctl -u firewalld` 与 `dmesg | grep -i iptables`，错误日志为 0 条。
## 7 回滚/恢复方法

- firewalld 回滚：`firewall-cmd --permanent --remove-service=http` 后 `firewall-cms --reload`（注意命令拼写为 `firewall-cmd --reload`）。
- iptables 回滚：执行备份文件 `iptables-restore < /root/iptables.bak`，确认 `iptables -L` 恢复。
- 紧急恢复 SSH：`firewall-cmd --permanent --add-service=ssh` 后重载；或 `iptables -F INPUT` 清空链后重新放行 22。
- 回滚后复测 SSH、MySQL、Redis 连通性，全部在 2 秒内成功方可关闭变更单。
## 8 异常处理

| 异常现象 | 可能原因 | 处理方法 |
|---|---|---|
| SSH 断连无法登录 | 22 端口未放行或默认 DROP | 通过跳板机或带外执行 `firewall-cmd --add-service=ssh` |
| 端口开放但仍不通 | 规则顺序错误、DROP 在 ACCEPT 前 | 调整规则顺序，将 ACCEPT 移至 DROP 之前 |
| 重启后规则丢失 | 未加 `--permanent` 或未保存 | 补充永久规则并执行 `firewall-cmd --reload` |
| Docker 端口映射失效 | firewalld 与 Docker 链冲突 | 设置 `firewalld` 管理 Docker 链或改用 iptables 后端 |
| 6379 外网可达 | 富规则未生效或来源未限制 | 复核 `--list-rich-rules` 并删除多余开放端口 |
## 9 注意事项

- 严禁在唯一 SSH 会话中删除 22 端口规则，操作前保持备用会话。
- MySQL 3306、Redis 6379 默认仅对内网白名单开放，禁止对 `0.0.0.0/0` 放行。
- 变更后必须执行 `--reload`，仅运行时规则重启后会丢失。
- Kubernetes 1.29 节点需保留 kubelet（10250）、etcd（2379）与 NodePort（30000–32767）端口。
- 每月复核一次防火墙基线，临时端口到期后 24 小时内删除。
## 10 执行记录模板

| 日期 | 执行人 | 主机/IP | 操作内容 | 端口/规则 | 验证结果 | 回滚信息 | 备注 |
|---|---|---|---|---|---|---|---|
| 2026-12-30 | 运维工程师 |  |  |  | 通过/不通过 |  |  |
## 11 相关 SOP 链接

- [OPS-SRV-012 Linux系统补丁与软件包升级 SOP](OPS-SRV-012-系统补丁与软件包升级.md)
- [OPS-SRV-011 系统日志查看、轮转与清理 SOP](OPS-SRV-011-系统日志管理.md)
- [OPS-DB-014 MySQL 8.0 主从复制配置 SOP](../04-DB数据库运维/DB-014-MySQL主从复制配置.md)
- [OPS-BKP-005 备份策略与恢复演练 SOP](../08-BKP备份与灾备/BKP-005-备份策略与恢复演练.md)
