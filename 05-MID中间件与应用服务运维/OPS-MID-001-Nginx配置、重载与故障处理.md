# OPS-MID-001 Nginx 配置、重载与故障处理

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-MID-001 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Nginx 1.24+（Rocky Linux 9 / CentOS Stream 9 / Ubuntu 22.04），反向代理、静态站点、负载均衡场景 |

## 1 目的

规范 Nginx 配置变更、平滑重载、启停与常见故障处理流程，确保配置变更不中断现有连接、故障可在 15 分钟内定位恢复，避免因误操作导致 502/503、站点不可达等生产事故。

## 2 适用范围

适用于生产与测试环境中 Nginx 作为 Web 服务器、反向代理、负载均衡（upstream）时的日常变更与故障处理；不适用于 Nginx 编译安装本身（见 OPS-MID-008 中间件版本升级）与 CDN 配置（见 OPS-NET-010）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 执行人（运维工程师） | 备份配置、编辑配置、语法检查、重载、验证、记录 |
| 审核人（运维主管 / 发布负责人） | 变更单审批、双人复核高风险变更、回滚决策 |
| 业务负责人 | 确认变更窗口、验收站点可用性 |

## 4 前置条件

- 账号：`root` 或具备 sudo 的运维账号（`sudo -l` 确认可执行 `systemctl`、`nginx -t`）。
- 工具：`curl`、`ss`、`journalctl`、文本编辑器（`vim`/`nano`）、`diff`。
- 备份：变更前备份整个配置目录与 `nginx -V` 输出；保留最近 10 个版本。
- 变更单：非紧急变更需走 OPS-REL-001 变更申请并审批；紧急故障可事后补单。
- 窗口：生产变更安排在维护窗口（建议凌晨 00:00–06:00）；重载（`reload`）不中断连接，`restart` 须在窗口内执行。
- 健康检查地址：确认各 upstream 后端健康检查 URL 及预期 HTTP 状态码。

## 5 操作步骤

### 5.1 备份当前配置与版本信息

- **目的**：变更异常时可一键回滚。
- **命令或操作**：
  ```bash
  sudo mkdir -p /etc/nginx/backup
  sudo cp -a /etc/nginx/nginx.conf /etc/nginx/backup/nginx.conf.$(date +%F_%H%M)
  sudo cp -a /etc/nginx/conf.d /etc/nginx/backup/conf.d.$(date +%F_%H%M)
  sudo nginx -V 2>&1 | tee /etc/nginx/backup/nginx-V.$(date +%F_%H%M).txt
  ```
- **预期结果**：备份目录中有时间戳文件，`ls -lh` 可见。

### 5.2 检查当前运行状态与监听端口

- **目的**：确认服务状态、worker 进程数、监听端口，避免在异常状态上叠加变更。
- **命令或操作**：
  ```bash
  sudo systemctl status nginx --no-pager
  ss -tlnp | grep -E ':80|:443'
  ps aux | grep '[n]ginx'
  ```
- **预期结果**：`Active: active (running)`；80/443 均在监听；有 1 个 master + 若干 worker。

### 5.3 修改配置（编辑 server / upstream / location）

- **目的**：按变更单实施配置调整。
- **命令或操作**：编辑 `/etc/nginx/conf.d/*.conf` 或 `nginx.conf` 中对应 `server` 块；修改后立即保存，不得直接在生产主配置上试错（先在测试机验证）。
- **预期结果**：文件已保存，`grep -n 'server_name\|proxy_pass' /etc/nginx/conf.d/*.conf` 可见改动。

### 5.4 语法检查（强制步骤）

- **目的**：防止错误配置导致 reload 失败或 worker 退出。
- **命令或操作**：
  ```bash
  sudo nginx -t
  ```
- **预期结果**：输出 `syntax is ok` 与 `test is successful`，退出码为 0。

### 5.5 平滑重载（优先使用 reload，勿用 restart）

- **目的**：使新配置生效且不中断已有连接。
- **命令或操作**：
  ```bash
  sudo systemctl reload nginx
  # 或：sudo nginx -s reload
  ```
- **预期结果**：命令无报错，`ps aux | grep '[n]ginx'` 中 master PID 不变、worker PID 滚动更新。

### 5.6 验证站点与 upstream 健康

- **目的**：确认变更未引入 502/504、证书与压缩等回归。
- **命令或操作**：
  ```bash
  curl -I http://127.0.0.1/
  curl -I https://域名/ -k --resolve 域名:443:127.0.0.1
  curl -s -o /dev/null -w '%{http_code} %{time_total}s\n' http://127.0.0.1/healthz
  sudo tail -n 50 /var/log/nginx/error.log
  ```
- **预期结果**：HTTP 200（或业务约定状态码），响应时间 < 2s，error.log 无新增 `error` 级别以上日志。

### 5.7 检查 SSL 证书有效期与文件权限

- **目的**：避免证书过期导致全站 HTTPS 故障。
- **命令或操作**：
  ```bash
  sudo openssl x509 -in /etc/nginx/ssl/server.crt -noout -dates -subject
  ls -l /etc/nginx/ssl/
  ```
- **预期结果**：`notAfter` 距今 > 30 天；私钥权限为 `600`，属主为 `root:root` 或 `nginx`。

### 5.8 检查磁盘与日志体积

- **目的**：防止日志写满磁盘拖垮 Nginx。
- **命令或操作**：
  ```bash
  df -h /var/log/nginx /var/cache/nginx
  du -sh /var/log/nginx/*
  sudo grep -E 'access_log|error_log' /etc/nginx/nginx.conf
  ```
- **预期结果**：磁盘使用率 < 80%（>80% 告警、>90% 立即处理，见 OPS-SRV-004）；日志轮转 `logrotate -d /etc/logrotate.d/nginx` 无错误。

### 固有步骤 5.9 重启场景（仅窗口内、reload 失败时）

- **目的**：worker 卡死时在窗口内彻底重启。
- **命令或操作**：
  ```bash
  sudo systemctl restart nginx
  sudo systemctl status nginx --no-pager
  ```
- **预期结果**：重启后 30 秒内恢复监听，站点验证通过。

### 5.10 填写执行记录并归档

- **目的**：留痕备查。
- **命令或操作**：按第 10 章模板填写，附 `nginx -t` 输出与 `curl` 验证截图/文本。
- **预期结果**：记录已提交至变更单/值班日志。

## 6 验证方法

1. `sudo nginx -t` 返回 `test is successful`。
2. `curl -I` 主站与各 vhost 均返回预期状态码，连续 5 次无失败。
3. `ss -tlnp` 确认 80/443 监听；`systemctl status nginx` 为 `active (running)`。
4. `tail -f /var/log/nginx/error.log` 观察 5 分钟无 `emerg/alert/crit`。
5. 若为 upstream 变更，逐个后端 `curl` 健康检查 URL 均 200。

## 7 回滚 / 恢复方法

1. 恢复备份配置：
   ```bash
   sudo cp -a /etc/nginx/backup/nginx.conf.YYYY-MM-DD_HHMM /etc/nginx/nginx.conf
   sudo cp -a /etc/nginx/backup/conf.d.YYYY-MM-DD_HHMM/. /etc/nginx/conf.d/
   sudo nginx -t && sudo systemctl reload nginx
   ```
2. 若 reload 后 worker 全退出：`sudo systemctl restart nginx`，再执行 `journalctl -u nginx -n 100 --no-pager` 定位。
3. 若端口被占用导致启动失败：`ss -tlnp | grep -E ':80|:443'` 查占用进程，按 OPS-MID-007 处理。
4. 回滚后重复第 6 章全部验证，业务负责人确认后关闭变更单。

## 8 异常处理

| 现象 | 可能原因 | 处理 |
|---|---|---|
| `nginx -t` 报 `bind() to 0.0.0.0:80 failed` | 端口被占 / 旧 worker 未退出 | `ss -tlnp` 查占用；`sudo systemctl stop nginx; sleep 2; sudo systemctl start nginx` |
| 502 Bad Gateway | upstream 后端宕机 / proxy_pass 写错 | `curl` 直连后端；检查 `proxy_pass` 与 `resolver`；看 error.log |
| 504 Gateway Timeout | 后端慢、超时配置过小 | 检查后端耗时；调大 `proxy_read_timeout`（默认 60s） |
| 证书错误 / 426 | 证书过期或路径错 | 重新签发/续期，`openssl x509 -dates` 验证 |
| reload 后不生效 | 改错文件 / include 未生效 | `nginx -T` dump 全量生效配置比对 |
| 高并发 499/500 | worker_connections / 文件句柄不足 | `ulimit -n` ≥ 65535；调大 `worker_connections` |

## 9 注意事项

- **永远先 `nginx -t` 再 reload**，生产上禁止直接 `restart` 除非窗口内且已备份。
- 修改 `worker_processes`、`worker_connections`、`keepalive_timeout` 等全局参数需评估 CPU 核数与并发基线。
- `proxy_set_header Host $host;`、`X-Real-IP`、`X-Forwarded-For` 漏配会导致后端取 IP 错误。
- 变更 `ssl_protocols` 时仅保留 TLSv1.2、TLSv1.3，关闭 SSLv3/TLSv1.0/1.1。
- 日志切分：生产建议 `access_log` 按天切分并配置 `logrotate`，保留 30 天。

## 10 执行记录模板

| 字段 | 内容 |
|---|---|
| 执行人 | |
| 时间 | YYYY-MM-DD HH:mm（开始）/ HH:mm（结束） |
| 主机 | 主机名 / IP |
| 变更单号 | |
| 操作类型 | 配置变更 / 重载 / 重启 / 故障处理 |
| 结果 | 成功 / 失败 / 已回滚 |
| 异常 | 现象与处理 |
| 审批 | 运维主管签字 |

## 11 相关 SOP 链接

- OPS-MID-002 Tomcat / Java 应用服务启停
- OPS-MID-007 应用服务端口占用与进程僵死处理
- OPS-MID-008 中间件版本升级
- OPS-SRV-004 磁盘空间不足处理
- OPS-SRV-011 系统日志查看、轮转与清理
- OPS-REL-001 变更申请与审批流程
- OPS-NET-003 负载均衡（LVS / Nginx / 云 SLB）配置与变更
