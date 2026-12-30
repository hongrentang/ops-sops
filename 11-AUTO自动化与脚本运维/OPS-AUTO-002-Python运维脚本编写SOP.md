# OPS-AUTO-002 Python 运维脚本编写 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-AUTO-002 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 存放路径 | `11-AUTO自动化与脚本运维/OPS-AUTO-002-Python运维脚本编写SOP.md` |

---

## 1 目的

规范 Python 3 运维脚本（巡检、备份、MySQL/Redis 清理、API 调用、批量主机操作）的编写、依赖管理、测试与上线流程，避免 `pip install --user` 污染、硬编码密码、未处理异常、并发与幂等缺失导致生产事故。基线环境：Python 3.11+、venv、Rocky 9 / Ubuntu 22.04。

## 2 适用范围

适用于 `/opt/ops/python/` 下的运维脚本与小工具，含 `requests`、`pymysql`、`redis`、`paramiko`、`fabric` 等库；不适用于 Web 应用、Ansible 模块开发。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 编制人（运维工程师） | 编写、测试、维护 `requirements.txt` 与虚拟环境 |
| 审核人（运维主管） | 评审危险操作（删库、批量重启、truncate）、批准上线 |
| 执行人 | 在维护窗口执行并记录 |
| 值班工程师 | 监控退出码与日志、处理失败 |

## 4 前置条件

- **账号**：`root` 或 `ops` 运维账号；脚本以该账号运行，文件属主一致。
- **工具**：Python 3.11+、`venv`、`pip`、`ruff` 或 `flake8`、`pytest`、`mypy`（可选）。
- **备份**：修改已上线脚本前备份；涉及删数据、重启服务前先备份（OPS-BKP-002 / OPS-AUTO-005）。
- **变更单**：生产脚本上线/修改走 OPS-REL-001。
- **窗口**：批量删数据、重启服务脚本须在维护窗口、双人复核执行。

## 5 操作步骤

### 步骤 1：创建项目结构与虚拟环境

- **目的**：隔离依赖，避免污染系统 Python。
- **操作**：

```bash
sudo mkdir -p /opt/ops/python/disk_check && sudo chown -R ops:ops /opt/ops/python
cd /opt/ops/python/disk_check
python3.11 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
```

- **预期结果**：`.venv` 已创建，`which python` 指向 `.venv/bin/python`。

### 步骤 2：编写脚本骨架与配置

- **目的**：统一日志、异常、退出码与配置来源。
- **操作**：

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""磁盘巡检脚本 V1.0 作者: 运维工程师 日期: 2026-12-03"""
import argparse, logging, os, shutil, sys
from pathlib import Path

LOG_FILE = Path(os.getenv("OPS_LOG", "/var/log/ops/disk_check_py.log"))
ALERT_THRESH = 80   # >80% 告警
CRIT_THRESH = 90    # >90% 严重

def setup_logging():
    LOG_FILE.parent.mkdir(parents=True, exist_ok=True)
    logging.basicConfig(level=logging.INFO,
        format="%(asctime)s %(levelname)s %(message)s",
        handlers=[logging.FileHandler(LOG_FILE, encoding="utf-8"),
                  logging.StreamHandler(sys.stdout)])
```

- **预期结果**：日志同时写文件与 stdout；阈值常量集中定义。

### 步骤 3：实现参数解析与前置校验

- **目的**：错误参数在危险操作前拦截。
- **操作**：

```python
def parse_args():
    p = argparse.ArgumentParser(description="磁盘使用率检查")
    p.add_argument("--mount", default="/data", help="挂载点，默认 /data")
    p.add_argument("--dry-run", action="store_true", help="仅打印不告警")
    return p.parse_args()

def main():
    args = parse_args()
    if not Path(args.mount).is_dir():
        logging.error("挂载点不存在: %s", args.mount); return 3
    ...
```

- **预期结果**：参数错误退出码 2，挂载点不存在退出码 3。

### 步骤 4：编写业务逻辑（阈值量化）

- **目的**：量化告警，避免误判。
- **操作**：

```python
def check_mount(mount: str) -> int:
    total, used, free = shutil.disk_usage(mount)
    pct = used / total * 100
    logging.info("%s 使用率 %.1f%%", mount, pct)
    if pct >= CRIT_THRESH: return 10
    if pct >= ALERT_THRESH: return 1
    return 0

if __name__ == "__main__":
    sys.exit(main())
```

- **预期结果**：≥90% 返回 10（严重），≥80% 返回 1（告警），否则 0。

### 步骤 5：异常处理与幂等控制

- **目的**：单点异常不导致整脚本崩溃；重复执行结果一致。
- **操作**：

```python
try:
    code = check_mount(args.mount)
except OSError as exc:
    logging.exception("检查失败"); code = 3
# 幂等: 写文件用临时文件 + os.replace 原子替换
tmp = Path(str(target) + ".tmp"); tmp.write_text(content, encoding="utf-8"); os.replace(tmp, target)
```

- **预期结果**：`OSError` 等异常被捕获并记录堆栈；文件写入原子化。

### 步骤 6：固定依赖版本

- **目的**：保证可复现构建。
- **操作**：

```bash
pip freeze > requirements.txt
# requirements.txt 示例:
# requests==2.32.3
# pymysql==1.1.1
# redis==5.0.8
```

- **预期结果**：`requirements.txt` 全部带 `==` 固定版本。

### 步骤 7：静态检查与单元测试

- **目的**：上线前发现风格与逻辑错误。
- **操作**：

```bash
ruff check . && ruff format --check .
pytest -q tests/
python3 -m py_compile disk_check.py
```

- **预期结果**：`ruff` 无 error；`pytest` 全部通过（含 79%/81%/91% 边界用例）。

### 步骤 8：上线与定时配置

- **目的**：脚本可调度、可追溯。
- **操作**：

```bash
sudo install -m 0755 -o root -g root disk_check.py /usr/local/bin/ops-disk-check.py
sudo cp disk-check-py.service disk-check-py.timer /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now disk-check-py.timer
```

- **预期结果**：服务 `active`，timer 已启用；脚本以 `.venv/bin/python` 解释器或 shebang `#!/usr/bin/env python3` 运行并验证解释器版本。

### 步骤 9：生产验证与评审

- **目的**：确认生产行为一致。
- **操作**：手动执行一次，检查日志与退出码；运维主管在变更单签字。

- **预期结果**：退出码符合预期，日志无 ERROR，变更单关闭。

## 6 验证方法

```bash
/opt/ops/python/disk_check/.venv/bin/python /usr/local/bin/ops-disk-check.py --mount /data; echo "退出码: $?"
pytest -q /opt/ops/python/disk_check/tests/
ruff check /opt/ops/python/disk_check/
systemctl status disk-check-py.timer --no-pager
```

## 7 回滚/恢复方法

```bash
sudo cp -a /usr/local/bin/ops-disk-check.py.bak.2026-12-30 /usr/local/bin/ops-disk-check.py
sudo systemctl disable --now disk-check-py.timer
# 恢复依赖: source .venv/bin/activate && pip install -r requirements.txt.bak
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| `ModuleNotFoundError` | 确认用 `.venv/bin/python`，`pip install -r requirements.txt` |
| 密码硬编码泄露 | 改用环境变量 `MYSQL_PWD` 或 `0600` 密钥文件，`os.environ` 读取 |
| 并发重入 | 用 `filelock` 或 `flock` 锁 `/var/lock/<脚本>.lock` |
| 中文乱码 | 文件头 `# -*- coding: utf-8 -*-`，`open(..., encoding="utf-8")` |
| 退出码被吞 | `sys.exit(main())`，不要在 `main` 里直接 `return` 后漏传 |

## 9 注意事项

- 禁止 `pip install --user`、禁止系统 Python 直接 `pip install`；必须用 venv。
- 危险操作（删库、批量重启）必须 `--dry-run` 演练并双人复核。
- 密码、Token 不硬编码；日志不打印明文密码。
- 依赖升级须升版本号并回归测试；日志保留 ≥ 30 天。

## 10 执行记录模板

| 执行人 | 执行时间 | 主机 | 脚本编号/版本 | 结果（成功/失败） | 异常描述 | 审批人 |
|---|---|---|---|---|---|---|
|  | 2026-12-30 10:00 |  | OPS-AUTO-002 / V1.0 |  |  | 运维主管 |

## 11 相关 SOP 链接

- OPS-AUTO-001 Shell 脚本编写与规范 SOP
- OPS-AUTO-003 Ansible 自动化部署 SOP
- OPS-AUTO-004 自动化巡检脚本 SOP
- OPS-AUTO-005 自动化备份脚本 SOP
- OPS-DB-001 MySQL 日常巡检 SOP
- OPS-REL-001 变更申请与审批流程 SOP
