# OPS-AUTO-001 Shell 脚本编写与规范 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-AUTO-001 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 存放路径 | `11-AUTO自动化与脚本运维/OPS-AUTO-001-Shell脚本编写与规范SOP.md` |

---

## 1 目的

统一 Shell 脚本的编写、评审、测试、上线与维护规范，避免因引号、退出码、路径、并发、幂等性等低级错误导致生产误删、服务中断。要求脚本在 Rocky Linux 9 / CentOS Stream 9（Bash 5.x）与 Ubuntu 22.04（Bash 5.1）上可运行，关键脚本在非交互 cron / systemd timer 环境下行为一致。

## 2 适用范围

适用于 `/usr/local/bin`、`/opt/scripts`、`/usr/local/sbin` 下的运维脚本，包括巡检、备份、清理、部署辅助、启停服务脚本；不适用于 Ansible Playbook、Python 脚本（见 OPS-AUTO-002、OPS-AUTO-003）及交互式临时命令。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 编制人（运维工程师） | 编写、测试、记录脚本版本与变更 |
| 审核人（运维主管） | 评审危险操作（`rm -rf`、覆盖、重启），批准上线 |
| 执行人 | 按 SOP 在维护窗口执行并记录 |
| 值班工程师 | 监控执行结果、处理失败告警 |

## 4 前置条件

- **账号**：`root` 或具备 `sudo` 的运维账号；脚本运行账号与文件属主一致。
- **工具**：Bash 5.x、`shellcheck`（建议 ≥ 0.9）、`shfmt`、`awk`、`sed`、`grep`、`find`、`rsync`；Ubuntu 用 `apt install shellcheck`，Rocky 用 `dnf install ShellCheck`。
- **备份**：修改已上线脚本前备份原文件（`cp -a script.sh script.sh.bak.$(date +%F)`）；涉及数据的脚本先做数据备份（OPS-BKP-002 / OPS-AUTO-005）。
- **变更单**：生产脚本上线/修改须走 OPS-REL-001 变更单。
- **窗口**：含重启服务、批量删除的脚本须在维护窗口执行，双人复核。

## 5 操作步骤

### 步骤 1：规划脚本用途与参数

- **目的**：明确输入、输出、退出码与幂等性。
- **操作**：

```bash
# 明确: 用途一句话、参数、环境变量、日志路径、退出码约定
# 退出码: 0 成功, 1 一般失败, 2 参数错误, 3 前置条件不满足, 10 业务失败
```

- **预期结果**：在脚本头注释中写清用途、作者、版本、用法示例。

### 步骤 2：编写脚本头与安全默认值

- **目的**：防止未定义变量、管道失败被掩盖、误用 `set -e` 陷阱。
- **操作**：

```bash
#!/usr/bin/env bash
# 用途: 磁盘检查示例  版本: V1.0  作者: 运维工程师  日期: 2026-12-30
set -Eeuo pipefail
IFS=$'\n\t'
readonly LOG_FILE="/var/log/ops/disk_check.log"
readonly ALERT_THRESH=80
readonly CRIT_THRESH=90
umask 022
```

- **预期结果**：脚本以 `#!/usr/bin/env bash` 开头；`set -Eeuo pipefail` 生效；常量用 `readonly`。

### 步骤 3：参数校验与前置检查

- **目的**：在危险操作前拦截错误参数与环境异常。
- **操作**：

```bash
if [[ $# -lt 1 ]]; then echo "用法: $0 <挂载点>" >&2; exit 2; fi
MOUNT_POINT=$1
[[ -d "$MOUNT_POINT" ]] || { echo "挂载点不存在: $MOUNT_POINT" >&2; exit 3; }
command -v df >/dev/null || exit 3
```

> 注：上例中变量名须与实际一致（`MOUNT_POINT`），评审时重点检查拼写。

- **预期结果**：参数错误退出码 2，前置条件不满足退出码 3，均输出到 stderr。

### 步骤 4：编写主逻辑，强制加引号与绝对路径

- **目的**：避免空格、通配符展开与 PATH 劫持。
- **操作**：

```bash
/usr/bin/df -P "$MOUNT_POINT" | awk 'NR==2 {gsub(/%/,"",$5); print $5}' \
  | while read -r USE; do
      if (( USE >= CRIT_THRESH )); then echo "CRITICAL: $MOUNT_POINT 使用率 ${USE}%"; exit 10; fi
      if (( USE >= ALERT_THRESH )); then echo "WARNING: $MOUNT_POINT 使用率 ${USE}%"; fi
    done
# 删除类操作示例(危险!先备份+确认):
# find "$MOUNT_POINT" -type f -mtime +30 -print -delete   # 先 -print 再 -delete
```

- **预期结果**：所有变量双引号包裹；外部命令用绝对路径或确认 PATH；`rm` 必须带 `-i` 或先 `ls` 列清单；`find ... -delete` 前先 `-print` 演练。

### 步骤 5：日志、锁与幂等控制

- **目的**：防并发重入、便于追溯。
- **操作**：

```bash
exec 9>"/var/lock/$(basename "$0").lock" || exit 3
flock -n 9 || { echo "已有实例在运行" >&2; exit 3; }
LOG_FILE="/var/log/ops/$(basename "$0").log"
mkdir -p "$(dirname "$LOG_FILE")"
log() { printf '[%s] %s\n' "$(date '+%F %T')" "$*" | tee -a "$LOG_FILE"; }
trap 'log "异常退出: 行 $LINENO, 状态 $?"' ERR
trap 'rm -f /var/lock/$(basename "$0").lock; exit 130' INT TERM
```

- **预期结果**：重复执行不产生重复数据（用 `flock -n` 防并发，删除/覆盖操作先检查目标是否存在）。

### 步骤 6：静态检查与格式化

- **目的**：上线前消除语法与风格问题。
- **操作**：

```bash
shellcheck -x --severity=warning script.sh
shfmt -w -i 2 -ci script.sh
bash -n script.sh
```

- **预期结果**：`shellcheck` 无 warning 以上问题；`bash -n` 退出码 0。

### 步骤 7：非生产环境测试

- **目的**：验证正常、异常、边界三种场景。
- **操作**：在测试机（Rocky 9 / Ubuntu 22.04 各一台）执行：正常参数、错误参数、目标不存在、磁盘 81% 与 91% 两种阈值，检查退出码与日志。

```bash
./script.sh /data; echo "退出码: $?"
./script.sh /nonexistent; echo "退出码: $?"
```

- **预期结果**：退出码与预期一致；日志含时间、主机、结果。

### 步骤 8：上线、登记与定时配置

- **目的**：使脚本可追溯、可调度。
- **操作**：

```bash
sudo install -m 0755 -o root -g root script.sh /usr/local/bin/ops-disk-check.sh
# systemd timer 优先于 crontab:
sudo cp disk-check.service disk-check.timer /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now disk-check.timer
```

- **预期结果**：脚本位于 `/usr/local/bin`，权限 0755，属主 root；定时任务已启用并登记到资产台账。

### 步骤 9：上线后验证与评审

- **目的**：确认生产行为与测试一致。
- **操作**：手动执行一次并查看 `journalctl -u disk-check.service` 与日志文件；运维主管在变更单中签字。

- **预期结果**：服务状态 `active`，日志无 ERROR，变更单关闭。

## 6 验证方法

```bash
shellcheck -x --severity=warning /usr/local/bin/ops-disk-check.sh && echo "检查通过"
bash -n /usr/local/bin/ops-disk-check.sh && echo "语法通过"
/usr/local/bin/ops-disk-check.sh /data; echo "退出码: $?"
systemctl status disk-check.timer --no-pager
```

检查项：退出码、日志时间戳、锁文件释放、阈值边界（80% 告警、90% 严重）。

## 7 回滚/恢复方法

```bash
# 恢复上一版本
sudo cp -a /usr/local/bin/ops-disk-check.sh.bak.2026-12-30 /usr/local/bin/ops-disk-check.sh
sudo systemctl disable --now disk-check.timer
sudo systemctl daemon-reload
# 若脚本误删数据: 按 OPS-BKP-004 / OPS-DB-003 恢复备份, 不得直接覆盖
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| `set -e` 下子 shell 退出码被吞 | 用 `pipefail` + `set -o pipefail`，检查管道末端退出码 |
| cron 下 `PATH` 不含 `/usr/local/bin` | 脚本头显式 `export PATH=/usr/local/sbin:/usr/local/bin:/usr/bin:/bin` |
| `rm -rf` 误删 | 强制先 `ls` 列清单并双人复核，优先用 `find -mtime +N -print` 演练 |
| 并发重入导致重复备份 | `flock -n` 锁，锁文件放 `/var/lock` |
| 变量未加引号导致分词 | `shellcheck` 强制检查 SC2086 |

## 9 注意事项

- 禁止在生产脚本中使用相对路径、`cd` 后裸 `rm *`、`eval`、未转义的 `$()` 嵌套。
- 含 `rm -rf`、覆盖、重启、truncate 的脚本必须在注释中标注 **危险**，并在维护窗口、双人复核后执行。
- 密码、Token 不得硬编码；用环境变量或 `0600` 权限的密钥文件。
- 日志保留 ≥ 30 天，轮转用 `logrotate`（见 OPS-SRV-011）。
- 修改脚本必须升版本号并同步更新本文档执行记录。

## 10 执行记录模板

| 执行人 | 执行时间 | 主机 | 脚本编号/版本 | 结果（成功/失败） | 异常描述 | 审批人 |
|---|---|---|---|---|---|---|
|  | 2026-12-30 10:00 |  | OPS-AUTO-001 / V1.0 |  |  | 运维主管 |

## 11 相关 SOP 链接

- OPS-AUTO-002 Python 运维脚本编写 SOP
- OPS-AUTO-003 Ansible 自动化部署 SOP
- OPS-AUTO-004 自动化巡检脚本 SOP
- OPS-AUTO-005 自动化备份脚本 SOP
- OPS-SRV-010 定时任务（crontab / systemd timer）管理 SOP
- OPS-REL-001 变更申请与审批流程 SOP
- OPS-BKP-002 服务器文件备份 SOP
