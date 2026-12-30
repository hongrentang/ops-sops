# OPS-CLOUD-001 云服务器创建与初始化 SOP

## 文档信息

| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-CLOUD-001 |
| 名称 | 云服务器（ECS/CVM）创建与初始化 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

规范阿里云 ECS 与腾讯云 CVM 云服务器的创建、命名、网络与系统初始化流程，确保新建实例规格、镜像、安全组与基线配置符合标准，降低配置漂移与上线故障风险。

## 2 适用范围

- 适用于阿里云 ECS、腾讯云 CVM 的新建服务器，含 Rocky 9 与 Ubuntu 22.04 系统。
- 适用于 Web、MySQL 8.0、Redis 7、Docker 与 Kubernetes 1.29 节点主机创建。

## 3 角色与职责

| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 按本 SOP 创建实例、初始化系统并完成验证 |
| 运维主管 | 审核规格、地域与命名，批准 P0 变更 |
| 应用负责人 | 提供应用端口、域名与数据盘需求 |
| 安全管理员 | 审核安全组规则与密钥权限 |

## 4 前置条件

- 已开通云账号与 RAM/IAM 运维子账号，具备 ECS/CVM 创建权限。
- 已确认地域、可用区、VPC 与子网，子网可用 IP 不少于 10 个。
- 已准备 Rocky 9 或 Ubuntu 22.04 云镜像，镜像状态为“可用”。
- 已准备 SSH 密钥对或密码，密钥文件权限为 600。
- 已确认规格需求：vCPU、内存、系统盘与数据盘容量。

## 5 操作步骤

**步骤 1：确认规格与命名**

操作：在云控制台或 CLI 确认实例类型、地域、可用区；命名格式为 `env-role-index`，如 `prod-web-01`，环境仅用 prod/test/dev。
预期结果：规格满足需求（生产内存不少于 4 GiB、vCPU 不少于 2 核），命名唯一且符合规范。

**步骤 2：创建 VPC 与子网（如已存在则跳过）**

操作：阿里云执行 `aliyun vpc CreateVpc --RegionId cn-hangzhou --CidrBlock 10.0.0.0/16`；腾讯云在控制台新建 VPC 10.0.0.0/16 与子网 10.0.1.0/24。
预期结果：VPC 状态为可用，子网掩码为 /24，可用 IP 不少于 240 个。

**步骤 3：创建安全组并绑定**

操作：新建安全组，仅放行 22/tcp（运维 IP 段）、80/tcp、443/tcp；创建实例时绑定该安全组。
预期结果：安全组入方向规则不少于 3 条且无 0.0.0.0/0 的 22 端口放行，规则生效时间 ≤ 60 秒。

**步骤 4：创建云服务器实例**

操作：阿里云执行 `aliyun ecs RunInstances --RegionId cn-hangzhou --ImageId <镜像ID> --InstanceType <规格> --SecurityGroupId <安全组ID> --VpcId <VPC> --VSwitchId <子网> --InternetMaxBandwidthOut 10`；腾讯云执行 `tencentcloud RunInstances` 指定同等参数。
预期结果：实例状态为 Running，公网带宽不低于 10 Mbps，系统盘不少于 40 GiB。

**步骤 5：绑定弹性公网 IP（EIP）**

操作：为实例绑定 EIP，带宽设置为 10 Mbps，线路为 BGP；记录公网 IP 与内网 IP。
预期结果：EIP 绑定状态为已绑定，`ping <公网IP>` 丢包率 ≤ 5%，延迟 ≤ 50 ms。

**步骤 6：登录并确认系统版本**

操作：`ssh -i ~/.ssh/id_ed25519 root@<公网IP>`；Rocky 9 执行 `cat /etc/os-release | grep VERSION_ID`，Ubuntu 22.04 执行 `lsb_release -a`。
预期结果：登录成功，Rocky 9 显示 `VERSION_ID="9"`，Ubuntu 显示 `22.04`，登录耗时 ≤ 10 秒。

**步骤 7：配置主机名、时区与 locale**

操作：`hostnamectl set-hostname prod-web-01`；`timedatectl set-timezone Asia/Shanghai`；`locale-gen zh_CN.UTF-8`（Ubuntu）或 `localectl set-locale LANG=zh_CN.UTF-8`（Rocky 9）。
预期结果：`hostname`、`timedatectl` 输出与预期一致，`date` 与北京时间偏差 ≤ 2 秒。

**步骤 8：更新系统与安装基础工具**

操作：Rocky 9 执行 `dnf -y update && dnf -y install vim curl wget net-tools iproute lsof`；Ubuntu 执行 `apt update && apt -y upgrade && apt -y install vim curl wget net-tools iproute2 lsof`。
预期结果：`dnf`/`apt` 返回码为 0，`curl --version` 可正常输出版本信息。

**步骤 9：配置防火墙与 SELinux**

操作：Rocky 9 执行 `firewall-cmd --permanent --add-service=http,https,ssh && firewall-cmd --reload`，SELinux 设为 enforcing；Ubuntu 执行 `ufw allow 22,80,443/tcp && ufw --force enable`。
预期结果：`firewall-cmd --list-services` 或 `ufw status` 显示 22/80/443 已放行，`getenforce` 显示 Enforcing。

**步骤 10：安装监控与交付验收**

操作：安装 Node Exporter 并监听 9100；执行 `systemctl enable --now node_exporter`；将实例 IP、规格与安全组信息登记台账。
预期结果：`curl http://localhost:9100/metrics | head` 有输出，Prometheus 目标状态为 UP，台账记录完整。

## 6 验证方法

- 执行 `uptime` 与 `free -h`，确认负载与内存无异常，内存可用不低于总量的 50%。
- 执行 `ss -tlnp`，确认 22/80/443 监听状态与安全组一致。
- 在 Grafana 中确认 Node Exporter 面板数据刷新间隔 ≤ 60 秒。
- 抽查 1 台同批次实例，重复步骤 6 至 9 的验证，全部通过方可交付。

## 7 回滚/恢复方法

- 误建实例：先解绑 EIP，再在控制台释放实例，释放后确认状态为“已释放”且费用停止计费。
- 初始化错误：通过云控制台“更换操作系统”恢复为原始镜像，或从快照回滚，恢复后重新执行步骤 6 至 10。
- 保留最近 1 份系统盘快照，保留周期不少于 7 天。

## 8 异常处理

- 创建失败且提示配额不足：提升配额或更换可用区，等待 5 分钟后重试，仍失败则升级运维主管。
- SSH 登录超时：检查安全组 22 端口与公网带宽，`ping` 丢包率 > 20% 时更换 EIP。
- 系统更新失败：执行 `dnf clean all` 或 `apt clean` 后重试，失败 2 次则更换镜像重建。

## 9 注意事项

- 生产实例禁止使用 root 密码直连互联网，优先使用密钥登录。
- 系统盘与数据盘分开规划，数据盘挂载后设置 `noatime` 以减少 IO。
- 创建前确认快照策略，MySQL 8.0 与 Redis 7 主机需单独规划数据盘。

## 10 执行记录模板

| 执行日期 | 执行人 | 实例名称 | 地域/可用区 | 规格 | 系统版本 | 公网 IP | 结果 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 | 运维工程师 | prod-web-01 | cn-hangzhou / 可用区 A | 2 核 4 GiB | Rocky 9 | 47.x.x.x | 通过 |

## 11 相关 SOP 链接

- [OPS-CLOUD-002 云服务器扩容、规格变更 SOP](./OPS-CLOUD-002-云服务器扩容规格变更.md)
- [OPS-CLOUD-003 云磁盘扩容与快照管理 SOP](./OPS-CLOUD-003-云磁盘扩容与快照管理.md)
- [OPS-CLOUD-004 云安全组规则管理 SOP](./OPS-CLOUD-004-云安全组规则管理.md)
- [DB-014 MySQL 8.0 主从复制配置 SOP](../04-DB数据库运维/DB-014-MySQL主从复制配置.md)
