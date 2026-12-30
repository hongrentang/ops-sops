# OPS-MID-002 Tomcat / Java 应用服务启停

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-MID-002 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Tomcat 9/10.1、JDK 8/11/17/21（Rocky Linux 9 / Ubuntu 22.04），systemd 托管或 `catalina.sh` 手动启停 |

## 1 目的

规范 Tomcat 与 Java 应用服务（WAR 部署、systemd 服务、Docker 容器外）的停止、启动、重启与自启动配置，确保停机过程先优雅关闭再强制杀进程、启动后健康检查通过，避免半启动状态导致业务雪崩。

## 2 适用范围

适用于 Tomcat 9/10.1 部署的 Java Web 应用；适用于以 `tomcat` 用户运行的 systemd 服务与手动 `startup.sh`/`shutdown.sh` 方式；不适用于 Spring Boot 可执行 JAR 的发布回滚（见 OPS-REL-003）与 Kubernetes 部署（见 OPS-CLOUD-010）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 执行人（运维工程师） | 备份 catalina.out 与配置、启停、健康检查、记录 |
| 审核人（运维主管） | 变更审批、双人复核生产重启 |
| 开发 / 业务负责人 | 确认 WAR 版本、验收接口可用 |

## 4 前置条件

- 账号：`tomcat` 服务账号 + sudo 运维账号；确认 `CATALINA_HOME`、`JAVA_HOME` 路径。
- 工具：`curl`、`ss`、`jps`（JDK 自带）、`journalctl`、`lsof`。
- 备份：变更前备份 `$CATALINA_HOME/conf/server.xml`、`$CATALINA_BASE/webapps`（或 WAR 包）、`catalina.out` 最近 1 天日志。
- 变更单：生产重启/部署须走 OPS-REL-001；窗口建议 00:00–06:00，预留 15 分钟停机。
- 健康检查：确认应用健康接口（如 `/actuator/health`、`/health`）及预期状态码；确认 DB/Redis/MQ 等依赖连通。

## 5 操作步骤

### 5.1 确认当前进程与端口

- **目的**：明确要停哪个实例、监听端口，避免误杀同机其他 Java 进程。
- **命令或操作**：
  ```bash
  ps -ef | grep '[c]atalina'
  ss -tlnp | grep -E ':8080|:8005|:8009'
  sudo jps -l
  ```
- **预期结果**：能看到 Tomcat 主进程 PID 与对应端口（默认 8080/8005/8009，可按 `server.xml` 实际值）。

### 5.2 备份配置与日志

- **目的**：启动失败时可恢复配置。
- **命令或操作**：
  ```bash
  sudo cp -a $CATALINA_HOME/conf/server.xml $CATALINA_HOME/conf/server.xml.$(date +%F_%H%M)
  sudo cp -a $CATALINA_HOME/conf/context.xml $CATALINA_HOME/conf/context.xml.$(date +%F_%H%M)
  sudo tail -n 200 $CATALINA_HOME/logs/catalina.out > /tmp/catalina.out.$(date +%F_%H%M).bak
  ```
- **预期结果**：备份文件存在且时间戳正确。

### 5.3 优雅停止（shutdown.sh，等待 30 秒）

- **目的**：让 Tomcat 先完成请求收尾再退出，避免连接中断。
- **命令或操作**（systemd 方式优先）：
  ```bash
  sudo systemctl stop tomcat
  # 手动方式：
  # $CATALINA_HOME/bin/shutdown.sh
  sleep 30
  ps -ef | grep '[c]atalina'
  ```
- **预期结果**：30 秒内进程消失；若仍存活，进入 5.4。

### 5.4 强制结束残留进程（仅 shutdown 30 秒未退时）

- **目的**：处理卡死的 JVM。
- **命令或操作**：
  ```bash
  sudo kill -TERM <PID>
  sleep 10
  sudo kill -KILL <PID>   # 仍存活才用
  ss -tlnp | grep -E ':8080|:8005'
  ```
- **预期结果**：进程与端口均释放。**禁止直接 `kill -9` 跳过 TERM**。

### 5.5 启动服务

- **目的**：按正确环境变量启动。
- **命令或操作**：
  ```bash
  sudo systemctl start tomcat
  # 手动： $CATALINA_HOME/bin/startup.sh
  sudo systemctl status tomcat --no-pager
  ```
- **预期结果**：`Active: active (running)`；`ps` 可见新 PID。

### 5.6 观察启动日志（等待 Started Server / Server startup）

- **目的**：确认部署完成、无异常堆栈。
- **命令或操作**：
  ```bash
  sudo tail -f $CATALINA_HOME/logs/catalina.out
  # 等待出现： Server startup in [xxxx] ms
  ```
- **预期结果**：出现 `Started Server connector` 与 `Server startup in ... ms`，无 `SEVERE` 异常。

### 5.7 健康检查与接口验证

- **目的**：确认应用层可用，不只是端口通。
- **命令或操作**：
  ```bash
  curl -s -o /dev/null -w '%{http_code} %{time_total}s\n' http://127.0.0.1:8080/actuator/health
  curl -I http://127.0.0.1:8080/
  ss -tlnp | grep ':8080'
  ```
- **预期结果**：健康接口 200（UP），首页 200，响应 < 2s。

### 5.8 检查 JVM 堆与 GC 日志（可选但建议）

- **目的**：确认 `-Xms/-Xmx` 生效、GC 无频繁 Full GC。
- **命令或操作**：
  ```bash
  ps -ef | grep '[c]atalina' | tr ' ' '\n' | grep -E '^-X'
  sudo grep -i 'GC\|OutOfMemory' $CATALINA_HOME/logs/catalina.out | tail -20
  ```
- **预期结果**：堆参数与 `setenv.sh` 一致；无 `OutOfMemoryError`。

### 5.9 配置自启动（systemd 托管时）

- **目的**：重启服务器后自动拉起。
- **命令或操作**：
  ```bash
  sudo systemctl enable tomcat
  sudo systemctl is-enabled tomcat
  ```
- **预期结果**：`Enabled`。手动方式则确认 `/etc/rc.local` 或 crontab `@reboot` 存在且正确。

### 5.10 重启验证（reload/restart 场景）

- **目的**：验证重启流程可重复。
- **命令或操作**：
  ```bash
  sudo systemctl restart tomcat
  sleep 60
  curl -s http://127.0.0.1:8080/actuator/health
  ```
- **预期结果**：60 秒内恢复 200；`journalctl -u tomcat -n 50 --no-pager` 无报错。

## 6 验证方法

1. `systemctl status tomcat` 为 `active (running)`，启动时长 < 5 分钟。
2. 健康接口连续 3 次 200，首页 200。
3. `ss -tlnp` 确认业务端口与管理端口监听。
4. `catalina.out` 最后 200 行无 `SEVERE`/`OutOfMemoryError`。
5. 若经 Nginx 代理，执行 OPS-MID-001 的 `curl` 验证。

## 7 回滚 / 恢复方法

1. 停止服务：`sudo systemctl stop tomcat`。
2. 恢复配置：`sudo cp -a conf/server.xml.备份时间戳 conf/server.xml`；恢复旧 WAR 到 `webapps/` 并删除 `webapps/应用名` 解压目录。
3. 启动：`sudo systemctl start tomcat`，按第 6 章验证。
4. 若启动死循环：`journalctl -u tomcat -n 200 --no-pager` 定位 `BindException`（端口占用）或 `ClassNotFoundException`（依赖缺失），按 OPS-MID-007 处理端口。

## 8 异常处理

| 现象 | 可能原因 | 处理 |
|---|---|---|
| 启动后立即退出 | `JAVA_HOME` 错误、端口占用 | `echo $JAVA_HOME`；`ss -tlnp`；看 `catalina.out` 首个异常 |
| `Address already in use` | 旧进程未退 / shutdown 端口 8005 被占 | `lsof -i :8005` 杀旧进程，`kill -KILL` 后再启 |
| 启动后 404 | WAR 名与 context 路径不匹配 | 检查 `webapps` 目录名与 `context.xml` 的 `docBase` |
| `OutOfMemoryError: Java heap` | 堆过小 | 调大 `-Xmx`（如 2g→4g），评估机器内存 > 85% 持续 5 分钟需扩容 |
| shutdown 30 秒未退 | 线程阻塞 / DB 连接池未关 | 等 60 秒后 `kill -TERM`，再 `kill -KILL`；排查慢 SQL |
| systemd 报 `Failed with result 'exit-code'` | ExecStart 路径错 | `systemctl cat tomcat` 核对，`journalctl -u tomcat` 看日志 |

## 9 注意事项

- **生产重启前先停 Nginx upstream 或摘流量**，避免 502 窗口。
- `setenv.sh` 中 `-Xms` 与 `-Xmx` 建议相等，避免运行时反复扩堆。
- 部署新 WAR 前先 `rm -rf webapps/应用名` 解压目录再放 WAR，否则旧 class 残留。
- `catalina.out` 建议配置 logrotate 按天切分，保留 14 天，防止写满磁盘（>80% 告警）。
- 多实例同机部署时，`CATALINA_BASE` 必须隔离，端口（HTTP/shutdown/AJP）不得重复。

## 10 执行记录模板

| 字段 | 内容 |
|---|---|
| 执行人 | |
| 时间 | YYYY-MM-DD HH:mm（开始）/ HH:mm（结束） |
| 主机 | 主机名 / IP |
| Tomcat 版本 / WAR 版本 | |
| 操作类型 | 启动 / 停止 / 重启 / 部署 / 自启动配置 |
| 结果 | 成功 / 失败 / 已回滚 |
| 异常 | 现象与处理 |
| 审批 | 运维主管签字 |

## 11 相关 SOP 链接

- OPS-MID-001 Nginx 配置、重载与故障处理
- OPS-MID-006 应用日志集中查看与异常定位
- OPS-MID-007 应用服务端口占用与进程僵死处理
- OPS-MID-008 中间件版本升级
- OPS-SRV-006 Linux 系统服务启停、重启与自启动配置
- OPS-REL-003 应用标准发布
