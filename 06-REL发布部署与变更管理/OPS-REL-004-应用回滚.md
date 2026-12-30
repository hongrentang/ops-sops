# OPS-REL-004 应用回滚 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-REL-004 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 异常时 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 存放位置 | `06-REL发布部署与变更管理/` |

## 1. 目的

在发布、配置或数据库变更出现错误率上升、接口超时、数据异常时，快速（目标 ≤30 分钟）将应用恢复至上一稳定版本，保障业务连续性；明确回滚触发条件、顺序与验证，避免“越滚越乱”。

## 2. 适用范围

适用于 Rocky Linux 9 / CentOS Stream 9、Ubuntu 22.04、Windows Server 2019/2022、Kubernetes 1.29、Docker、Nginx、MySQL 8.0、Redis 7 的应用回滚。包括代码回滚、配置回滚、数据库回滚、镜像回滚。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| 发布负责人 | 宣布回滚、执行回滚、确认恢复 |
| 运维主管 | 批准回滚（紧急时电话批准后补单） |
| DBA | 执行数据库回滚脚本并校验数据 |
| 开发工程师 | 确认旧版本与新数据兼容 |
| 业务负责人 | 确认业务恢复 |

## 4. 前置条件

- 账号：SSH / RDP、K8s 命名空间管理员、MySQL 8.0、堡垒机账号。
- 工具：`kubectl`、`docker`、`systemctl`、`mysqldump` / `mysql`、`redis-cli`、`curl`。
- 备份：发布前备份（制品、配置、数据库、K8s YAML）已校验；上一版本制品保留 ≥3 个。
- 变更单：原发布变更单号，回滚单可复用并标注“回滚”。
- 窗口：回滚可随时执行；数据库回滚前须再备份当前状态（`mysqldump`）。

## 5. 操作步骤

### 5.1 判断回滚触发条件（目的：及时决策）

任一满足即回滚：错误率 >1% 持续 5 分钟；P99 延迟较基线上升 >30% 持续 5 分钟；健康接口失败；核心业务冒烟失败；数据错误经确认；Pod 大面积 `CrashLoopBackOff`。

```bash
curl -fsS https://example.com/healthz || echo FAIL
kubectl get pods -n prod -l app=app
```

预期结果：已记录触发证据（时间、指标、日志）。

### 5.2 宣布回滚并冻结新变更（目的：避免干扰）

通知运维主管、开发、业务负责人；暂停新发布与配置变更。

预期结果：所有人知晓回滚状态。

### 5.3 先回滚数据库（目的：数据先兼容旧版本）

```bash
# 先备份当前状态
mysqldump -u root -p --single-transaction dbname > /backup/rollback_$(date +%F_%H%M).sql
# 执行回滚脚本（逆序）
mysql -u root -p dbname < /opt/releases/db/rollback_v2.4.1.sql
```

预期结果：脚本无报错，`SELECT COUNT(*)` 与回滚前预期一致。

### 5.4 回滚应用：Kubernetes 1.29（目的：快速恢复）

```bash
kubectl rollout undo deploy/app -n prod
kubectl rollout status deploy/app -n prod --timeout=300s
kubectl get pods -n prod -l app=app -o wide
```

预期结果：旧版本 Pod 全部 `Ready`。

### 5.5 回滚应用：传统主机 / Docker（目的：恢复旧版本）

```bash
# 传统主机
sudo systemctl stop app
sudo tar -xzf /backup/releases/app_2026-12-30_2200.tar.gz -C /opt
sudo systemctl start app
# Docker
docker compose up -d --no-deps app   # 镜像标签切回 v2.4.0
```

预期结果：服务 `active`，健康接口 200。

### 5.6 回滚配置与入口（目的：流量正确）

```bash
sudo cp -a /backup/config/nginx.conf.bak /etc/nginx/nginx.conf
sudo nginx -t && sudo systemctl reload nginx
kubectl apply -f /backup/releases/k8s_2026-12-30_2200.yaml   # 如需
```

预期结果：`nginx -t` 成功，外部健康检查通过。

### 5.7 回滚缓存（目的：清除新版本脏数据）

```bash
redis-cli -h redis-host FLUSHDB   # 仅当确认缓存与新版本绑定时；先 BGSAVE
```

预期结果：缓存恢复，热点接口恢复正常。

### 5.8 验证恢复（目的：确认业务可用）

执行 OPS-REL-008：健康接口、核心接口、登录冒烟、Grafana 观察 15 分钟（错误率 <1%、延迟正常）。

预期结果：全部通过，业务负责人确认。

### 5.9 复盘与归档（目的：防再犯）

记录回滚原因、时长（目标 ≤30 分钟）、数据影响；更新发布单状态为“已回滚”；24 小时内完成 RCA。

预期结果：回滚单闭环，根因已记录。

## 6. 验证方法

- 健康接口 200；`kubectl rollout status` 成功；`systemctl status` 为 `active`。
- Grafana 15 分钟无告警（磁盘 >80%、CPU/内存 >85% 5 分钟）。
- 数据库行数、关键字段抽查一致；业务冒烟通过。

## 7. 回滚 / 恢复方法

本 SOP 即回滚方法；若回滚后仍异常，按 OPS-INC-002 升级故障处理，必要时恢复数据库全量备份（OPS-DB-003）。

## 8. 异常处理

| 异常 | 处理 |
|---|---|
| `rollout undo` 后仍新版本 | `kubectl rollout history` 查 revision，手动 `set image` 回旧标签 |
| 数据库回滚脚本报错 | 停止，保留现场，DBA 逐条执行并校验 |
| 旧版本启动失败 | 查日志、端口、磁盘；恢复备份制品重试 |
| 缓存击穿 | 预热热点 key，观察 Redis 内存与命中率 |

## 9. 注意事项

- 回滚顺序固定：数据库 → 应用 → 配置 → 缓存。
- 回滚前先备份当前状态，防止二次丢失。
- 危险操作（`DROP`、`FLUSHALL`、`rm -rf`）前双人复核。
- 回滚后不得立即重新发布，须重新走 OPS-REL-001 / 002。

## 10. 执行记录模板

| 执行人 | 执行时间 | 主机 / 系统 | 回滚自版本 | 回滚至版本 | 用时（分钟） | 结果 | 异常 | 审批人 |
|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  | 成功 / 失败 |  |  |

## 11. 相关 SOP 链接

- OPS-REL-001 变更申请与审批流程
- OPS-REL-002 应用发布前检查清单
- OPS-REL-003 应用标准发布
- OPS-REL-008 发布后验证
- OPS-DB-003 MySQL 恢复
