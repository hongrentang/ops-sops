# OPS-MON-006 日志采集（ELK / Loki）配置 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-MON-006 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Elasticsearch + Logstash/Filebeat、Grafana Loki + Promtail、Kibana |

## 1 目的

规范 ELK（Elasticsearch + Logstash/Filebeat + Kibana）与 Loki（Grafana Loki + Promtail）两套日志采集链路的配置、接入与验证，使应用日志、系统日志在 1 分钟内入库、可按服务/级别/主机检索，采集丢失率 <1%，为故障定位（OPS-MON-001、OPS-INC-004）提供统一日志源。

## 2 适用范围

适用于新增服务接入日志采集、ELK/Loki 节点参数调整、Filebeat/Promtail/Logstash 升级与故障恢复。不含日志保留归档策略制定（见 OPS-MON-008）、告警规则新建（见 OPS-MON-002）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师（执行） | 配置采集端、验证入库、处理采集中断 |
| 运维主管 | 审核配置变更与容量评估 |
| 应用负责人 | 提供日志路径、格式与级别定义，确认字段映射 |

## 4 前置条件

- 账号：ES/Loki 节点 root；Kibana/Grafana Admin；采集端 sudo；应用日志目录只读账号。
- 工具：SSH、curl、jq、Kibana Discover、Grafana Explore；ELK 8.x / Loki 3.x。
- 备份：改配置前备份 `/etc/filebeat/filebeat.yml`、`/etc/promtail/config.yml`、`/etc/logstash/conf.d/*.conf`、ES/Loki 数据目录快照。
- 变更单：生产接入与参数变更须走 OPS-REL-001 变更单；执行窗口：工作日 10:00–16:00，避开业务高峰。
- 双人复核：ES/Loki 集群重启须双人复核。

## 5 操作步骤

### 5.1 确认采集架构与日志源清单

- 目的：明确走 ELK 还是 Loki，避免重复采集。
- 操作：列出待接入服务、日志路径、格式（JSON/文本）、采样率；ELK 选 Filebeat→Logstash→ES，Loki 选 Promtail→Loki（标签仅放低基数字段）。
- 预期结果：清单字段齐全（服务名、路径、级别字段、保留天数），无高基数字段（如 request_id）作 Loki 标签。

### 5.2 部署/确认 Elasticsearch 与 Loki 服务

- 操作：

```bash
curl -s http://127.0.0.1:9200 | head -20          # ES 版本与集群名
curl -s http://127.0.0.1:9200/_cluster/health?pretty
curl -s http://127.0.0.1:3100/ready                 # Loki 就绪
systemctl status elasticsearch loki --no-pager
```

- 预期结果：ES `status` 为 `green`（`yellow` 须在 10 分钟内转 green）；Loki 返回 `ready`。

### 5.3 配置 Filebeat（ELK 采集端）

- 操作：编辑 `/etc/filebeat/filebeat.yml`，关键项：`paths: ["/var/log/app/*.log"]`、`fields: {service: app-name, env: prod}`、`output.logstash: hosts: ["10.0.0.10:5044"]`；`max_procsessors` 设 2。

```bash
filebeat test config
filebeat test output
systemctl restart filebeat && systemctl status filebeat --no-pager
```

- 预期结果：`test config` 无错；`test output` 连通 Logstash；服务 `active (running)`。

### 5.4 配置 Logstash 管道（解析与分索引）

- 操作：`/etc/logstash/conf.d/app.conf` 用 `grok`/`json` 解析，`date` 设 `@timestamp`，按天索引 `app-log-%{+YYYY.MM.dd}`，`queue.type: persisted` 持久队列防丢。

```bash
/usr/share/logstash/bin/logstash --path.settings /etc/logstash -t
systemctl restart logstash
curl -s 'http://127.0.0.1:9200/_cat/indices/app-log-*?v&h=index,docs.count,store.size'
```

- 预期结果：`-t` 配置测试通过；索引按天生成，5 分钟内有新文档，`docs.count` 持续增长。

### 5.5 配置 Promtail（Loki 采集端）

- 操作：`/etc/promtail/config.yml` 用 `scrape_configs` 采集日志文件，`__path__` 匹配后用 `pipeline_stages` 的 `regex` 提取 `level/service` 为标签，`client.url: http://loki:3100/loki/api/v1/push`，`backoff_config` 重试 3 次。

```bash
promtail --config.file=/etc/promtail/config.yml --config.test
systemctl restart promtail && journalctl -u promtail -n 30 --no-pager
```

- 预期结果：`--config.test` 通过；日志无 `level=error`；Promtail 内存 <512MB。

### 5.6 在 Kibana / Grafana 验证检索

- 操作：Kibana Discover 搜 `service:app-name AND level:error`（近 15 分钟）；Grafana Explore → Loki 执行 LogQL：

```logql
{service="app-name", level="error"} | json
rate({service="app-name"}[5m])
```

- 预期结果：两端均能查到近 5 分钟数据，延迟 <60s；`rate` 曲线非空。

### 5.7 配置日志级别与采样（防洪水）

- 操作：`debug` 级日志仅开发环境全采，生产采样 10%（Filebeat `processors` 采样或 Promtail `drop`）；单文件 >100MB/天须评估分片。

```bash
curl -s 'http://127.0.0.1:9200/app-log-*/_count?pretty'
```

- 预期结果：生产 `debug` 占比 <5%；单服务写入 <200MB/天或已扩容。

### 5.8 配置保留与索引生命周期（ILM）

- 操作：ES 设 ILM：热数据 3 天、温数据 7 天后只读、30 天删除；Loki `retention_period: 720h`（30 天）。

```bash
curl -s -X PUT http://127.0.0.1:9200/_ilm/policy/app-ilm -H 'Content-Type: application/json' -d '{"policy":{"phases":{"hot":{"min_age":"0ms"},"delete":{"min_age":"30d","actions":{"delete":{}}}}}}'
curl -s http://127.0.0.1:3100/loki/api/v1/status/buildinfo
```

- 预期结果：ILM 策略生效，索引在 30 天后自动删除；Loki 保留期与磁盘容量匹配。

### 5.9 配置采集健康告警

- 操作：在 Prometheus 加 `filebeat`/`promtail` Exporter，告警：`filebeat_up == 0` 持续 2 分钟、`loki_distributor_ingester_...` 写入失败率 >5% 持续 5 分钟。

```bash
curl -s 'http://127.0.0.1:9090/api/v1/query?query=up{job=~"filebeat|promtail"}'
```

- 预期结果：所有采集目标 `up`；告警规则 `promtool check rules` 通过。

### 5.10 压测与丢包验证

- 操作：向日志文件追加 1000 行测试日志，1 分钟后在 Kibana/Loki 计数应为 1000±10（丢失率 <1%）。

```bash
seq 1 1000 | while read i; do echo "{\"level\":\"info\",\"msg\":\"test-$i\"}" >> /var/log/app/test.log; done
sleep 60; curl -s 'http://127.0.0.1:9200/app-log-*/_count?pretty'
```

- 预期结果：计数偏差 ≤10 行；采集延迟 P95 <60s。

## 6 验证方法

1. 重执行 5.2、5.6：ES `green`、Loki `ready`，近 5 分钟日志可查；
2. 5.10 丢包测试丢失率 <1%；
3. Grafana 面板“日志写入速率”曲线非空，Kibana 索引在增长。

## 7 回滚/恢复方法

恢复备份配置后重启对应服务：

```bash
cp /backup/filebeat.yml.bak /etc/filebeat/filebeat.yml && systemctl restart filebeat
cp /backup/promtail.yml.bak /etc/promtail/config.yml && systemctl restart promtail
```

ES 数据损坏时从快照恢复：`POST /_snapshot/my_backup/snap_1/_restore`，并确认 `/_cluster/health` 为 `green`。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| ES `red` / 分片未分配 | 查 `/_cat/shards?v`，磁盘 >90% 先扩容（OPS-SRV-004） |
| Filebeat 卡住 | `journalctl -u filebeat`，检查 Logstash 5044 端口与队列 |
| Loki 写入失败 | 查 `promtail` 日志与 Loki `3100`，重启 promtail |
| 索引暴涨 | 查 debug 洪水，降采样至 10%，设 ILM 删除 |

## 9 注意事项

- Loki 标签只放低基数字段（service、level、host），禁止放 request_id、IP；
- 生产日志统一 JSON，`@timestamp` 必须准确，时区 Asia/Shanghai；
- 改配置前备份、走变更单、双人复核；采集丢失率 >1% 视为异常。

## 10 执行记录模板

| 执行人 | 执行时间 | 采集系统 | 服务/索引 | 丢失率 | 延迟 P95 | 结果 | 审批人 |
|---|---|---|---|---|---|---|---|
|  | 2026-12-30 10:00 | ELK/Loki |  | <1% | <60s | 正常/异常 |  |

## 11 相关 SOP 链接

- OPS-MON-001 监控体系日常巡检
- OPS-MON-002 告警规则新增与调整
- OPS-MON-004 Prometheus + Grafana 部署与维护
- OPS-MON-008 容量规划与扩容预警
- OPS-MID-005 Elasticsearch 日常巡检与磁盘满处理
- OPS-INC-004 故障定位通用方法
