# OPS-SEC-009 等保/合规检查 SOP
## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SEC-009 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 每季度 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

本规程规范网络安全等级保护（等保）三级与相关合规要求的季度自查，覆盖物理安全、网络安全、主机安全、应用与数据安全。检查目标是合规项通过率 ≥95%，高风险项整改率 = 100%，为公安机关测评与第三方审计提供完整证据。检查结果须与上季度对比，逾期未整改项自动升级为 P0。
## 2 适用范围

- Rocky Linux 9 与 Ubuntu 22.04 操作系统基线（CIS / STQC）。
- MySQL 8.0、Redis 7 的账号、审计与加密配置。
- Docker、Kubernetes 1.29 的镜像、RBAC 与网络策略。
- Prometheus、Grafana 的访问控制与告警留存。
- 机房、门禁、日志留存（≥6 个月）与备份（≥30 天）。
- 不适用于应用功能测试，功能测试按 QA 流程执行。
## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行基线扫描、配置核查与证据截图，填写检查表。 |
| 安全运维工程师 | 判定高风险项，确认整改有效性并签署结论。 |
| 运维主管 | 审核季度报告，批准整改计划与延期申请。 |
| DBA | 负责 MySQL 8.0 账号与审计合规确认。 |
| 外部测评机构 | 每年进行等保测评，季度自查为其输入。 |
## 4 前置条件

- 已获取最新等保三级测评细则与 CIS 基线版本（Rocky 9 / Ubuntu 22.04）。
- 扫描工具就绪：OpenSCAP、Lynis、MySQL Audit、kube-bench、kube-hunter。
- 已准备账号清单、补丁清单、日志留存与备份清单。
- 检查窗口为季度最后 1 周的非高峰时段（22:00–06:00）。
- Grafana、Prometheus 看板可用，证据目录 `/data/compliance/` 权限为 750。
## 5 操作步骤

### 5.1 准备基线与工具版本

- 操作：执行 `oscap --version`、`lynis show version`、`kube-bench --version`，记录版本并确认均在支持期内。
- 预期结果：工具版本均 ≤3 个月更新，过期工具不得用于正式检查。

### 5.2 主机基线扫描（Rocky 9 / Ubuntu 22.04）

- 操作：执行 `oscap xccdf eval --profile xccdf_org.ssgproject.content_profile_ospp /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml`（Ubuntu 改用 `ssg-ubuntu2204-ds.xml`）。
- 预期结果：基线通过率 ≥95%，FAIL 项 ≤5 项且均有整改单。

### 5.3 账号与口令合规核查

- 操作：执行 `awk -F: '$2==""{print $1}' /etc/shadow`、`chage -l root` 与 `grep -E 'PASS_MAX_DAYS|PASS_MIN_LEN' /etc/login.defs`。
- 预期结果：空口令账号 = 0 个，口令最长 90 天、最短 8 位，root 锁定或仅堡垒机可登。

### 5.4 防火墙与网络策略核查

- 操作：执行 `firewall-cmd --list-all`（Rocky 9）或 `ufw status verbose`（Ubuntu 22.04），并查 `iptables -L -n -v`。
- 预期结果：仅放行业务端口（≤10 个），22/3306/6379 均限白名单 IP，默认策略为 DROP。

### 5.5 MySQL 8.0 合规核查

- 操作：执行 `SELECT user,host FROM mysql.user;` 与 `SHOW VARIABLES LIKE '%audit%';`，核查 `validate_password` 强度。
- 预期结果：无 `%` 通配高权限账号，审计插件开启，口令强度为 HIGH，慢日志保留 ≥30 天。

### 5.6 Redis 7 合规核查

- 操作：执行 `redis-cli CONFIG GET requirepass`、`CONFIG GET bind` 与 `CONFIG GET protected-mode`。
- 预期结果：`requirepass` 已设（≥16 位），`bind` 仅内网 IP，`protected-mode yes`。

### 5.7 Docker 与 Kubernetes 合规核查

- 操作：执行 `kube-bench --min-age 0` 与 `docker images --format '{{.Repository}}:{{.Tag}}'`，核查镜像是否使用 latest 标签。
- 预期结果：kube-bench 通过率 ≥90%，latest 镜像 = 0 个，`privileged` 容器 = 0 个。

### 5.8 日志留存与备份核查

- 操作：执行 `find /var/log -type f -mtime +180 | wc -l` 与 `ls -lh /data/backup/ | head -20`，核对 Grafana 日志面板。
- 预期结果：日志留存 ≥6 个月，备份保留 ≥30 天且最近备份校验和匹配率 = 100%。

### 5.9 汇总报告与整改跟踪

- 操作：将全部证据打包为 `compliance-$(date +%YQ%q).tar.gz`，生成通过率统计并提交整改计划。
- 预期结果：报告包含合规项总数、通过率、高风险项与整改期限 4 项，高风险项期限 ≤15 天。

## 6 验证方法

- 随机抽查 10 项 FAIL，逐项复测通过率 = 100%。
- 用 `sha256sum -c compliance-manifest.sha256` 验证证据包完整性，匹配率 = 100%。
- 在 Grafana 查看 `node_systemd_unit_state`，确认审计与日志服务无异常重启 ≥7 天。
- 核对整改单：高风险项关闭率 = 100%，一般项关闭率 ≥95%。

## 7 回滚/恢复方法

- 基线加固误改服务时，用检查前快照回滚：`cp -a /etc/firewalld/firewalld.conf.bak /etc/firewalld/firewalld.conf` 并 `firewall-cmd --reload`。
- MySQL/Redis 配置误改时恢复 `my.cnf`/`redis.conf` 备份并重启服务，5 分钟内恢复。
- 检查导致业务中断时立即回滚并记录，重新预约检查窗口。

## 8 异常处理

| 异常现象 | 处理方法 |
|---|---|
| 基线通过率 <95% | 逐项整改，重新扫描至 ≥95% 后方可报送。 |
| 发现空口令或弱口令 | 立即锁定账号并强制改密，24 小时内闭环。 |
| 日志留存 <6 个月 | 补采归档并延长 logrotate，核对后重新计数。 |
| kube-bench 失败 >10 项 | 优先整改 RBAC 与网络策略，期限 ≤15 天。 |
| 备份校验失败 | 按 BKP-005 重新备份并验证，失败备份作废。 |

## 9 注意事项

- 检查期间禁止修改生产配置，确需修改须在检查后整改窗口执行。
- 证据截图须含主机名、日期与命令原文，不得剪裁关键信息。
- 检查结果仅对内通报，涉密项单独存放并设访问权限 640。
- 连续 2 季度同项未通过的，升级为 P0 并通报运维主管。
- 外部测评前 1 个月须完成本季度自查并整改完毕。

## 10 执行记录模板

| 检查季度 | 执行人 | 检查主机数 | 基线通过率 | 高风险项数 | 已整改数 | 证据归档路径 | 审核人 |
|---|---|---|---|---|---|---|---|
| 2026 Q4 | 运维工程师 |  |  |  |  |  | 运维主管 |

## 11 相关 SOP 链接

- [OPS-SEC-007 安全日志审计](./OPS-SEC-007-安全日志审计.md)
- [OPS-SEC-008 勒索病毒应急](./OPS-SEC-008-勒索病毒应急.md)
- [DB-014 数据库备份与恢复](../04-DB数据库运维/DB-014-数据库备份与恢复.md)
- [BKP-005 备份策略与验证](../08-BKP备份与灾备/BKP-005-备份策略与验证.md)
