# OPS-REL-005 灰度发布 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-REL-005 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 存放位置 | `06-REL发布部署与变更管理/` |

## 1. 目的

通过小流量（5% → 20% → 50% → 100%）逐步放量验证新版本，降低全量发布风险；任一阶段指标异常立即止损回滚，保障核心业务稳定。

## 2. 适用范围

适用于 Kubernetes 1.29（Canary / Istio / Nginx 按权重）、Docker + Nginx、传统主机 + Nginx 权重分流的应用发布；MySQL 8.0 须兼容新旧版本并行（双写或仅加列），Redis 7 key 格式须向后兼容。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| 发布负责人 | 控制放量节奏、决策止损 |
| 开发工程师 | 提供新版本制品与兼容说明 |
| 运维主管 | 批准放量与全量 |
| 业务负责人 | 确认灰度范围与业务影响 |
| SRE / 监控负责人 | 盯 Grafana 指标，异常报警 |

## 4. 前置条件

- 账号：K8s 命名空间管理员、Nginx 主机 SSH、MySQL 8.0、堡垒机账号。
- 工具：`kubectl`、Helm 3、Istio（可选）、Nginx、`curl`、Prometheus + Grafana。
- 备份：上一版本制品、数据库 `mysqldump`、Redis `BGSAVE`、Nginx 配置备份。
- 变更单：按 OPS-REL-001 批准；发布前检查 OPS-REL-002 全通过；新旧版本数据兼容已确认。
- 窗口：维护窗口内启动，灰度总时长通常 2–4 小时。

## 5. 操作步骤

### 5.1 准备双版本（目的：新旧并存）

```bash
# K8s：保留旧 Deployment，新增 Canary Deployment
kubectl apply -f deploy-v2.4.1-canary.yaml
kubectl get pods -n prod -l app=app -o wide
# Nginx：upstream 按权重
sudo cp -a /etc/nginx/conf.d/app.conf /etc/nginx/conf.d/app.conf.bak
```

预期结果：新旧 Pod 均 `Ready`，权重配置已备份。

### 5.2 配置 5% 灰度（目的：小流量验证）

```bash
# Nginx 权重示例（stable 95 / canary 5）
sudo tee /etc/nginx/conf.d/app.conf <<'EOF'
upstream app_backend {
    server 10.0.0.11:8080 weight=95;
    server 10.0.0.12:8080 weight=5;
}
EOF
sudo nginx -t && sudo systemctl reload nginx
```

预期结果：`nginx -t` 成功，5% 流量进入新版本。

### 5.3 观察 5% 阶段（目的：止损）

观察 ≥30 分钟：错误率 <1%、P99 上升 ≤20%、CPU/内存持续 >85% 5 分钟告警、日志无 ERROR 堆积。

```bash
kubectl logs -n prod -l app=app,version=canary --tail=200
```

预期结果：指标正常方可进入下一阶段。

### 5.4 逐步放量 20% → 50%（目的：扩大验证）

每阶段重复：改权重 → `nginx -t` → reload → 观察 ≥30 分钟 → 记录指标。

预期结果：每阶段指标达标。

### 5.5 50% 阶段深度验证（目的：核心业务冒烟）

- 业务冒烟：登录、下单、支付、查询各 1 次；核对数据库新旧版本写入一致。
- 检查 Redis 命中率、MySQL 慢查询（`performance_schema`）。

预期结果：核心链路正常，无数据不一致。

### 5.6 全量 100%（目的：完成发布）

```bash
# 权重改为 canary 100 或切换 Service selector
kubectl patch svc app -n prod -p '{"spec":{"selector":{"version":"v2.4.1"}}}'
kubectl rollout status deploy/app -n prod --timeout=300s
```

预期结果：全部流量进入新版本，旧 Pod 终止。

### 5.7 清理旧版本（目的：收尾）

```bash
kubectl delete deploy/app-stable -n prod   # 确认无流量后
docker image prune -f --filter "until=72h"
```

预期结果：仅保留新版本，旧镜像保留 72 小时可回滚。

### 5.8 止损回滚（目的：异常即退）

任一阶段异常：立即权重回 0 / `kubectl rollout undo`，按 OPS-REL-004 回滚。

预期结果：流量 5 分钟内恢复旧版本。

## 6. 验证方法

- 各放量阶段 Grafana 指标达标；`curl -fsS` 健康检查 200。
- 全量后观察 30 分钟无告警，业务冒烟通过。

## 7. 回滚 / 恢复方法

权重回 0 或 `kubectl rollout undo deploy/app -n prod`；数据库按 OPS-REL-004 回滚脚本执行。

## 8. 异常处理

| 异常 | 处理 |
|---|---|
| 5% 阶段错误率 >1% | 立即权重回 0，查日志修复 |
| 新旧数据不一致 | 暂停放量，DBA 核对后修复 |
| P99 上升 >30% | 止损，查慢查询与连接池 |
| 灰度流量不均 | 检查 Nginx upstream 与健康检查 |

## 9. 注意事项

- 放量间隔 ≥30 分钟，禁止跳过阶段。
- 新旧版本数据兼容未确认不得灰度。
- 危险操作前备份、双人复核。
- 灰度期间冻结其他高风险变更。

## 10. 执行记录模板

| 执行人 | 执行时间 | 主机 / 系统 | 版本 | 阶段（5/20/50/100%） | 指标结果 | 异常 | 审批人 |
|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |

## 11. 相关 SOP 链接

- OPS-REL-001 变更申请与审批流程
- OPS-REL-002 应用发布前检查清单
- OPS-REL-003 应用标准发布
- OPS-REL-004 应用回滚
- OPS-REL-006 蓝绿发布
- OPS-REL-008 发布后验证
