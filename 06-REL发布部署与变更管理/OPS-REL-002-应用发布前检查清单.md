# OPS-REL-002 应用发布前检查清单 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-REL-002 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每次发布 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 存放位置 | `06-REL发布部署与变更管理/` |

## 1. 目的

通过发布前统一检查清单（不少于 12 个检查项），在发布前发现制品、配置、数据库、容量、回滚与监控问题，降低发布失败率，确保发布一次成功。

## 2. 适用范围

适用于所有生产应用发布：传统部署（Tomcat / Java、Nginx 静态站）、Docker 容器、Kubernetes 1.29（Deployment / Helm）、Windows Server 2019/2022（IIS / Windows 服务）、MySQL 8.0 / Redis 7 依赖变更。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| 发布负责人（运维） | 主持检查、签字确认 |
| 开发负责人 | 提供制品、说明兼容性与数据库脚本 |
| DBA | 确认 DDL / 数据脚本可回滚 |
| 测试负责人 | 提供测试报告与冒烟用例 |
| 运维主管 | 对 P0 发布最终签批 |

## 4. 前置条件

- 账号：制品仓库、CI/CD、堡垒机、K8s `kubectl`、MySQL 8.0 账号。
- 工具：Git、Docker、Helm 3、Ansible、Prometheus + Grafana、MySQL Workbench / `mysql`。
- 备份：上一版本制品与配置、数据库全量备份 `mysqldump`、Redis `BGSAVE`。
- 变更单：已按 OPS-REL-001 批准，含窗口与回滚。
- 制品：版本号唯一（如 `v2.4.1`），镜像标签不可用 `latest`。

## 5. 操作步骤（检查项）

### 5.1 制品与版本检查（目的：制品正确且可追溯）

```bash
git log -1 --oneline; git describe --tags
docker images | grep -E "app:v2\.4\.1"
helm list -n prod
```

预期结果：制品版本与发布单一致，镜像 / 包校验和一致。

### 5.2 代码与分支检查（目的：发布正确分支）

```bash
git status --short; git branch --show-current
```

预期结果：工作区干净，分支为发布分支（如 `release/v2.4.1`），无未提交改动。

### 5.3 数据库变更检查（目的：DDL 可执行且可回滚）

```bash
mysql -u root -p -e "SHOW CREATE TABLE t;"   # 变更前结构
# 检查脚本：无 DROP COLUMN / RENAME 等不可逆操作；大表 ALTER 评估锁表时长
```

预期结果：脚本在预发库试跑通过，回滚脚本已备，`innodb_lock_wait_timeout` 已确认。

### 5.4 配置检查（目的：配置与环境一致）

```bash
grep -nE "jdbc:|redis:|host:|password:" /opt/app/config/application.yml
kubectl get configmap -n prod -o yaml | grep -A2 -i password
```

预期结果：无硬编码密码、环境变量正确、与预发差异已说明。

### 5.5 依赖服务检查（目的：上下游可用）

```bash
curl -fsS http://redis-host:6379 -m 3 || redis-cli -h redis-host ping
mysqladmin -h db-host -u root -p ping
curl -fsS https://upstream.example.com/healthz
```

预期结果：MySQL 8.0、Redis 7、Nginx、上下游接口均可达。

### 5.6 容量与磁盘检查（目的：发布不因空间不足失败）

```bash
df -h / /opt /var/lib/docker /var/log
free -m; uptime
```

预期结果：磁盘使用率 <80%（>80% 告警、>90% 先扩容）；内存可用 >20%；CPU 持续 >85% 5 分钟须先处理。

### 5.7 回滚检查（目的：可快速回滚）

```bash
# 确认上一版本制品存在且可部署
ls -lh /opt/releases/v2.4.0/; kubectl rollout history deploy/app -n prod
```

预期结果：上一版本制品、配置、数据库回滚脚本齐全，回滚预估 ≤30 分钟。

### 5.8 监控与告警检查（目的：发布可观测）

```bash
curl -fsS http://prometheus:9090/-/healthy
# Grafana 面板：CPU、内存、错误率、P99、连接数
```

预期结果：Prometheus / Grafana 在线，告警规则（磁盘 >80%、CPU/内存 >85% 5 分钟）已生效。

### 5.9 安全检查（目的：不引入高危漏洞）

```bash
# 扫描镜像 / 依赖
trivy image app:v2.4.1 --severity HIGH,CRITICAL
```

预期结果：无未修复 HIGH / CRITICAL 漏洞（或有豁免审批）。

### 5.10 测试报告检查（目的：质量门禁）

- 单元 / 集成测试通过率 100%，关键用例回归通过；性能基线：P99 较基线上升 ≤10%。

预期结果：测试报告已签字，阻塞缺陷清零。

### 5.11 发布窗口与冻结期检查（目的：避开高峰）

- 确认不在冻结期（见 OPS-REL-010），窗口内无其他高风险变更。

预期结果：窗口已批准，无冲突变更。

### 5.12 文档与手册检查（目的：执行可照做）

- 发布手册、回滚手册、应急联系人、值班电话已更新。

预期结果：手册版本号与本次发布一致。

## 6. 验证方法

- 清单 12 项全部勾选并签字；任一未通过项须整改或书面豁免后方可发布。
- 抽查：随机复核 3 项（如磁盘、回滚制品、监控）与实际一致。

## 7. 回滚 / 恢复方法

发布前检查未通过则取消发布，恢复至检查前状态（不做任何生产变更）；已做试变更的，按 OPS-REL-004 回滚。

## 8. 异常处理

| 异常 | 处理 |
|---|---|
| 制品缺失 / 损坏 | 重新构建并校验 `sha256sum` |
| DDL 锁表风险 | 改为在线 DDL（`gh-ost` / `pt-online-schema-change`） |
| 磁盘 >90% | 先执行 OPS-SRV-004 清理或扩容 |
| 监控离线 | 先恢复 Prometheus / Grafana 再发布 |

## 9. 注意事项

- 清单未全通过不得发布；“口头通过”无效。
- 制品标签禁止 `latest`，必须用不可变版本号。
- 发布前备份未校验不得视为完成。

## 10. 执行记录模板

| 执行人 | 执行时间 | 主机 / 系统 | 发布版本 | 检查项通过数 | 结果 | 异常 | 审批人 |
|---|---|---|---|---|---|---|---|
|  |  |  |  | /12 | 通过 / 未通过 |  |  |

## 11. 相关 SOP 链接

- OPS-REL-001 变更申请与审批流程
- OPS-REL-003 应用标准发布
- OPS-REL-004 应用回滚
- OPS-REL-008 发布后验证
- OPS-REL-010 发布窗口与冻结期管理
