# OPS-REL-006 蓝绿发布 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-REL-006 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 存放位置 | `06-REL发布部署与变更管理/` |

## 1. 目的

通过两套完整环境（蓝 / 绿）一键切换流量，实现发布零停机与秒级回滚；适用于对停机零容忍的核心系统，发布失败时切回原环境即可。

## 2. 适用范围

适用于 Kubernetes 1.29（两套 Deployment + Service 切换）、Docker + Nginx 双 upstream、传统主机双机房 / 双目录部署；MySQL 8.0 须支持新旧版本并行，Redis 7 须双环境独立 key 前缀或共享兼容。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| 发布负责人 | 部署绿环境、切换流量、宣布完成 |
| 运维主管 | 批准切换与下线蓝环境 |
| 开发工程师 | 提供制品与兼容说明 |
| DBA | 准备数据库兼容脚本 |
| 业务负责人 | 确认切换窗口与业务影响 |

## 4. 前置条件

- 账号：K8s 命名空间管理员、Nginx 主机 SSH、MySQL 8.0、堡垒机账号。
- 工具：`kubectl`、Helm 3、Nginx、Docker、`curl`、Prometheus + Grafana。
- 备份：蓝环境制品与配置、数据库 `mysqldump`、Redis `BGSAVE`、Nginx 配置备份。
- 变更单：按 OPS-REL-001 批准；发布前检查 OPS-REL-002 全通过。
- 窗口：维护窗口内执行；绿环境须与蓝环境规格一致（CPU、内存、磁盘）。

## 5. 操作步骤

### 5.1 确认蓝环境为当前生产（目的：明确基线）

```bash
kubectl get pods -n prod -l env=blue -o wide
curl -fsS https://example.com/healthz && echo BLUE_OK
```

预期结果：蓝环境健康，记录当前版本与指标。

### 5.2 部署绿环境（目的：新版本就绪）

```bash
# K8s：部署绿 Deployment（不接流量）
kubectl apply -f deploy-green-v2.4.1.yaml
kubectl rollout status deploy/app-green -n prod --timeout=300s
# Nginx：green upstream 暂不启用
sudo cp -a /etc/nginx/conf.d/app.conf /etc/nginx/conf.d/app.conf.bak
```

预期结果：绿 Pod 全部 `Ready`，健康检查通过。

### 5.3 绿环境自测（目的：切换前验证）

```bash
# 直连绿环境端口验证
curl -fsS http://green-host:8080/healthz && echo GREEN_OK
kubectl logs -n prod -l env=green --tail=200
```

预期结果：绿环境接口、日志、数据库连接均正常。

### 5.4 切换流量至绿（目的：零停机发布）

```bash
# 方式一：K8s Service selector 切换
kubectl patch svc app -n prod -p '{"spec":{"selector":{"env":"green"}}}'
# 方式二：Nginx upstream 切换
sudo nginx -t && sudo systemctl reload nginx
```

预期结果：流量全部进入绿环境，`curl` 外部健康检查 200。

### 5.5 切换后验证（目的：确认业务）

执行 OPS-REL-008：核心接口、登录冒烟、Grafana 观察 15 分钟（错误率 <1%、P99 上升 ≤20%）。

预期结果：全部通过。

### 5.6 保留蓝环境观察期（目的：可秒级回滚）

蓝环境保留 ≥30 分钟（或 1 个发布周期），不删除、不降配。

预期结果：异常时可立即切回蓝。

### 5.7 下线蓝环境（目的：收尾）

```bash
kubectl delete deploy/app-blue -n prod
docker image prune -f --filter "until=72h"
```

预期结果：仅绿环境运行，旧镜像保留 72 小时。

### 5.8 角色互换（目的：下次发布复用）

将绿环境标记为新“蓝”，下次发布部署新的“绿”，循环使用。

预期结果：环境命名与台账已更新。

## 6. 验证方法

- 切换后外部健康检查 200；`kubectl rollout status` 成功。
- Grafana 30 分钟无告警（磁盘 >80%、CPU/内存 >85% 5 分钟）。
- 业务冒烟通过。

## 7. 回滚 / 恢复方法

切回蓝环境：

```bash
kubectl patch svc app -n prod -p '{"spec":{"selector":{"env":"blue"}}}'
# 或恢复 Nginx 配置
sudo cp -a /etc/nginx/conf.d/app.conf.bak /etc/nginx/conf.d/app.conf
sudo nginx -t && sudo systemctl reload nginx
```

预期结果：5 分钟内流量恢复蓝环境。

## 8. 异常处理

| 异常 | 处理 |
|---|---|
| 绿环境 Pod 不 Ready | 查日志、资源、磁盘；修复后重新自测 |
| 切换后接口 502 | 查 Service selector / upstream 与端口 |
| 数据库不兼容 | 暂停切换，执行兼容脚本后重试 |
| 蓝环境误删 | 从备份恢复并重新部署 |

## 9. 注意事项

- 切换前绿环境必须自测通过，禁止带病切换。
- 蓝环境观察期内禁止删除。
- 危险操作前备份、双人复核。
- 切换是“单点”操作，切换前确认回滚命令已备好。

## 10. 执行记录模板

| 执行人 | 执行时间 | 主机 / 系统 | 蓝版本 | 绿版本 | 切换结果 | 用时（分钟） | 异常 | 审批人 |
|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  | 成功 / 回滚 |  |  |  |

## 11. 相关 SOP 链接

- OPS-REL-001 变更申请与审批流程
- OPS-REL-002 应用发布前检查清单
- OPS-REL-003 应用标准发布
- OPS-REL-004 应用回滚
- OPS-REL-005 灰度发布
- OPS-REL-008 发布后验证
