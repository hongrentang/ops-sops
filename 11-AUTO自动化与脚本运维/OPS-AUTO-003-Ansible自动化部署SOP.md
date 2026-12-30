# OPS-AUTO-003 Ansible 自动化部署 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-AUTO-003 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 存放路径 | `11-AUTO自动化与脚本运维/OPS-AUTO-003-Ansible自动化部署SOP.md` |

---

## 1 目的

规范 Ansible（基线 2.15+，Python 3.11）Playbook 的编写、测试、部署与回滚，使批量主机配置（Nginx、MySQL 8.0、Redis 7、Docker、用户/防火墙）幂等、可审计、可回滚。适用 Rocky 9 / Ubuntu 22.04，管理节点与被管节点均用 SSH 密钥免密（OPS-SRV-008）。

## 2 适用范围

适用于批量部署、配置下发、服务启停、补丁后配置收敛；不适用于单机临时命令（用 Shell/Python）、Kubernetes 内部编排（见 OPS-CLOUD-010）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 编制人（运维工程师） | 编写 Playbook、Inventory、变量，测试 |
| 审核人（运维主管） | 评审危险任务（`state: absent`、重启、覆盖），批准上线 |
| 执行人 | 在维护窗口执行并记录 |
| 值班工程师 | 监控 `recap` 结果、处理失败主机 |

## 4 前置条件

- **账号**：Ansible 管理账号 `ansible`（或 `root`），SSH 密钥免密；`sudo` 免密或带密码（`--ask-pass`）。
- **工具**：Ansible 2.15+、`ansible-lint`、`yamllint`、Git、SSH。
- **备份**：部署前对目标主机做配置备份（`archive` 模块或 `cp -a`）；数据类变更先做数据备份。
- **变更单**：生产 Playbook 执行走 OPS-REL-001。
- **窗口**：批量重启、覆盖配置须在维护窗口、双人复核。

## 5 操作步骤

### 步骤 1：安装 Ansible 并验证版本

- **目的**：统一管理节点环境。
- **操作**：

```bash
# Rocky 9:
sudo dnf install -y ansible-core
# Ubuntu 22.04:
sudo apt install -y python3-pip && pip3 install --user "ansible-core>=2.15"
ansible --version
ansible-lint --version
```

- **预期结果**：`ansible --version` 显示 core 2.15+。

### 步骤 2：创建项目结构与 Inventory

- **目的**：使 Playbook 可复用、可审计。
- **操作**：

```bash
mkdir -p /opt/ansible/{playbooks,roles,inventory,group_vars,host_vars}
cat > /opt/ansible/inventory/prod.ini <<'EOF'
[webservers]
web01 ansible_host=10.0.1.11
web02 ansible_host=10.0.1.12
[dbservers]
db01 ansible_host=10.0.2.11
EOF
```

- **预期结果**：目录结构完整；Inventory 按组划分，不写明文密码。

### 步骤 3：编写变量与 Playbook（幂等优先）

- **目的**：用模块而非 `shell`，保证幂等。
- **操作**：

```yaml
# playbooks/deploy_nginx.yml
- name: 部署 Nginx
  hosts: webservers
  become: true
  vars:
    nginx_port: 80
  tasks:
    - name: 安装 Nginx (Rocky)
      ansible.builtin.dnf:
        name: nginx
        state: present
      when: ansible_facts['os_family'] == 'RedHat'
    - name: 确保配置存在
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        owner: root
        mode: "0644"
      notify: 重载 Nginx
  handlers:
    - name: 重载 Nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

- **预期结果**：任务用 `dnf`/`template`/`service` 模块；危险任务（`state: absent`）加注释标注。

### 步骤 4：静态检查与语法检查

- **目的**：上线前消除 YAML 与逻辑错误。
- **操作**：

```bash
yamllint playbooks/deploy_nginx.yml
ansible-lint playbooks/deploy_nginx.yml
ansible-playbook --syntax-check playbooks/deploy_nginx.yml
```

- **预期结果**：三项检查退出码 0。

### 步骤 5：连通性测试

- **目的**：确认 SSH 与 sudo 可用。
- **操作**：

```bash
ansible all -i inventory/prod.ini -m ping
ansible webservers -i inventory/prod.ini -m ansible.builtin.setup -a "filter=ansible_facts['os_family']"
```

- **预期结果**：所有主机 `SUCCESS`，`ping: pong`。

### 步骤 6：Dry-run（不实际修改）

- **目的**：预演变更范围。
- **操作**：

```bash
ansible-playbook -i inventory/prod.ini playbooks/deploy_nginx.yml --check --diff
```

- **预期结果**：输出 `changed` 任务清单与 diff，确认无误删/误覆盖。

### 步骤 7：单机试点

- **目的**：先在一台非核心主机验证。
- **操作**：

```bash
ansible-playbook -i inventory/prod.ini playbooks/deploy_nginx.yml --limit web01 --diff
curl -s -o /dev/null -w "%{http_code}\n" http://web01/
```

- **预期结果**：`recap` 中 `ok`/`changed` 符合预期，`failed=0`；HTTP 200。

### 步骤 8：批量执行与监控

- **目的**：在维护窗口批量上线。
- **操作**：

```bash
ansible-playbook -i inventory/prod.ini playbooks/deploy_nginx.yml --forks 10 --diff
```

- **预期结果**：所有主机 `failed=0`；`--forks` 不超过主机数 / 3，避免雪崩。

### 步骤 9：验证、幂等复验与归档

- **目的**：确认重复执行无变化。
- **操作**：

```bash
ansible-playbook -i inventory/prod.ini playbooks/deploy_nginx.yml  # 第二次应全部 ok, changed=0
ansible all -i inventory/prod.ini -m shell -a "systemctl is-active nginx"
git add -A && git commit -m "deploy nginx V1.0"
```

- **预期结果**：第二次执行 `changed=0`；服务 `active`；Playbook 已提交 Git。

## 6 验证方法

```bash
ansible-playbook -i inventory/prod.ini playbooks/deploy_nginx.yml --check
ansible webservers -i inventory/prod.ini -m shell -a "nginx -t && systemctl is-active nginx"
```

## 7 回滚/恢复方法

```bash
# 用 Git 回退 Playbook 并重新执行:
git checkout HEAD~1 -- playbooks/deploy_nginx.yml
ansible-playbook -i inventory/prod.ini playbooks/deploy_nginx.yml --diff
# 或恢复备份配置:
ansible webservers -i inventory/prod.ini -m copy -a "src=/backup/nginx.conf.2026-12-30 dest=/etc/nginx/nginx.conf"
ansible webservers -i inventory/prod.ini -m shell -a "systemctl reload nginx"
```

## 8 异常处理

| 异常 | 处理 |
|---|---|
| `Permission denied (publickey)` | 检查 SSH 密钥与 `~/.ssh` 权限 0700，见 OPS-SRV-008 |
| `unreachable` | 检查网络、防火墙 22 端口、主机存活 |
| 任务 `changed` 每次都变 | 用 `template`/`copy` 替代 `shell`，加 `creates:` 或 `changed_when:` |
| `become` 密码错误 | 用 `--ask-become-pass` 或免密 sudo |
| 批量执行雪崩 | `--forks 5` 起步，关键任务加 `serial: 2` |

## 9 注意事项

- 密码、Token 用 Ansible Vault 加密：`ansible-vault encrypt group_vars/all.yml`。
- 危险任务（`state: absent`、`rm`、`reboot`）必须在维护窗口、双人复核，并先 `--check --diff`。
- Playbook 必须幂等：第二次执行 `changed=0`。
- 所有 Playbook 入 Git，执行记录含 commit hash。
- 日志用 `--start-at-task` / `-v` 定位失败任务。

## 10 执行记录模板

| 执行人 | 执行时间 | 主机/组 | Playbook / Git commit | 结果（成功/失败） | 异常描述 | 审批人 |
|---|---|---|---|---|---|---|
|  | 2026-12-30 10:00 | webservers | deploy_nginx.yml / abc1234 |  |  | 运维主管 |

## 11 相关 SOP 链接

- OPS-AUTO-001 Shell 脚本编写与规范 SOP
- OPS-AUTO-002 Python 运维脚本编写 SOP
- OPS-AUTO-004 自动化巡检脚本 SOP
- OPS-SRV-008 SSH 密钥登录配置与免密登录 SOP
- OPS-MID-001 Nginx 配置、重载与故障处理 SOP
- OPS-REL-001 变更申请与审批流程 SOP
