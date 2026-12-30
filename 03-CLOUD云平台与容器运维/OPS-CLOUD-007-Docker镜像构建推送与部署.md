# OPS-CLOUD-007 Docker 镜像构建、推送与部署 SOP

| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-CLOUD-007 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

本 SOP 规范 Docker 镜像的 Dockerfile 编写、多阶段构建、镜像标签规范、
私有仓库推送与生产部署流程。目标是保证镜像构建可复现、推送成功率
不低于 99.9%、部署后服务 5 分钟内恢复，并为 Kubernetes 1.29 滚动更新
提供统一、版本可追溯的镜像交付标准。

## 2 适用范围

- 适用于 Rocky 9 / Ubuntu 22.04 上 Docker Engine 24.x 的镜像构建与部署。
- 适用于业务应用、MySQL 8.0、Redis 7、Prometheus、Grafana 等镜像。
- 适用于 Harbor / ACR / TCR 私有仓库的推送、拉取与保留策略。
- 适用于 Docker Compose 与 Kubernetes 1.29 的部署、回滚与扩缩容。

## 3 角色与职责

| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 执行构建、推送与部署，维护镜像标签与仓库权限。 |
| 运维主管 | 审批 P0 生产部署与回滚，复核镜像版本与变更记录。 |
| 应用开发人员 | 提供 Dockerfile、构建上下文与应用启动命令。 |
| 安全审计人员 | 每月扫描镜像高危漏洞（Critical 不得超过 0 个）。 |

## 4 前置条件

- 操作系统为 Rocky 9 或 Ubuntu 22.04，Docker Engine 24.x、Compose 2.x。
- 已登录私有仓库，`docker login` 成功，账号具备 push 与 pull 权限。
- 已准备 Dockerfile、`.dockerignore` 与构建所需依赖缓存。
- 已确认目标环境：Docker 主机或 Kubernetes 1.29 集群、命名空间与节点。
- 已确认回滚镜像标签：上一生产版本保留，镜像仓库保留不少于 30 天。

## 5 操作步骤

生产构建须在干净环境执行，部署前先在测试环境验证镜像启动。

### 步骤 1：编写并评审 Dockerfile

操作：使用多阶段构建，基础镜像固定版本，设置非 root 用户运行。
预期：镜像层数不超过 12 层，`.dockerignore` 已排除 `.git` 与 `node_modules`。

### 步骤 2：本地构建镜像并打标签

操作：`docker build -t registry.example.com/app:v1.2.3 .` 与 `latest` 双标签。
预期：构建成功，`docker images` 显示镜像大小符合基线（业务镜像小于 1 GB）。

### 步骤 3：本地运行冒烟测试

操作：`docker run --rm -p 8080:8080 app:v1.2.3` 后 `curl localhost:8080/health`。
预期：容器状态为 Up，健康检查返回 200，启动时间小于 30 秒。

### 步骤 4：扫描镜像安全漏洞

操作：`docker scan` 或 Trivy 扫描，修复 Critical 与 High 漏洞。
预期：Critical 漏洞为 0 个，High 漏洞不超过 3 个且有修复计划。

### 步骤 5：推送镜像至私有仓库

操作：`docker push registry.example.com/app:v1.2.3`，推送后验证 digest。
预期：推送成功，仓库中可查到相同 digest，推送耗时小于 5 分钟。

### 步骤 6：拉取并校验镜像完整性

操作：在目标主机执行 `docker pull` 并比对 `docker inspect` 的 digest。
预期：拉取成功，digest 与推送端一致，本地镜像版本正确。

### 步骤 7：使用 Compose 或 K8s 部署

操作：`docker compose up -d` 或 `kubectl set image deployment/app app=...:v1.2.3`。
预期：Pod/容器 Ready，滚动更新完成率 100%，可用副本数等于期望数。

### 步骤 8：验证服务与监控

操作：访问业务接口，检查日志、CPU 与内存，接入 Prometheus/Grafana。
预期：接口成功率不低于 99.9%，CPU 小于 80%、内存小于 85%，无重启。

### 步骤 9：清理旧镜像与保留策略

操作：删除本地无用镜像，仓库保留最近 30 天与最近 10 个版本。
预期：磁盘占用下降 20% 以上，旧版本仍可按标签回滚。

## 6 验证方法

- `docker ps` 或 `kubectl get pods -w` 确认容器/Pod 状态为 Running/Ready。
- 连续请求业务接口 20 次，成功率 100%，P95 延迟小于 1 秒。
- 检查 `docker logs` 或 `kubectl logs` 近 10 分钟无 ERROR 级别日志。
- 在 Grafana 查看容器 CPU、内存与重启次数，重启次数为 0。

## 7 回滚/恢复方法

- 部署异常：Compose 使用上一标签 `up -d`，K8s 执行 `kubectl rollout undo`。
- 镜像拉取失败：检查仓库网络与凭证，重新 `docker login` 后拉取。
- 容器反复重启：`docker ps -a` 查退出码，`docker logs` 定位后回滚版本。

## 8 异常处理

| 异常现象 | 排查与处理 |
| --- | --- |
| 构建缓存失效 | 检查 Dockerfile 层顺序，先 COPY 依赖文件再 COPY 代码。 |
| 推送 401/403 | 重新 `docker login`，确认账号 push 权限与令牌未过期。 |
| 容器 Exit 137 | 内存不足或 OOM，调大 `--memory` 或 limits，检查内存峰值。 |
| K8s ImagePullBackOff | 检查镜像名、标签与 ImagePullSecrets，`kubectl describe pod` 定位。 |

## 9 注意事项

- 禁止仅用 `latest` 部署生产，生产必须使用不可变的版本标签或 digest。
- 基础镜像与依赖版本必须锁定，构建环境与生产环境保持一致。
- 部署前备份当前版本配置，生产部署保留观察期 30 分钟再清理。

## 10 执行记录模板

| 执行日期 | 执行人 | 应用 | 镜像标签 | 环境 | 部署方式 | 验证结果 | 审核人 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 |  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- [OPS-CLOUD-005 对象存储使用与权限管理](OPS-CLOUD-005-对象存储使用与权限管理.md)
- [OPS-CLOUD-006 云负载均衡配置与健康检查](OPS-CLOUD-006-云负载均衡配置与健康检查.md)
- [OPS-CLOUD-008 Docker 容器故障排查与重启](OPS-CLOUD-008-Docker容器故障排查与重启.md)
- [BKP-005 备份与灾备策略](BKP-005-备份与灾备策略.md)
