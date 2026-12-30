# OPS-SRV-002 Linux用户、用户组与权限管理 SOP

| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-SRV-002 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用环境 | Rocky Linux 9 / Ubuntu 22.04，MySQL 8.0、Redis 7、Docker、Kubernetes 1.29、Prometheus/Grafana |

## 1 目的

本 SOP 规定 Linux 用户、用户组、sudo 权限与文件权限的创建、变更与回收流程，确保最小权限原则。
通过规范化管理避免权限滥用、账号共用与权限遗留，降低主机被入侵后扩散的风险。
所有账号变更须有审批单与执行记录，临时账号有效期应小于 7 天，到期自动回收。

## 2 适用范围

- 适用 Rocky Linux 9 与 Ubuntu 22.04 的物理机、云主机与虚拟机。
- 适用运维人员、开发人员、DBA 与自动化脚本账号的创建与变更。
- 适用用户组、sudo、SSH 登录、目录所有权与 ACL 权限管理。
- 适用 MySQL 8.0、Redis 7、Docker 与 Kubernetes 1.29 宿主机账号。
- 本 SOP 不包含 AD/LDAP 域账号与云 IAM 账号管理，相关事项见第 11 节。

## 3 角色与职责

| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 按审批单执行账号创建、变更与回收，填写执行记录。 |
| 运维主管 | 审批账号申请，审核权限变更与回收结果。 |
| 系统管理员 | 维护 sudoers、SSH 配置与系统级权限。 |
| DBA | 申请与管理 MySQL、Redis 相关宿主机账号与目录权限。 |
| 申请人 | 提供账号信息并在到期后确认回收。 |

## 4 前置条件

- 已获得运维主管或系统管理员审批单，包含用户名、主组、附加组、sudo 级别与有效期。
- 已备份 `/etc/passwd`、`/etc/shadow`、`/etc/group`、`/etc/sudoers` 与 `/etc/sudoers.d/`。
- 已确认 `sudo -l` 可用，当前账号具备创建用户与修改权限的能力。
- 已准备强密码，密码长度应大于等于 12 位，含大小写字母、数字与特殊字符。
- 已知目标目录与服务账号，如 `mysql`、`redis`、`docker` 等。

## 5 操作步骤

**步骤 1：备份账号与权限配置。**

- 操作：`cp -a /etc/passwd /etc/passwd.bak.$(date +%F)`，同理备份 `shadow`、`group`、`sudoers`。
- 预期结果：备份文件存在且时间戳为当日；`ls -l /etc/*.bak.*` 可见。

**步骤 2：创建用户组。**

- 操作：`groupadd -g 2001 ops`；检查 `getent group ops`。
- 预期结果：GID 为 2001 且唯一；组名与审批单一致。

**步骤 3：创建用户并设置主组与附加组。**

- 操作：`useradd -m -u 2001 -g ops -G docker -s /bin/bash zhangsan`。
- 预期结果：UID 为 2001，主组为 `ops`；`id zhangsan` 显示附加组 `docker`；家目录 `/home/zhangsan` 已创建。

**步骤 4：设置密码与密码过期策略。**

- 操作：`chage -M 90 -W 7 -I 3 zhangsan`，`passwd zhangsan`。
- 预期结果：密码最长有效期 90 天，过期前 7 天提醒；`chage -l zhangsan` 显示正确。

**步骤 5：配置 sudo 权限。**

- 操作：`visudo -f /etc/sudoers.d/ops`，写入 `zhangsan ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx`。
- 预期结果：`sudo -l -U zhangsan` 仅显示授权命令；`visudo -c` 校验通过。

**步骤 6：修改已有用户的主组或附加组。**

- 操作：`usermod -aG docker zhangsan`，`usermod -g ops zhangsan`（更换主组前先确认家目录所有权）。
- 预期结果：`id zhangsan` 显示变更后组信息；重新登录后生效。

**步骤 7：设置目录所有权与权限。**

- 操作：`chown -R zhangsan:ops /data/app`，`chmod 750 /data/app`，`setfacl -m u:zhangsan:rwx /data/app`。
- 预期结果：`ls -ld /data/app` 显示所有者与权限 750；`getfacl /data/app` 显示 ACL 规则。

**步骤 8：检查 UID/GID 冲突与重复账号。**

- 操作：`getent passwd | awk -F: '$3<1000 || $3>60000' | head`，`awk -F: '{print $3}' /etc/passwd | sort -n | uniq -d`。
- 预期结果：无重复 UID；系统账号 UID 应小于 1000，普通用户 UID 应大于等于 1000。

**步骤 9：禁用或删除用户。**

- 操作：`usermod -L zhangsan`，`usermod -s /sbin/nologin zhangsan`；删除时用 `userdel -r zhangsan`。
- 预期结果：禁用后 `passwd -S zhangsan` 显示 `L`；删除后 `id zhangsan` 报错且家目录已清理。

**步骤 10：验证登录与权限。**

- 操作：以新账号 SSH 登录，执行 `whoami`、`groups`、`sudo -n systemctl status nginx`。
- 预期结果：登录成功，`whoami` 为目标用户名；sudo 命令可无密码执行且状态正常。

## 6 验证方法

- 执行 `id <用户名>`、`groups <用户名>`、`chage -l <用户名>`，确认与审批单一致。
- 以目标账号实际登录一次，验证 SSH、sudo 与目录读写权限。
- 执行 `visudo -c`、`getfacl <目录>`，确认配置无语法错误。
- 检查 `/etc/passwd`、`/etc/group` 无重复 UID/GID。

## 7 回滚/恢复方法

- 恢复备份：`cp -a /etc/passwd.bak.<日期> /etc/passwd`，同理恢复 `shadow`、`group`、`sudoers`。
- 恢复后执行 `visudo -c` 并重启 `sshd`：`systemctl restart sshd`（Ubuntu 用 `ssh`）。
- 若误改主组，用 `usermod -g <原组> <用户>` 恢复并重新 `chown` 家目录。
- 若误删用户，从备份恢复 `/etc/passwd` 与 `/etc/shadow` 后重新创建用户与家目录。
- 回滚后重新执行步骤 10 验证，确认登录与权限恢复。

## 8 异常处理

| 异常现象 | 处理方法 | 阈值/时限 |
| --- | --- | --- |
| 用户名或 UID 重复 | 更换未占用 UID，重新创建 | 15 分钟内处理 |
| sudo 配置语法错误 | 执行 `visudo -c` 定位，恢复备份文件 | 10 分钟内处理 |
| 无法 SSH 登录 | 检查 `usermod -s /bin/bash` 与 `passwd -u` | 15 分钟内处理 |
| 权限不足无法写目录 | 检查 ACL 与属组，执行 `chmod 750` | 30 分钟内处理 |
| 临时账号未回收 | 到期后执行 `usermod -L` 并删除 | 到期后 24 小时内 |

## 9 注意事项

- 禁止共用 `root` 账号登录，生产环境应通过 `sudo` 提权。
- 密码不得通过明文邮件传递，首次登录后应立即修改密码。
- sudo 权限应遵循最小化原则，默认不授予 `ALL=(ALL) ALL`。
- 删除用户前须确认其运行的服务、定时任务与 Docker 容器已停止。
- 账号变更后须在 24 小时内更新账号台账。

## 10 执行记录模板

| 日期 | 主机名 | 操作类型 | 用户名 | UID/GID | 附加组 | sudo 级别 | 有效期 | 执行人 | 审核人 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 | srv-web-01 | 创建 | zhangsan | 2001/2001 | docker | 单命令 | 90 天 | 运维工程师 | 运维主管 |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- [OPS-SRV-001 Linux服务器日常巡检 SOP](./OPS-SRV-001-Linux服务器日常巡检.md)
- [OPS-SRV-003 Linux磁盘扩容与文件系统扩容 SOP](./OPS-SRV-003-Linux磁盘扩容与文件系统扩容.md)
- [OPS-SRV-004 磁盘空间不足处理 SOP](./OPS-SRV-004-磁盘空间不足处理.md)
- [DB-014 数据库巡检 SOP](../04-DB数据库运维/DB-014-数据库巡检.md)
- [BKP-005 备份与灾备 SOP](../08-BKP备份与灾备/BKP-005-备份与灾备.md)

账号变更完成后将记录归档至运维台账，临时账号到期自动提醒回收。
