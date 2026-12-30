# OPS-NET-010 CDN配置与缓存刷新 SOP

| 项目 | 内容 |
| --- | --- |
| 编号 | OPS-NET-010 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

本规程规范 CDN 加速域名的接入、源站配置、缓存规则、HTTPS 证书、缓存刷新与回源验证流程，确保静态资源加速命中率不低于 90%，刷新生效时间不超过 10 分钟，源站压力降低 60% 以上。

缓存刷新须可按 URL、目录、Tag 精确执行，刷新后抽样验证命中率与内容一致率 100%。

## 2 适用范围

适用于阿里云 CDN、腾讯云 EdgeOne、Cloudflare 等主流 CDN 服务，覆盖静态资源（图片、JS、CSS）、视频点播与 API 加速场景。

适用于 Rocky Linux 9 / Ubuntu 22.04 源站 Nginx、Kubernetes 1.29 Ingress、Docker 容器源站，源站系统为 MySQL 8.0 / Redis 7 支撑的业务。

不适用于 DNS 解析变更（见 OPS-NET-006）、端口开放（见 OPS-NET-009）与数据库版本升级（见 OPS-DB-014）。

## 3 角色与职责

| 角色 | 职责 |
| --- | --- |
| 运维工程师 | 配置 CDN、刷新缓存、验证命中率与回源状态 |
| 运维主管 | 审批域名接入与全量刷新，审核刷新报告 |
| 前端负责人 | 提供资源清单，确认刷新后页面显示正确 |
| 网络安全工程师 | 审核 HTTPS 证书、HTTP/2 与回源鉴权配置 |

执行人须持有 CDN 控制台管理员权限，权限范围限定为指定加速域名，不超过 3 个域名。

## 4 前置条件

1. 已确认源站 IP、端口与协议（HTTP 80 / HTTPS 443），源站 `curl -I` 返回 200，延迟不超过 200 ms。
2. 运维跳板机 Rocky 9 / Ubuntu 22.04 已安装 `curl`、`wget`、`jq`、`dig`，CDN API Token 有效期不少于 30 天。
3. 已确认域名备案与 ICP 备案完成，DNS 解析可切换至 CDN CNAME，TTL 不超过 300 秒。
4. 已确认源站 Nginx / Ingress 配置已备份，备份文件存放于 `/data/netbackup/nginx-20261230.conf`。
5. 已确认 Prometheus / Grafana CDN 命中率面板正常，`cdn_hit_rate` 指标采集间隔 60 秒。

## 5 操作步骤

**步骤 1：创建加速域名与源站配置。**

在 CDN 控制台新建加速域名，填写源站地址、源站端口、回源协议，保存后状态为“配置中”。

预期结果：域名创建成功，配置生效时长不超过 30 分钟，源站连通性测试返回成功。

**步骤 2：配置缓存规则（TTL 与缓存键）。**

```bash
# 示例：静态资源缓存 86400 秒，HTML 不缓存
# 控制台规则：*.css, *.js, *.png → TTL 86400；*.html → TTL 0
curl -s https://cdn-api.example.com/v1/rules -H "Authorization: Bearer $CDN_TOKEN" | jq .
```

预期结果：规则条目数不少于 3 条，静态资源 TTL 为 86400 秒，HTML TTL 为 0，规则优先级从高到低排列无冲突。

**步骤 3：配置 HTTPS 与 HTTP/2。**

上传证书至 CDN 控制台，开启强制 HTTPS 跳转与 HTTP/2，证书有效期不少于 90 天。

预期结果：`curl -I https://<域名>/` 返回 200，`--http2` 协商成功，证书剩余有效期显示不少于 90 天。

**步骤 4：配置回源鉴权与防盗链。**

```bash
# 源站 Nginx 回源校验示例
location / {
  if ($http_X-CDN-Token != "s3cret-token") { return 403; }
}
```

预期结果：无 Token 回源返回 403，带 Token 回源返回 200，防盗链 Referer 白名单条目数不少于 2 条。

**步骤 5：切换 DNS 解析至 CDN CNAME。**

```bash
dig +short <域名>   # 应返回 CDN CNAME，如 cdn.example.net
nslookup <域名> 223.5.5.5
```

预期结果：解析结果为 CDN CDN CNAME，TTL 不超过 300 秒，切换后 10 分钟内全球生效率达到 95%。

**步骤 6：验证缓存命中率。**

```bash
curl -s -D - -o /dev/null https://<域名>/static/logo.png | grep -i "x-cache"
# 连续请求 10 次，统计 HIT 比例
for i in $(seq 1 10); do curl -s -D - -o /dev/null https://<域名>/static/logo.png | grep -i "x-cache"; done
```

预期结果：首次请求 `MISS`，后续 9 次 `HIT`，命中率不低于 90%，响应时间不超过 200 ms。

**步骤 7：按 URL 精确刷新缓存。**

```bash
curl -s -X POST https://cdn-api.example.com/v1/purge -H "Authorization: Bearer $CDN_TOKEN" \
  -d '{"type":"url","urls":["https://<域名>/static/logo.png","https://<域名>/static/app.js"]}'
```

预期结果：接口返回任务 ID，刷新状态为“处理中”，提交后 5 分钟内状态变更为“已完成”。

**步骤 8：按目录或 Tag 批量刷新。**

```bash
curl -s -X POST https://cdn-api.example.com/v1/purge -H "Authorization: Bearer $CDN_TOKEN" \
  -d '{"type":"directory","paths":["https://<域名>/static/2026-12-30/"]}'
```

预期结果：目录下全部资源刷新，任务完成后抽样 5 个 URL 均返回 `MISS` 后转 `HIT`，内容与源站一致率 100%。

**步骤 9：刷新后验证内容一致性。**

```bash
curl -s https://<域名>/static/app.js | sha256sum
curl -s http://<源站IP>/static/app.js | sha256sum
```

预期结果：两次 SHA256 完全一致，文件大小一致，验证时长不超过 5 分钟。

**步骤 10：登记 Grafana 监控与执行记录。**

在 Grafana 面板确认 `cdn_hit_rate` 不低于 90%，`cdn_origin_latency` 不超过 300 ms，告警条目 0 条，填写执行记录并提交审核。

预期结果：面板绿色，命中率与源站延迟指标连续 10 分钟稳定，记录已归档至 `/data/netbackup/cdn-20261230.log`。

## 6 验证方法

1. 抽样 10 个 URL，CDN 命中率不低于 90%，响应时间不超过 200 ms。
2. 刷新后抽样 5 个 URL，内容 SHA256 与源站一致率 100%。
3. `dig` 解析结果为 CDN CNAME，TTL 不超过 300 秒。
4. HTTPS 证书剩余有效期不少于 90 天，`curl --http2` 协商成功。
5. Grafana 面板 `cdn_hit_rate` 连续 10 分钟不低于 90%，无告警。

## 7 回滚/恢复方法

1. 停止刷新任务，记录当前 CDN 配置快照与任务 ID。
2. 将 DNS 解析切回源站 IP，TTL 设为 60 秒，等待 10 分钟生效。
3. 源站 Nginx 恢复备份配置：`cp /data/netbackup/nginx-20261230.conf /etc/nginx/nginx.conf && nginx -t && systemctl reload nginx`。
4. 验证源站 `curl -I http://<源站IP>/` 返回 200，业务流量恢复时长目标不超过 20 分钟。
5. 业务负责人验收页面显示正确后关闭回滚单。

## 8 异常处理

| 异常现象 | 处理方法 | 阈值/时限 |
| --- | --- | --- |
| 命中率低于 80% | 检查 TTL 规则与缓存键，清除污染缓存 | 30 分钟内 |
| 刷新后仍旧内容 | 按 URL 重新刷新并等待 5 分钟 | 10 分钟内 |
| 回源 403 | 检查 Token 与 Referer 白名单配置 | 15 分钟内 |
| 证书过期告警 | 提前 30 天续期，剩余有效期不少于 90 天 | 24 小时内 |
| DNS 未生效 | 检查 TTL 与多地解析，`dig` 抽样 3 地 | 30 分钟内 |

## 9 注意事项

1. 全量刷新前必须经运维主管审批，全量刷新影响面为全部缓存，恢复时长不少于 30 分钟。
2. 静态资源文件名须带版本号或哈希，禁止直接覆盖同名文件。
3. 刷新任务提交后须等待状态“已完成”再验证，禁止立即抽样。
4. API Token 存放于密码柜，权限 600，禁止写入代码仓库。
5. 证书到期前 30 天须提醒，Grafana 证书面板告警阈值设为 30 天。

## 10 执行记录模板

| 日期 | 加速域名 | 操作类型 | 刷新范围 | 任务 ID | 命中率 | 执行人 | 审核人 | 结果 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-30 | static.example.com | URL 刷新 | 2 个 URL | PURGE-20261230-001 | 92% | 张三 | 李四 | 成功 |

## 11 相关 SOP 链接

- [OPS-NET-008 交换机/路由器配置备份与恢复](OPS-NET-008-交换机路由器配置备份与恢复.md)
- [OPS-NET-009 端口与服务开放申请](OPS-NET-009-端口与服务开放申请.md)
- [OPS-DB-014 数据库版本升级](../04-DB数据库运维/OPS-DB-014-数据库版本升级.md)
- [OPS-NET-006 DNS 解析变更](../02-NET网络运维/OPS-NET-006-DNS解析变更.md)
