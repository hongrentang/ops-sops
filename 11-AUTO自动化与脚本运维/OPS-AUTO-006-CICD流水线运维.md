# OPS-AUTO-006 CI/CD流水线运维 SOP

## 文档信息

| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-AUTO-006 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

本 SOP 规定 CI/CD 流水线的配置、发布、监控与回滚流程，保障交付效率与质量。

适用于 GitLab CI、Jenkins 与 GitHub Actions 构建与部署 MySQL 8.0、Redis 7、Docker 与 Kubernetes 1.29 应用。

流水线平均构建时长目标不大于 15 分钟，成功率不低于 95%。

## 2 适用范围

适用于 Rocky Linux 9 与 Ubuntu 22.04 上的自建 Runner 与 Agent 节点。

适用于微服务、前端静态站点与中间件镜像的持续集成与持续部署。

不适用于手动发布与热修复，相关流程见发布管理制度。

## 3 角色与职责

| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 维护流水线配置、Runner 与部署脚本 |
| 开发工程师 | 编写代码、提交流水线变更、处理构建失败 |
| 运维主管 | 审核生产发布、审批回滚与紧急发布 |
| 测试工程师 | 执行流水线集成测试与发布后验证 |

## 4 前置条件

1. Runner 主机已安装 Docker 24.x、kubectl 1.29、Helm 3.x，执行 `docker --version` 核实。
2. 代码仓库已配置 SSH 密钥与流水线变量，变量权限为仅流水线可见。
3. Kubernetes 1.29 集群可通过 `kubectl get nodes` 访问，节点状态均为 Ready。
4. 镜像仓库地址与账号已配置，拉取速率不低于 10 MB/s。
5. 已配置制品库与缓存目录 `/var/cache/ci`，剩余空间大于 20 GB。
6. 已确认生产发布窗口为工作日 10:00–18:00，冻结期除外。

## 5 操作步骤

### 步骤 1：确认流水线配置变更

- 操作：执行 `git diff .gitlab-ci.yml` 或查看 Actions 工作流文件变更。
- 预期结果：变更仅涉及预期 Job，YAML 语法校验退出码为 0。

### 步骤 2：注册与检查 Runner

- 操作：执行 `gitlab-runner list`，确认 Runner 状态为 online，版本与服务器一致。
- 预期结果：Runner 数量不低于 2 个，离线时长不大于 5 分钟。

### 步骤 3：手动触发流水线

- 操作：在流水线界面选择分支与提交，点击 Run Pipeline，或执行 `glab ci pipeline run`。
- 预期结果：Pipeline ID 生成，状态为 pending，Job 数量与配置一致。

### 步骤 4：监控构建阶段

- 操作：执行 `glab ci status` 或查看 Jenkins 构建日志，重点关注 test 与 build Job。
- 预期结果：单元测试通过率 100%，构建耗时不大于 15 分钟。

### 步骤 5：构建与推送镜像

- 操作：执行 `docker build -t registry.example.com/app:$(git rev-parse --short HEAD) .`，再 `docker push`。
- 预期结果：镜像大小不大于 500 MB，推送退出码为 0，标签包含提交哈希。

### 步骤 6：部署至 Kubernetes 1.29

- 操作：执行 `kubectl -n prod set image deployment/app app=registry.example.com/app:<tag>`。
- 预期结果：`kubectl rollout status deployment/app -n prod` 在 5 分钟内显示成功。

### 步骤 7：部署至 Docker 主机

- 操作：执行 `docker compose -f docker-compose.yml up -d`，确认容器状态为 Up。
- 预期结果：`docker ps` 显示容器 healthy，重启次数为 0。

### 步骤 8：执行健康检查

- 操作：执行 `curl -f http://app.example.com/health`，预期返回 `{"status":"ok"}`。
- 预期结果：HTTP 状态码为 200，响应时间不大于 2 秒。

### 步骤 9：配置流水线缓存与并发

- 操作：在 `.gitlab-ci.yml` 中设置 `cache: paths: [node_modules, .cache]` 与 `resource_group: prod-deploy`。
- 预期结果：二次构建耗时较首次缩短不低于 30%，生产部署互斥生效。

### 步骤 10：配置告警与看板

- 操作：在 Prometheus 中添加规则 `job:duration_seconds > 900`，Grafana 面板展示成功率。
- 预期结果：构建超 15 分钟触发告警，Grafana 最近 24 小时成功率不低于 95%。

## 6 验证方法

1. 执行 `kubectl get pods -n prod`，确认 Pod 状态均为 Running，重启次数为 0。
2. 执行 `curl -s http://app.example.com/health | grep ok`，确认服务正常。
3. 查看流水线历史，确认最近 10 次构建成功率不低于 90%。
4. 执行 `docker images`，确认镜像标签与提交哈希一致。
5. 在 Grafana 查看 `ci_pipeline_duration_seconds`，P95 不大于 15 分钟。

## 7 回滚/恢复方法

1. Kubernetes 回滚：执行 `kubectl rollout undo deployment/app -n prod`，等待 3 分钟。
2. Docker 回滚：执行 `docker compose down` 后用上一版本镜像 `docker compose up -d`。
3. 流水线回滚：`git revert <commit>` 后重新触发流水线，确认状态为 success。
4. Runner 恢复：`systemctl restart gitlab-runner`，执行 `gitlab-runner verify`。
5. 镜像回滚：`docker pull registry.example.com/app:<上一版本>`，重新部署并健康检查。

## 8 异常处理

| 异常现象 | 处理方法 |
| --- | --- |
| Runner 离线 | 检查 `systemctl status gitlab-runner`，重启服务 |
| 构建超时（大于 15 分钟） | 清理缓存，升级 Runner 规格至 4 核 8 GB |
| 测试失败 | 查看日志定位用例，修复后重新触发流水线 |
| 部署卡住（大于 5 分钟） | 执行 `kubectl rollout history`，手动 `kubectl rollout undo` |
| 镜像拉取失败 | 检查仓库凭证，执行 `docker login` 后重试 |

## 9 注意事项

1. 生产流水线变更必须经运维主管审核，禁止直接推送至 main 分支。
2. 密钥必须存放于流水线变量或 Vault，不得硬编码在 YAML 中。
3. 每次发布前必须备份当前镜像标签与 Deployment YAML。
4. 冻结期（每月最后 1 天）禁止非紧急发布，紧急发布需审批。
5. 流水线日志保留 30 天，存放于 Runner 本地与制品库。

## 10 执行记录模板

| 日期 | 执行人 | 流水线 ID | 分支/提交 | 构建时长 | 部署环境 | 健康检查 | 结果 | 备注 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 | 李四 | 12345 | main/a1b2c3d | 12 分钟 | prod | 200 OK | 成功 | 例行发布 |
|  |  |  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- [OPS-AUTO-005 自动化备份脚本 SOP](OPS-AUTO-005-自动化备份脚本.md)
- [OPS-AUTO-007 自动化任务失败处理 SOP](OPS-AUTO-007-自动化任务失败处理.md)
- [DB-014 MySQL 数据库运维 SOP](../04-DB数据库运维/DB-014-MySQL数据库运维.md)
- [BKP-005 备份与灾备 SOP](../08-BKP备份与灾备/BKP-005-备份与灾备.md)
