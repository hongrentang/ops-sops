# OPS-SRV-006 Linux 系统服务启停、重启与自启动配置 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-SRV-006 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

规范 Rocky Linux 9 与 Ubuntu 22.04 上 systemd 服务的启停、重启、重载与开机自启动配置，保障 MySQL 8.0、Redis 7、Docker、Kubernetes 1.29 等服务在发布、故障与重启后可自动恢复。目标为服务操作后 60 秒内状态正确，重启主机后服务自动拉起率 100%。

## 2 适用范围

- 适用于 Rocky Linux 9 与 Ubuntu 22.04 的 systemd 服务管理。
- 适用于 mysqld、redis-server、docker、kubelet、chronyd、sshd 等系统与业务服务。
- 适用于新建服务单元、修改自启动状态与故障恢复场景。
- 不适用于 init.d 旧脚本服务，相关服务需先迁移至 systemd。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 编写单元文件、启停服务、配置自启动 |
| 运维主管 | 审批生产服务重启与自启动变更 |
| DBA | 确认 MySQL、Redis 参数与重启窗口 |
| 开发 | 提供应用服务启动命令与健康检查地址 |

## 4 前置条件

- 已获得 root 或 sudo 权限，可执行 `systemctl` 与 `journalctl`。
- 已确认服务名称：`systemctl list-units --type=service | grep -i <关键字>`。
- 已备份原单元文件：`cp /etc/systemd/system/<服务>.service /root/backup/`。
- 已确认业务窗口，P0 服务重启需提前 30 分钟通知值班。

## 5 操作步骤

### 步骤 1：确认服务当前状态
- 操作：执行 `systemctl status <服务名> --no-pager` 与 `systemctl is-enabled <服务名>`。
- 预期结果：状态为 active（running）且自启动为 enabled；异常时记录 SubState 与 PID。

### 步骤 2：启动服务
- 操作：执行 `sudo systemctl start <服务名>`，等待 10 秒后执行 `systemctl status <服务名>`。
- 预期结果：状态变为 active（running），Main PID 不为 0，日志无报错。

### 步骤 3：停止服务
- 操作：执行 `sudo systemctl stop <服务名>`，等待 10 秒后执行 `systemctl is-active <服务名>`。
- 预期结果：返回 inactive，端口释放，执行 `ss -tlnp | grep <端口>` 无监听。

### 步骤 4：重启服务
- 操作：执行 `sudo systemctl restart <服务名>`，并执行 `journalctl -u <服务名> -n 50 --no-pager`。
- 预期结果：60 秒内恢复 active，日志显示 Started 且无 Failed 记录。

### 步骤 5：重载配置不重启进程
- 操作：修改配置后执行 `sudo systemctl reload <服务名>`；不支持 reload 时用 `daemon-reload` 后重启。
- 预期结果：PID 不变且配置生效，健康检查 10 秒内返回 200。

### 步骤 6：设置开机自启动
- 操作：执行 `sudo systemctl enable <服务名>`，并执行 `systemctl is-enabled <服务名>`。
- 预期结果：返回 enabled，`ls -l /etc/systemd/system/multi-user.target.wants/ | grep <服务名>` 有软链接。

### 步骤 7：取消开机自启动

- 操作：执行 `sudo systemctl disable <服务名>`，并执行 `systemctl is-enabled <服务名>`。
- 预期结果：返回 disabled，软链接已删除，手动 start 仍可启动。

### 步骤 8：新建或修改自定义服务单元

- 操作：编辑 `/etc/systemd/system/app.service`，填写 `ExecStart`、`Restart=on-failure`、`User` 后执行 `systemctl daemon-reload`。
- 预期结果：`systemd-analyze verify app.service` 无报错，`start` 后可正常运行。

### 步骤 9：验证重启主机后自动拉起

- 操作：`enable` 后执行 `sudo reboot`，主机上线后执行 `systemctl status <服务名>`。
- 预期结果：3 分钟内服务自动 active，业务健康检查返回 200。

### 步骤 10：配置失败自动重启策略

- 操作：编辑单元设置 `Restart=on-failure`、`RestartSec=5s`、`StartLimitBurst=5`，执行 `daemon-reload` 后重启。
- 预期结果：手动 `kill -9 <PID>` 后 5 秒内自动拉起，10 分钟内重启次数 ≤ 3 次。

## 6 验证方法

- 执行 `systemctl status <服务名>`，状态为 active（running）。
- 执行 `systemctl is-enabled <服务名>` 与目标值一致。
- 执行 `journalctl -u <服务名> --since "5 minutes ago"`，无 error、failed 记录。
- 执行 `ss -tlnp | grep <端口>`，端口处于 LISTEN。
- 业务健康检查返回 200，Prometheus 指标 `systemd_service_state` 为 1。

## 7 回滚/恢复方法

- 服务异常时执行 `systemctl stop` 后恢复备份单元文件，再 `daemon-reload` 与 `start`。
- 自启动误改时执行 `enable` 或 `disable` 恢复原状态。
- 自定义服务异常时执行 `disable --now app.service` 并删除单元文件后 `daemon-reload`。
- 回滚后重新执行第 6 节验证，确认连续 10 分钟无 Failed。

## 8 异常处理

- start 后立即 Failed：执行 `journalctl -u <服务名> -n 100` 查 `ExecStart` 路径与权限，修正后重试。
- enable 提示 unit file 不存在：先创建单元文件并 `daemon-reload`，再 enable。
- 服务启动但端口未监听：等待 30 秒后查日志，超时则检查防火墙与绑定地址。
- Restart 死循环：设置 `StartLimitIntervalSec=60` 与 `StartLimitBurst=3`，并先修复根因。

## 9 注意事项

- 生产 MySQL、Redis 重启前须 DBA 确认并备份数据。
- 修改单元文件后必须 `daemon-reload`，否则配置不生效。
- 禁止用 `chkconfig` 在新系统上替代 `enable/disable`。
- 重启 P0 服务前通知值班并记录执行时间。

## 10 执行记录模板

| 日期 | 主机 | 服务名 | 操作 | 自启动状态 | 结果 | 执行人 | 审核人 |
|---|---|---|---|---|---|---|---|
| 2026-12-30 | srv-01 | mysqld | restart / enable | enabled | active | 张三 | 李四 |
|  |  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- OPS-SRV-005 CPU/内存占用过高排查与处理
- OPS-SRV-007 系统时间、时区与 NTP 同步配置
- OPS-SRV-008 SSH 密钥登录与免密登录
- OPS-DB-001 MySQL 8.0 日常巡检与慢查询处理
- OPS-DB-002 Redis 7 持久化与主从配置
