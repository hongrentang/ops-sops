# OPS-CLOUD-013 容器镜像仓库管理与清理 SOP

| 项目 | 内容 |
|---|---|
| 编号 | OPS-CLOUD-013 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 每周 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

本文档规定私有容器镜像仓库（Harbor / Docker Registry）的镜像推送、标签规范、保留策略与清理流程。
通过定期清理悬空镜像、过期标签与未引用层，降低仓库磁盘占用与拉取延迟，保障 Kubernetes 1.29 集群镜像拉取成功率 ≥ 99.9%。
适用于生产与预发环境每周例行清理，清理后仓库磁盘使用率应 ≤ 80%。

## 2 适用范围

- 适用对象：Harbor 2.x 私有仓库、Docker Registry 2.x，以及节点本地 Docker / containerd 镜像缓存。
- 适用系统：Rocky 9 与 Ubuntu 22.04 主机，Docker 与 Kubernetes 1.29 集群。
- 适用镜像：应用镜像、MySQL 8.0、Redis 7、Nginx 等基础镜像及中间件镜像。
- 不适用范围：公共镜像源（Docker Hub）本身的管理、镜像漏洞扫描与签名策略的制定（另见安全 SOP）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行仓库巡检、标签清理、垃圾回收与节点缓存清理。 |
| 运维主管 | 审批保留策略变更与大批量删除，确认清理结果。 |
| 应用负责人 | 确认各应用保留版本数量，负责发布新镜像。 |
| 安全负责人 | 确认镜像保留期满足审计要求（≥ 90 天）。 |

## 4 前置条件

- 已确认仓库地址、账号与 API Token，`curl <仓库>/v2/_catalog` 可正常返回（HTTP 200）。
- 已确认生产环境正在使用的镜像清单：`kubectl get pods -A -o jsonpath` 导出并去重。
- 已冻结发布：清理窗口（建议每周日 02:00–03:00）内暂停镜像推送与发布。
- 已确认保留策略：生产镜像保留最近 10 个版本，测试镜像保留 5 个版本，`latest` 标签保留 ≥ 30 天。
- Prometheus/Grafana 中仓库磁盘与拉取成功率面板可访问，告警阈值设为磁盘 ≥ 85%。

## 5 操作步骤

按“盘点 → 标记 → 删除 → 垃圾回收 → 节点清理 → 验证”顺序执行，删除前双重确认。
**步骤 1：盘点仓库镜像与磁盘。**
命令：`curl -s <仓库>/v2/_catalog`、`df -h <仓库数据目录>`；预期：镜像总数与清单一致，磁盘使用率记录在案，≥ 85% 时优先清理。
**步骤 2：导出生产在用镜像。**
命令：`kubectl get pods -A -o jsonpath='{range .items[*]}{.spec.containers[*].image}{"\n"}{end}' | sort -u`；预期：在用镜像清单完整，条数 ≥ 实际 Pod 镜像种类数。
**步骤 3：列出待清理标签。**
命令：Harbor 控制台按项目筛选，或 `curl <仓库>/v2/<name>/tags/list`；预期：待删标签均不在步骤 2 清单中，且发布日期 ≥ 30 天前。
**步骤 4：删除过期标签。**
命令：`curl -X DELETE <仓库>/v2/<name>/manifests/<digest>`（或 Harbor 控制台批量删除）；预期：删除成功率 100%，剩余版本数符合保留策略（生产 ≥ 10 个保留）。
**步骤 5：执行仓库垃圾回收。**
命令：Harbor 控制台触发 GC，或 `docker exec registry bin/registry garbage-collect /etc/docker/registry/config.yml`；预期：回收后磁盘释放 ≥ 预期未引用层大小，仓库服务重启后可用。
**步骤 6：清理悬空与未用镜像。**
命令：`docker image prune -a --filter "until=168h" -f`（仅限离线/测试节点）；预期：悬空镜像数 = 0，磁盘释放 ≥ 5 GB（视情况）。
**步骤 7：清理 Kubernetes 节点缓存。**
命令：`crictl images` 列出后 `crictl rmi <image-id>` 删除未引用镜像，或 `docker image prune`；预期：节点磁盘使用率 ≤ 85%，`kubectl get pods` 全部 Running。
**步骤 8：清理构建缓存与临时层。**
命令：`docker builder prune -a --filter "until=168h" -f`；预期：构建缓存占用 ≤ 10 GB，构建成功率 ≥ 99%。
**步骤 9：验证拉取性能。**
命令：`docker pull <核心镜像>:<tag>` 计时，`kubectl rollout restart deployment/<核心服务>`；预期：拉取耗时 ≤ 120 秒，Pod 启动成功率 ≥ 99.9%。
**步骤 10：记录与归档。**
操作：将删除清单、磁盘前后对比与 GC 日志存至 `/var/log/registry-cleanup/<日期>/`；预期：记录完整，磁盘使用率 ≤ 80%。

## 6 验证方法

- 执行 `curl <仓库>/v2/_catalog` 与 `df -h`，确认仓库可达且磁盘使用率 ≤ 80%。
- 在 Grafana 查看仓库磁盘与镜像拉取成功率，拉取失败率 ≤ 0.1%。
- 随机抽查 3 个生产镜像执行 `docker pull`，耗时均 ≤ 120 秒且校验和一致。
- 检查 Kubernetes 集群：`kubectl get pods -A` 全部 Running，ImagePullBackOff 数量 = 0。
- 检查 MySQL 8.0 / Redis 7 镜像标签仍保留，版本数 ≥ 保留策略下限。

## 7 回滚/恢复方法

- 标签误删：保留 GC 前快照（Harbor 仓库备份或镜像导出 tar），重新 `docker load` 并推送标签，验证 digest 一致。
- GC 后仓库异常：重启仓库服务 `docker compose restart registry` 或 `systemctl restart harbor`，观察日志 10 分钟。
- 节点镜像误删：重新 `docker pull` 或 `kubectl rollout restart`，Pod 恢复 Running 后再观察 15 分钟。
- 回滚后重新执行第 6 章全部验证，拉取成功率恢复至 ≥ 99.9% 后方可关闭事件。

## 8 异常处理

| 异常现象 | 阈值/判定 | 处理方法 |
|---|---|---|
| ImagePullBackOff | 持续 ≥ 5 分钟 | 检查标签是否存在、仓库连通性与拉取凭证。 |
| GC 后磁盘未下降 | 释放 < 预期 50% | 检查未引用层是否被其他标签引用，重新 GC。 |
| 仓库磁盘 ≥ 90% | df 使用率 ≥ 90% | 立即清理最旧测试镜像，必要时扩容卷。 |
| 拉取超时 | 单次 > 300 秒 | 检查网络、仓库负载，重启仓库服务后重试。 |

## 9 注意事项

- 删除前必须双重核对生产在用清单，禁止删除 `latest` 与最近 10 个生产版本。
- GC 期间暂停推送，GC 耗时通常 ≤ 30 分钟，期间拉取可能变慢。
- 节点清理仅在维护窗口执行，生产节点优先用 `crictl` 而非强制 `docker prune -a`。
- 保留策略变更需运维主管审批，审计镜像保留期不得短于 90 天。
- 所有删除操作留存清单与日志，执行记录于当日 24:00 前补录完毕。
- 清理后观察 24 小时，ImagePullBackOff 告警 > 2 次/小时需复盘。

## 10 执行记录模板

| 日期 | 执行人 | 仓库 | 清理前磁盘 | 清理后磁盘 | 删除镜像数 | 结果 | 备注 |
|---|---|---|---|---|---|---|---|
| 2026-12-30 |  |  |  |  |  | 成功/失败 |  |
|  |  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- [OPS-CLOUD-012 Kubernetes集群升级 SOP](OPS-CLOUD-012-Kubernetes集群升级.md)
- [OPS-CLOUD-014 云资源成本巡检与闲置资源清理 SOP](OPS-CLOUD-014-云资源成本巡检与闲置资源清理.md)
- [DB-014 MySQL 主从复制配置 SOP](../04-DB数据库运维/DB-014-MySQL主从复制配置.md)（示例引用，按实际编号调整）
- [BKP-005 数据库备份与恢复 SOP](../08-BKP备份与灾备/BKP-005-数据库备份与恢复.md)（示例引用，按实际编号调整）
