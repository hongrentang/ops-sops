# OPS-MON-005 Zabbix 部署与维护 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-MON-005 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Zabbix 6.4 / 7.0、MySQL 8.0、Linux Rocky/CentOS Stream 9 / Ubuntu 22.04、Windows Server 2019/2022 |

## 1 目的

规范 Zabbix Server、Agent、前端的部署、模板管理、升级与备份维护，保证主机与中间件指标采集与告警准确。

## 2 适用范围

适用于 Zabbix 监控平台新建、Agent 批量接入、模板导入、升级、备份恢复。不含触发器定义细节（OPS-MON-002）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 部署、接入、维护、备份 |
| 运维主管 | 审批升级与扩容 |
| DBA | 提供 MySQL 8.0 账号与备份 |

## 4 前置条件

- 账号：root / sudo；Zabbix Admin；MySQL 8.0 root；Windows Administrator。
- 工具：Zabbix 官方仓库、curl、MySQL 客户端。
- 备份：升级前备份 Zabbix 数据库（`mysqldump`）、`/etc/zabbix`、前端文件；保留 ≥30 天。
- 变更单：OPS-REL-001；窗口：工作日 10:00–16:00；升级与重启双人复核。

## 5 操作步骤

### 5.1 安装 MySQL 8.0 与 Zabbix 仓库

- 目的：准备数据库与软件源。
- 操作（Rocky/CentOS Stream 9）：

```bash
dnf install -y mysql-server
systemctl enable --now mysqld
rpm -Uvh https://repo.zabbix.com/zabbix/7.0/rhel/9/x86_64/zabbix-release-7.0-1.el9.noarch.rpm
dnf clean all
```

- 预期结果：MySQL 8.0 运行，Zabbix 仓库可用。

### 5.2 初始化数据库

- 目的：建库与导入 schema。
- 操作：

```bash
mysql -e "CREATE DATABASE zabbix CHARACTER SET utf8mb4; CREATE USER 'zabbix'@'localhost' IDENTIFIED BY '***'; GRANT ALL ON zabbix.* TO 'zabbix'@'localhost';"
zcat /usr/share/doc/zabbix-server-mysql/create.sql.gz | mysql -uzabbix -p zabbix
```

- 预期结果：`zabbix` 库表齐全，导入无报错。

### 5.3 安装并启动 Zabbix Server

- 目的：核心服务运行。
- 操作：

```bash
dnf install -y zabbix-server-mysql zabbix-frontend-php nginx
systemctl enable --now zabbix-server nginx
ss -tlnp | egrep ':(10051|80)\b'
```

- 预期结果：10051 与 80 监听，`systemctl status zabbix-server` 为 `active`。

### 5.4 配置前端与访问

- 目的：Web 可登录。
- 操作：配置 Nginx `server` 指向 Zabbix 前端目录，`systemctl reload nginx`；浏览器访问 `http://<ip>/zabbix`，默认 `Admin/zabbix` 登录后立即改密。
- 预期结果：登录成功，Dashboard 有数据。

### 5.5 安装 Linux Agent（zabbix_agent2）

- 目的：采集主机指标。
- 操作（被监控主机）：

```bash
dnf install -y zabbix-agent2
# 编辑 /etc/zabbix/zabbix_agent2.conf：Server=<zabbix-server-ip>, ServerActive=<zabbix-server-ip>, Hostname=<主机名>
systemctl enable --now zabbix-agent2
zabbix_agent2 -t agent.ping
```

- 预期结果：返回 `1`；Zabbix Web 中主机状态 `Available`。

### 5.6 安装 Windows Agent

- 目的：Windows 主机接入。
- 操作：Windows Server 2019/2022 安装 Zabbix Agent 2 MSI，配置 `Server`/`ServerActive`/`Hostname`，`Services.msc` 确认 `Zabbix Agent 2` 自启运行。
- 预期结果：Zabbix Web 中 Windows 主机 `Available`。

### 5.7 导入模板与关联主机

- 目的：开箱即用的采集项。
- 操作：Zabbix Web → Templates → Import，导入官方模板（如 Template OS Linux by Zabbix agent 2、MySQL by Zabbix agent）；将主机关联模板。
- 预期结果：Latest data 有 CPU、内存、磁盘数据，磁盘 >80% 触发器生效。

### 5.8 配置告警动作

- 目的：触发器发到人。
- 操作：配置 Media type（Email/短信/企业微信）、User 与 Actions（触发器 → 发送），测试发送。
- 预期结果：5 分钟内收到测试消息。

### 5.9 升级 Zabbix

- 目的：版本升级。
- 操作：备份数据库与配置 → 升级 MySQL（如需）→ 升级 Zabbix 包 → 按官方文档执行 schema 升级脚本 → 重启服务 → Web 验证。
- 预期结果：版本升级成功，历史数据保留，采集恢复 <10 分钟。

### 5.10 备份与保留

- 目的：可恢复。
- 操作：每日 `mysqldump zabbix | gzip > /backup/zabbix/$(date +%F).sql.gz`；配置与前端文件同步备份；保留 ≥30 天。
- 预期结果：最近备份 <24 小时。

## 6 验证方法

1. `systemctl status zabbix-server` 为 `active`，Web 可登录；
2. 抽查 3 台主机 Latest data 刷新 <5 分钟；
3. 测试告警已送达。

## 7 回滚/恢复方法

```bash
mysql -uzabbix -p zabbix < /backup/zabbix/<日期>.sql
cp -a /backup/zabbix/etc-zabbix/* /etc/zabbix/
systemctl restart zabbix-server nginx
```

升级回滚：恢复旧包版本与数据库备份后重启。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 主机 unavailable | 查 Agent 服务、10050 端口与防火墙 |
| 触发器不触发 | 查表达式与数据新鲜度，按 OPS-MON-002 |
| 磁盘 >90% | 清理 history/trends，扩容，按 OPS-SRV-004 |
| 前端 500 | `journalctl -u nginx`，查 PHP 错误日志 |

## 9 注意事项

- 升级前备份、走变更单、双人复核；Agent 账号最小权限；
- 磁盘 >80% 告警、>90% 处理；CPU/内存持续 >85% 5 分钟告警；
- 默认密码 `Admin/zabbix` 上线后立即修改。

## 10 执行记录模板

| 执行人 | 执行时间 | 主机/系统 | 操作类型（部署/升级/维护） | 版本 | 结果 | 异常 | 审批人 |
|---|---|---|---|---|---|---|---|
|  | 2026-12-30 10:00 |  |  |  |  |  |  |

## 11 相关 SOP 链接

- OPS-MON-001 监控体系日常巡检
- OPS-MON-002 告警规则新增与调整
- OPS-MON-003 告警分级与值班响应
- OPS-MON-004 Prometheus + Grafana 部署与维护
- OPS-DB-002 MySQL 备份（全量 / Binlog）
- OPS-REL-001 变更申请与审批流程
