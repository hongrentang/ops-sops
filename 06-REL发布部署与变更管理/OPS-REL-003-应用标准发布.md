# OPS-REL-003 应用标准发布 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-REL-003 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每次发布 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 存放位置 | `06-REL发布部署与变更管理/` |

## 1. 目的

建立统一、可重复的标准发布流程（备份 → 停服 / 滚动 → 部署 → 验证 → 收尾），适用于传统主机、Docker 与 Kubernetes 1.29 三种形态，降低人为操作差异导致的发布失败。

## 2. 适用范围

适用于 Rocky Linux 9 / CentOS Stream 9、Ubuntu 22.04、Windows Server 2019/2022 上的 Java / Tomcat / Nginx 应用；Docker Compose 与 Kubernetes 1.29（`kubectl rollout`、Helm 3）应用；MySQL 8.0、Redis 7 配套发布。灰度与蓝绿发布见 OPS-REL-005、OPS-REL-006。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| 发布负责人（运维） | 执行发布、记录日志、宣布成功 / 回滚 |
| 开发工程师 | 提供制品、确认版本与兼容性 |
| DBA | 执行数据库脚本并验证 |
| 运维主管 | 批准发布、异常时决策回滚 |
| 业务负责人 | 批准窗口，确认业务冒烟 |

## 4. 前置条件

- 账号：SSH / RDP、堡垒机、K8s 命名空间管理员、MySQL 8.0、制品仓库账号。
- 工具：Git、Docker、Helm 3、Ansible、CI/CD（GitLab CI / Jenkins）、`systemctl`、`kubectl`、`curl`。
- 备份：上一版本制品与配置、数据库 `mysqldump --single-transaction`、Redis `BGSAVE`、K8s `kubectl get deploy -o yaml`。
- 变更单：按 OPS-REL-001 批准；发布前检查清单 OPS-REL-002 全通过。
- 窗口：维护窗口内执行，危险操作前双人复核。

## 5. 操作步骤

### 5.1 冻结现场并备份（目的：可回滚）

```bash
sudo tar -czf /backup/releases/app_$(date +%F_%H%M).tar.gz -C /opt app
mysqldump -u root -p --single-transaction --routines dbname > /backup/releases/db_$(date +%F_%H%M).sql
kubectl get deploy,svc,configmap -n prod -o yaml > /backup/releases/k8s_$(date +%F_%H%M).yaml
sha256sum /backup/releases/* > /backup/releases/SHA256SUMS
```

预期结果：备份文件存在且 `sha256sum -c` 通过。

### 5.2 拉取新制品（目的：版本正确）

```bash
docker pull registry.example.com/app:v2.4.1
# 或
sudo tar -xzf /opt/releases/app-v2.4.1.tar.gz -C /opt/releases/
```

预期结果：镜像 / 包摘要与发布单一致。

### 5.3 执行数据库脚本（目的：结构与数据兼容新版本）

```bash
mysql -u root -p dbname < /opt/releases/db/migrate_v2.4.1.sql
mysql -u root -p -e "SHOW TABLES; SELECT COUNT(*) FROM t;" dbname
```

预期结果：脚本无报错，行数 / 结构符合预期；不可逆操作已双人复核。

### 5.4 部署：传统主机（目的：平滑切换）

```bash
sudo systemctl stop app || sudo systemctl stop tomcat
sudo cp -a /opt/releases/app-v2.4.1 /opt/app
sudo systemctl start app
sudo systemctl status app --no-pager
curl -fsS http://127.0.0.1:8080/healthz && echo OK
```

预期结果：服务 `active (running)`，健康接口 200。

### 5.5 部署：Kubernetes 1.29（目的：滚动更新不停服）

```bash
kubectl set image deploy/app app=registry.example.com/app:v2.4.1 -n prod
kubectl rollout status deploy/app -n prod --timeout=300s
kubectl get pods -n prod -l app=app -o wide
```

预期结果：所有 Pod `Running` 且 `Ready`，`rollout status` 成功。

### 5.6 部署：Docker Compose（目的：容器平滑重启）

```bash
cd /opt/compose && docker compose pull app
docker compose up -d --no-deps app
docker compose ps; docker logs --tail 100 app
```

预期结果：容器 `Up`，日志无 ERROR，健康检查通过。

### 5.7 配置 Nginx / 入口（目的：流量正确转发）

```bash
sudo nginx -t && sudo systemctl reload nginx
curl -fsS https://example.com/healthz && echo OK
```

预期结果：`nginx -t` 成功，外部健康检查 200。

### 5.8 发布后验证（目的：确认业务可用）

- 执行 OPS-REL-008：健康接口、核心接口、登录冒烟、Grafana 指标 15 分钟观察。
- 阈值：错误率 <1%、P99 较基线上升 ≤20%、CPU/内存持续 >85% 5 分钟告警、磁盘 >80% 告警。

预期结果：全部验证项通过。

### 5.9 收尾与归档（目的：留痕）

```bash
# 清理旧版本保留最近 3 个
ls -dt /opt/releases/app-* | tail -n +4 | xargs -r sudo rm -rf
# 记录发布单：版本、时间、执行人、结果
```

预期结果：旧版本保留 ≥3 个可回滚版本，记录已归档。

## 6. 验证方法

- 健康接口 `curl -fsS` 返回 200；`kubectl rollout status` 成功；`systemctl status` 为 `active`。
- Grafana 观察 15 分钟：错误率、延迟、连接数正常。
- 业务冒烟：登录、核心下单 / 查询各 1 次。

## 7. 回滚 / 恢复方法

按 OPS-REL-004 执行：K8s `kubectl rollout undo deploy/app -n prod`；传统主机恢复备份并重启；Docker `docker compose up -d --no-deps app` 切回旧镜像标签。

## 8. 异常处理

| 异常 | 处理 |
|---|---|
| Pod `CrashLoopBackOff` | `kubectl logs --previous` 查日志，必要时 `rollout undo` |
| 启动超时 | 查端口占用、日志、磁盘（`df -h`） |
| 健康检查失败 | 回滚并保留现场，查配置与依赖 |
| 数据库脚本报错 | 停止发布，执行回滚脚本，重新评审 |

## 9. 注意事项

- 发布窗口内执行，危险操作前备份、双人复核。
- 禁止在发布中途修改未批配置。
- 镜像标签用不可变版本号，禁止 `latest`。
- 回滚预留时间：发布总时长 ≤60 分钟，含回滚。

## 10. 执行记录模板

| 执行人 | 执行时间 | 主机 / 系统 | 发布版本 | 部署方式 | 结果 | 异常 | 审批人 |
|---|---|---|---|---|---|---|---|
|  |  |  |  | K8s / Docker / 主机 | 成功 / 回滚 / 失败 |  |  |

## 11. 相关 SOP 链接

- OPS-REL-001 变更申请与审批流程
- OPS-REL-002 应用发布前检查清单
- OPS-REL-004 应用回滚
- OPS-REL-005 灰度发布
- OPS-REL-006 蓝绿发布
- OPS-REL-008 发布后验证
