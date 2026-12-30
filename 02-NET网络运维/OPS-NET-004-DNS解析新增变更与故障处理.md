# OPS-NET-004 DNS 解析新增、变更与故障处理 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-NET-004 |
| 文档名称 | DNS 解析新增、变更与故障处理 SOP |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用环境 | 云 DNS（阿里云 DNS / 腾讯云 DNSPod / 华为云 DNS）、BIND 9、Unbound、Windows Server DNS、Linux Rocky 9 / Ubuntu 22.04 |

---

## 1. 目的

规范域名 A/AAAA/CNAME/MX/TXT 记录的新增、变更与故障处理流程，保障解析正确率 100%、权威解析响应时间 ≤ 100 ms、全球生效时间可控，避免因 TTL、主从同步与递归故障导致业务无法访问。

## 2. 适用范围

适用于公司主域名及其子域名的解析管理，包括新增记录、IP 变更、故障切换、DNS 服务器巡检与恢复；不包含 CDN 加速配置（见 OPS-NET-010）与负载均衡变更（见 OPS-NET-003）。

## 3. 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师（执行人） | 提交解析变更、执行验证、处理一般解析故障 |
| 网络工程师 | 维护权威/递归 DNS 服务器与主从同步 |
| 运维主管（审核人） | 审批 P0 域名变更、确认生效与回滚 |
| 业务/产品负责人 | 确认域名、IP 与生效窗口 |

## 4. 前置条件

- **账号**：云 DNS 控制台管理员账号、DNS 服务器 `root`/`ops` 账号（sudo）。
- **工具**：`dig`、`nslookup`、`host`、`curl`、Windows PowerShell `Resolve-DnsName`、在线解析检测工具。
- **备份**：变更前导出原记录（`dig AXFR` 或控制台导出），并记录原 TTL 与值。
- **变更单**：生产域名变更须有变更单号；核心域名 TTL 建议预降至 300 秒并提前 24 小时执行。
- **窗口**：非紧急变更在维护窗口执行；故障处理可随时执行并事后补单。

## 5. 操作步骤

### 步骤 1：确认域名与目标值

- **目的**：明确记录类型、主机记录、目标 IP/CNAME 与 TTL。
- **操作**：与申请人确认域名、记录类型、目标值、生效范围，核对目标服务器 `ping` 可达。
- **预期结果**：目标 IP 连通率 100%，延迟 ≤ 50 ms。

### 步骤 2：查询当前解析状态

- **命令**：

```bash
dig @8.8.8.8 www.example.com A +short
dig www.example.com A +noall +answer +comments
nslookup -type=A www.example.com 223.5.5.5
```

- **预期结果**：记录当前值与 TTL（记录在执行记录中），`flags` 显示 `aa`（权威）或递归正常。

### 步骤 3：备份原记录

- **命令**：

```bash
dig AXFR example.com @主DNS_IP > /backup/dns/example.com.axfr.$(date +%F)
named-checkzone example.com /etc/named/example.com.zone
```

- **预期结果**：备份文件生成且非空；`named-checkzone` 返回 `loaded serial` 且无错误。

### 步骤 4：云 DNS 控制台新增/变更记录

- **操作**：登录云 DNS 控制台 → 域名解析 → 添加记录 → 填写主机记录、记录类型、TTL（默认 300 秒，核心业务变更期 60~300 秒）、记录值 → 保存。
- **预期结果**：记录状态为“启用”，控制台显示新值。

### 步骤 5：自建权威服务器修改 Zone 文件

- **操作**：编辑 `/etc/named/example.com.zone`，修改记录并将 `SOA serial` 加 1（如 `2026123001` → `2026123002`）；`named-checkzone` 校验后重载：

```bash
systemctl reload named   # 或 rndc reload example.com
journalctl -u named -n 20 --no-pager
```

- **预期结果**：重载无报错，`dig @127.0.0.1 example.com SOA +short` 返回新 serial。

### 步骤 6：验证主从同步

- **命令**：

```bash
dig @从DNS_IP www.example.com A +short
dig example.com SOA +short
```

- **预期结果**：主、从服务器返回相同值与 serial，同步延迟 ≤ 60 秒。

### 步骤 7：多节点验证生效

- **命令**：

```bash
for dns in 223.5.5.5 8.8.8.8 114.114.114.114; do
  echo "== $dns =="; dig @$dns www.example.com A +short
done
curl -sI https://www.example.com | head -n 1
```

- **预期结果**：各公共 DNS 返回一致结果；`curl` 返回 `HTTP/2 200` 或 `HTTP/1.1 200`，解析耗时 ≤ 200 ms。

### 步骤 8：验证递归与缓存刷新

- **命令**：

```bash
dig www.example.com A +stats | grep -E 'Query time|status'
nslookup www.example.com
```

- **预期结果**：`status: NOERROR`，`Query time` ≤ 100 ms；旧缓存需在 TTL 到期后刷新，TTL ≤ 300 秒时应在 5 分钟内生效。

### 步骤 9：故障处理——解析超时/错误

- **命令**：

```bash
dig www.example.com A +trace
ss -lntup | grep -E ':53'
systemctl status named unbound
tail -n 50 /var/log/named/named.log
```

- **预期结果**：定位到权威服务器宕机、Zone 语法错误或递归故障；按日志重启服务或修复 Zone 后，`dig` 返回 `NOERROR`。

### 步骤 10：故障切换到备用 IP

- **操作**：将 A 记录切换至备用 IP/负载均衡 VIP，TTL 降至 60 秒；验证后 10 分钟内确认业务恢复。
- **预期结果**：`curl` 访问成功率 ≥ 99%，切换后 10 分钟内恢复。

## 6. 验证方法

1. `dig` 从至少 3 个公共 DNS 查询结果一致。
2. `curl -sI https://域名` 返回 200，DNS 解析耗时 ≤ 200 ms。
3. 主从 serial 一致，`named-checkzone` 无错误。
4. 业务方确认页面/接口可访问。

## 7. 回滚/恢复

1. 在云 DNS 控制台将记录值改回步骤 2 记录的原值，TTL 恢复原值。
2. 自建 DNS：将 Zone 文件恢复备份版本，serial 再加 1，`rndc reload`。
3. 验证：`dig` 返回原值且 `curl` 恢复 200；回滚应在 10 分钟内完成。

## 8. 异常处理

| 异常现象 | 处理方法 |
|---|---|
| 解析返回旧 IP | 检查 TTL，等待到期或临时降 TTL 至 60 秒并强制刷新 |
| `SERVFAIL` | 检查权威服务器 `systemctl status named` 与 Zone 语法 |
| 主从 serial 不一致 | 在主服务器 `rndc reload`，从服务器 `rndc reload` 并查日志 |
| 仅部分地区解析异常 | 检查运营商 DNS 缓存，切换至备用权威服务器 |
| `NXDOMAIN` | 确认主机记录拼写与记录类型，检查 NS 委派 |

## 9. 注意事项

- 变更前务必降低 TTL 并提前执行，避免长 TTL 导致回滚缓慢。
- 每次 Zone 修改必须递增 serial，否则从服务器不更新。
- 生产域名变更禁止在业务高峰（10:00–22:00）执行，除非故障处理。
- CNAME 与 A 记录不能同名共存；MX 记录需确认邮件系统同步。
- 变更后至少保留 24 小时观察期，记录在案。

## 10. 执行记录模板

| 字段 | 内容 |
|---|---|
| 执行日期 | 2026-12-30 |
| 变更单号 | CHG-____ |
| 域名/主机记录 | |
| 记录类型/变更前 → 变更后 | |
| TTL | |
| 执行人 | |
| 验证结果（dig/curl） | |
| 生效时间 | |
| 审核人签字 | |

## 11. 相关 SOP 链接

- [OPS-NET-001 网络日常巡检](OPS-NET-001-网络日常巡检.md)
- [OPS-NET-003 负载均衡配置与变更](OPS-NET-003-负载均衡配置与变更.md)
- [OPS-NET-007 网络连通性故障排查](OPS-NET-007-网络连通性故障排查.md)
- [OPS-NET-010 CDN 配置与缓存刷新](OPS-NET-010-CDN配置与缓存刷新.md)
- [OPS-REL-001 变更申请与审批流程](../07-REL发布部署/OPS-REL-001-变更申请与审批流程.md)
