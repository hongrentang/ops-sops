# OPS-REL-008 发布后验证 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-REL-008 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每次发布 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 存放位置 | `06-REL发布部署与变更管理/` |

## 1. 目的

发布完成后按统一清单做技术验证与业务冒烟，确认新版本真正可用、数据正确、指标正常，防止“部署成功但业务不可用”流入生产。

## 2. 适用范围

适用于所有应用发布（标准、灰度、蓝绿、紧急），涵盖 Kubernetes、Docker、传统主机部署；涉及 MySQL 8.0、Redis 7、Nginx、Tomcat/Java 应用时同步验证数据与缓存一致性。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| 发布负责人 | 组织验证、判定是否关闭发布单 |
| 运维工程师 | 执行技术检查并记录结果 |
| 开发工程师 | 执行业务冒烟、核对接口与数据 |
| 测试工程师 | 执行回归用例（核心链路） |
| SRE / 监控负责人 | 盯 Grafana 与告警，确认指标达标 |

## 4. 前置条件

- 账号：生产 SSH、K8s 命名空间管理员、MySQL/Redis 只读账号、堡垒机账号。
- 工具：`kubectl`、`curl`、Prometheus + Grafana、`mysql`、`redis-cli`、日志查看工具（ELK/Loki）。
- 输入：发布单号、版本号、制品校验和、回滚版本、上一版本备份路径。
- 环境：发布已完成且服务启动 ≥5 分钟；监控面板可访问。

## 5. 操作步骤

### 5.1 核对版本与制品（目的：确认部署的是目标版本）

```bash
kubectl get deploy app -n prod -o jsonpath='{.spec.template.spec.containers[0].image}'
sha256sum app-v2.4.1.jar   # 与发布单校验和比对
```

预期结果：镜像/制品版本与发布单一致。

### 5.2 检查进程与 Pod 状态（目的：确认服务存活）

```bash
kubectl get pods -n prod -l app=app -o wide
kubectl rollout status deploy/app -n prod --timeout=300s
systemctl status app --no-pager   # 传统主机
```

预期结果：全部 Pod `Ready`，无 `CrashLoopBackOff` / `ImagePullBackOff`。

### 5.3 健康检查与接口验证（目的：确认对外可用）

```bash
curl -fsS -w "\nHTTP %{http_code} 耗时 %{time_total}s\n" https://app.example.com/health
curl -fsS https://app.example.com/api/v1/version
```

预期结果：HTTP 200，版本接口返回新版本号。

### 5.4 日志检查（目的：排除启动错误）

```bash
kubectl logs -n prod -l app=app --since=10m | grep -iE "error|exception|fatal" | head -50
journalctl -u app --since "10 minutes ago" -p err --no-pager
```

预期结果：无 ERROR / 堆积异常，启动日志完整。

### 5.5 业务冒烟（目的：确认核心链路）

按发布单冒烟清单逐项执行：登录、下单、支付、查询、导出各 1 次；核对返回码、页面与数据。

预期结果：全部通过，失败项立即记录并定位。

### 5.6 数据与缓存一致性（目的：防数据错位）

```bash
mysql -e "SELECT COUNT(*), MAX(id) FROM orders WHERE created_at >= NOW() - INTERVAL 10 MINUTE;"
redis-cli INFO stats | grep -E "keyspace_hits|keyspace_misses"
```

预期结果：新数据写入正常，Redis 命中率不低于基线 5%。

### 5.7 指标观察（目的：确认性能无劣化）

在 Grafana 观察 ≥30 分钟：错误率 <1%、P99 上升 ≤20%、CPU/内存无持续 >85%、慢查询无新增。

预期结果：指标达标且无 P1/P2 告警。

### 5.8 结论与归档（目的：关闭发布）

填写验证结论（通过/不通过），不通过则按 OPS-REL-004 回滚；通过则关闭发布单并通知业务方。

预期结果：验证记录、截图与指标链接归档至发布单。

## 6. 验证方法

- 逐项打勾：版本、进程、健康检查、日志、冒烟、数据、指标 7 类全部通过。
- 关键接口 `curl` 返回 200 且耗时在基线 1.5 倍内。
- 30 分钟观察期无告警。

## 7. 回滚 / 恢复方法

任一关键项不通过：

```bash
kubectl rollout undo deploy/app -n prod
# 或按 OPS-REL-004 执行应用回滚（含数据库回滚脚本）
```

预期结果：5 分钟内恢复上一版本并重新验证。

## 8. 异常处理

| 异常 | 处理 |
|---|---|
| 健康检查 200 但业务失败 | 查接口日志与数据库写入，定位代码/配置 |
| Pod Ready 但流量无响应 | 查 Service、Ingress、Nginx upstream |
| 指标 P99 上升 >30% | 查慢查询、连接池、缓存命中率 |
| 冒烟通过但数据错位 | 暂停发布，DBA 核对后修复 |

## 9. 注意事项

- 验证必须在发布窗口内完成，禁止“先上线、后补验证”。
- 冒烟须用真实账号与数据，禁止仅看进程存活。
- 灰度/蓝绿发布按各阶段重复本 SOP，100% 全量后仍须完整验证。
- 验证不通过不得关闭发布单，禁止带病放行。

## 10. 执行记录模板

| 发布单号 | 版本 | 执行人 | 执行时间 | 技术检查 | 业务冒烟 | 数据/缓存 | 指标观察 | 结论 | 审批人 |
|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |  |  |

## 11. 相关 SOP 链接

- OPS-REL-002 应用发布前检查清单
- OPS-REL-003 应用标准发布
- OPS-REL-004 应用回滚
- OPS-REL-005 灰度发布
- OPS-REL-006 蓝绿发布
- OPS-REL-009 紧急发布
