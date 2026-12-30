# OPS-REL-007 配置变更 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-REL-007 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 存放位置 | `06-REL发布部署与变更管理/` |

## 1. 目的

规范应用、中间件、数据库与系统级配置项的变更流程：变更前备份、变更中校验、变更后验证，确保配置可追溯、可回滚，避免因手改配置、漏备份、未重载等原因导致服务中断或参数漂移。

## 2. 适用范围

适用于 Linux 主机（systemd、sysctl、防火墙）、Nginx、Tomcat/Java 应用、MySQL 8.0、Redis 7、Kubernetes 1.29 ConfigMap/Secret、Docker 容器环境变量等配置变更；不含代码发布（见 OPS-REL-003），不含数据库结构变更（见 OPS-DB-007）。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| 变更申请人 | 填写变更单，说明变更原因、参数与预期影响 |
| 运维工程师 | 执行备份、修改、重载与验证 |
| 运维主管 | 审批 P0 配置变更并复核回滚方案 |
| 开发工程师 | 确认应用参数含义、默认值与兼容性 |
| DBA / SRE | 审核数据库、缓存与集群级参数 |

## 4. 前置条件

- 账号：目标主机 SSH、堡垒机、K8s 命名空间管理员、MySQL/Redis 管理账号。
- 工具：`git`、`diff`、`kubectl`、Helm 3、Nginx、`systemctl`、`mysqldump`、`redis-cli`、`curl`、Prometheus + Grafana。
- 备份：变更前完整备份原配置（带时间戳），数据库变更前做全量备份或快照。
- 变更单：按 OPS-REL-001 批准；发布窗口内执行；回滚参数与命令已写明。
- 环境：先在测试/预发环境验证同一配置，生产与预发参数差异已记录。

## 5. 操作步骤

### 5.1 明确变更项（目的：避免误改）

在变更单中逐项列出：文件路径、原值、新值、生效方式（重载 / 重启 / 滚动重启）、影响服务。

预期结果：变更清单经审核人确认，无模糊项。

### 5.2 备份原配置（目的：可回滚）

```bash
# 通用备份（保留原文件权限与属主）
sudo cp -a /etc/nginx/conf.d/app.conf /etc/nginx/conf.d/app.conf.bak.$(date +%Y%m%d%H%M%S)
sudo tar czf /opt/backup/config-$(date +%Y%m%d%H%M%S).tar.gz /etc/nginx/conf.d /etc/sysctl.conf
# K8s ConfigMap 导出
kubectl get cm app-config -n prod -o yaml > app-config.bak.yaml
```

预期结果：备份文件存在且可读，校验和已记录。

### 5.3 在预发验证（目的：先行试错）

将同一变更应用到预发环境，执行服务重载并观察 ≥15 分钟：健康检查、错误日志、关键指标。

预期结果：预发验证通过，记录验证结果。

### 5.4 修改生产配置（目的：单点变更）

使用编辑器或脚本修改，禁止多文件同时改动后才验证：

```bash
# 示例：修改 Nginx upstream 端口后先语法检查
sudo nginx -t && sudo systemctl reload nginx
# 示例：修改 MySQL 参数（动态参数）
mysql -e "SET GLOBAL slow_query_log='ON'; SHOW VARIABLES LIKE 'slow_query_log';"
```

预期结果：`nginx -t` 成功或参数查询显示新值。

### 5.5 生效方式确认（目的：参数真正加载）

- 动态参数：`SHOW VARIABLES` / `redis-cli CONFIG GET` 复核。
- 静态参数：按需重启服务，`systemctl status` 确认进程启动时间晚于修改时间。

```bash
redis-cli CONFIG GET maxmemory
systemctl show nginx -p ActiveEnterTimestamp
```

预期结果：生效值与变更单一致。

### 5.6 逐项验证（目的：防漏项）

```bash
curl -fsS -w "%{http_code}\n" https://app.example.com/health
kubectl rollout status deploy/app -n prod --timeout=300s
```

预期结果：HTTP 200、Pod 全部 Ready、Grafana 无新增告警。

### 5.7 观察期（目的：止损）

观察 ≥30 分钟：错误率、P99、CPU/内存、慢查询、缓存命中率。异常立即回滚。

预期结果：指标恢复基线，观察记录已填写。

### 5.8 收尾归档（目的：可追溯）

将变更前后配置 `diff` 结果、备份路径、执行记录归档至变更单；Git 管理的配置提交 commit。

```bash
diff -u app.conf.bak.* app.conf
git add -A && git commit -m "chore: OPS-REL-007 配置变更 <变更单号>"
```

预期结果：配置版本、备份与记录三者对应一致。

## 6. 验证方法

- 逐项核对生效值（`SHOW VARIABLES`、`CONFIG GET`、`nginx -T`、`kubectl describe cm`）。
- 健康检查 200、核心业务冒烟 1 次、Grafana 指标正常。
- `diff` 确认仅变更清单内内容被修改。

## 7. 回滚 / 恢复方法

```bash
# 文件回滚
sudo cp -a /etc/nginx/conf.d/app.conf.bak.<时间戳> /etc/nginx/conf.d/app.conf
sudo nginx -t && sudo systemctl reload nginx
# K8s 回滚
kubectl rollout undo deploy/app -n prod
kubectl apply -f app-config.bak.yaml
```

预期结果：5 分钟内恢复原配置，验证同第 6 节。

## 8. 异常处理

| 异常 | 处理 |
|---|---|
| 重载后服务不可用 | 立即恢复备份文件并 reload，查 `journalctl` |
| 参数未生效 | 检查是否需重启、是否改错文件（主从、容器内） |
| 多主机不一致 | 按清单逐台核对，禁止只改一台 |
| 生效后性能下降 | 回滚，预发复测后再申请变更 |

## 9. 注意事项

- 变更前必须备份，禁止直接覆盖原文件且不留时间戳。
- 一次变更只改一组相关参数，禁止“顺手”改无关项。
- 密钥类配置用 Secret 管理，禁止明文写入仓库。
- 冻结期与紧急发布期间，P0 配置变更须运维主管特批。

## 10. 执行记录模板

| 执行人 | 执行时间 | 主机 / 系统 | 配置文件 | 原值 → 新值 | 生效方式 | 验证结果 | 回滚备份路径 | 审批人 |
|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |  |

## 11. 相关 SOP 链接

- OPS-REL-001 变更申请与审批流程
- OPS-REL-002 应用发布前检查清单
- OPS-REL-003 应用标准发布
- OPS-REL-004 应用回滚
- OPS-REL-008 发布后验证
- OPS-REL-010 发布窗口与冻结期管理
