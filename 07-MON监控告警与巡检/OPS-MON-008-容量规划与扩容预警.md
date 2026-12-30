# OPS-MON-008 容量规划与扩容预警 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 文档编号 | OPS-MON-008 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 每月 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |
| 适用系统 | Prometheus + Grafana、Zabbix、ELK/Loki、云平台（ECS/CVM） |

## 1 目的

通过历史趋势预测磁盘、CPU、内存、日志与连接数等资源的耗尽时间，在资源耗尽前 30 天发出扩容预警，避免“磁盘满宕机、内存 OOM、日志写满”类突发故障。预警准确率目标：预测耗尽时间误差 <7 天。

## 2 适用范围

适用于所有生产主机、数据库、中间件、日志集群（ES/Loki）、Prometheus TSDB 的容量评估与扩容决策。不含具体扩容操作（见 OPS-SRV-003、OPS-DB-002 等）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师（执行） | 采集趋势、计算耗尽时间、提交预警 |
| 运维主管 | 审核扩容建议、批准采购/扩容 |
| 系统/应用负责人 | 提供业务增长预期，确认扩容规格 |

## 4 前置条件

- 账号：Prometheus API 只读；Grafana 只读；云平台只读；ES/Loki 只读。
- 工具：Prometheus API、Grafana、ELK/Loki 查询、表格测算工具。
- 备份：原始趋势数据保存 ≥180 天。
- 变更单：扩容执行须走 OPS-REL-001 变更单；本 SOP 仅出评估与预警。
- 双人复核：P0 预警（耗尽 <14 天）须运维主管复核。

## 5 操作步骤

### 5.1 采集 30 天历史趋势数据

- 操作：用 PromQL 取 30 天序列，间隔 1 小时：

```bash
curl -s 'http://127.0.0.1:9090/api/v1/query_range?query=node_filesystem_avail_bytes{job="node",mountpoint="/"}&start=30d_ago&end=now&step=1h'
curl -s 'http://127.0.0.1:9090/api/v1/query_range?query=node_memory_MemAvailable_bytes/node_memory_MemTotal_bytes*100&start=30d_ago&end=now&step=1h'
```

- 预期结果：数据点 ≥720 个，缺失率 <5%；缺失须先按 OPS-MON-001 补采。

### 5.2 计算增长率与耗尽时间（线性外推）

- 操作：取首尾 7 天均值差 / 天数得日增长率；耗尽天数 = 当前可用量 / 日增长率。示例：磁盘可用 500GB、日增占用 10GB → 50 天。
- 预期结果：每项资源给出增长率（%/天）与耗尽日期，误差控制在 ±7 天内。

### 5.3 评估日志容量（ELK / Loki）

- 操作：查 ES 索引日增量与 Loki 写入速率：

```bash
curl -s 'http://127.0.0.1:9200/_cat/indices/app-log-*?v&h=index,docs.count,store.size'
curl -s 'http://127.0.0.1:3100/loki/api/v1/status/buildinfo'
curl -s 'http://127.0.0.1:9090/api/v1/query?query=rate(loki_distributor_received_bytes_total[1h])'
```

- 预期结果：ES 单日增量 <磁盘可用 20%；Loki 写入速率 <100MB/s；按 30 天保留测算剩余天数 ≥30 天。

### 5.4 评估数据库与缓存容量

- 操作：MySQL 数据目录、连接数、慢查询；Redis 内存：

```bash
curl -s 'http://127.0.0.1:9090/api/v1/query?query=mysql_global_status_threads_connected'
curl -s 'http://127.0.0.1:9090/api/v1/query?query=redis_memory_used_bytes/redis_memory_max_bytes*100'
du -sh /var/lib/mysql; df -h /var/lib/mysql
```

- 预期结果：MySQL 连接数 <最大×80%；Redis 内存 <85%；数据目录可用 >20%。

### 5.5 评估 Prometheus TSDB 容量

- 操作：

```bash
du -sh /var/lib/prometheus/* | sort -h | tail
curl -s 'http://127.0.0.1:9090/api/v1/query?query=prometheus_tsdb_head_series'
```

- 预期结果：TSDB 磁盘使用率 <80%；序列数增长率 <5%/周；保留期 30 天容量测算剩余 ≥30 天。

### 5.6 分级预警

- 操作：按耗尽时间分级：红（<14 天，立即扩容）、黄（14–30 天，本月内扩容）、绿（>30 天，纳入下月计划）。
- 预期结果：每项资源有明确等级与建议扩容规格（磁盘 +50% 或 +200GB 取大者）。

### 5.7 结合业务增长修正预测

- 操作：与应用负责人确认下月业务量变化（大促、接入新服务），增长率上浮 20%–50% 重算。
- 预期结果：修正后耗尽日期更保守，误差 <7 天。

### 5.8 输出容量报告与扩容建议

- 操作：报告含资源清单、当前值、增长率、耗尽日期、等级、建议规格、负责人、期限；归档 `ops/reports/2026-12-容量报告.md`。
- 预期结果：报告在每月 25 日前发出；红项已建变更单。

### 5.9 配置自动预警规则

- 操作：在 Prometheus 设规则：磁盘可用 <20%（黄）、<10%（红）；内存可用 <20% 持续 5 分钟；TSDB 磁盘 >80%。

```yaml
- alert: DiskLow
  expr: node_filesystem_avail_bytes / node_filesystem_size_bytes * 100 < 20
  for: 5m
```

- 预期结果：`promtool check rules` 通过；测试告警 5 分钟内到达值班。

### 5.10 复核上月预测准确性

- 操作：对比上月预测耗尽日期与实际，误差 >7 天须分析原因（业务突增、清理、误算）。
- 预期结果：准确率 ≥80%，误差原因有记录。

## 6 验证方法

1. 抽查 2 项资源：重新执行 5.1 查询，增长率偏差 <10%；
2. 确认红/黄项已建变更单且期限 ≤14 天；
3. 测试告警：手动触发 DiskLow，5 分钟内收到。

## 7 回滚/恢复方法

本 SOP 只评估与预警：误报时调整预警阈值并重新计算；扩容执行后如容量异常，按 OPS-SRV-003 / OPS-DB-002 回滚；报告误发升版 V1.1 更正。

## 8 异常处理

| 异常 | 处理 |
|---|---|
| 数据缺失 >5% | 先补采（OPS-MON-001），再测算 |
| 预测误差 >7 天 | 查业务突增与清理记录，修正模型 |
| 磁盘 <10% | 立即清理 + 扩容（OPS-SRV-004） |
| 告警未达 | 查 Alertmanager 接收器（OPS-MON-002） |

## 9 注意事项

- 阈值量化：磁盘 >80% 黄、>90% 红；内存/连接数 >85% 预警；耗尽 <14 天红、14–30 天黄；
- 预测用 30 天数据，单日数据不可外推；大促期增长率上浮 20%–50%；
- 报告只建议，扩容执行走变更单、双人复核。

## 10 执行记录模板

| 执行人 | 执行时间 | 资源 | 当前值 | 增长率 | 耗尽日期 | 等级 | 建议 | 审批人 |
|---|---|---|---|---|---|---|---|---|
|  | 2026-12-30 14:00 | 磁盘/CPU/内存/日志 |  |  |  | 红/黄/绿 |  |  |

## 11 相关 SOP 链接

- OPS-MON-001 监控体系日常巡检
- OPS-MON-002 告警规则新增与调整
- OPS-MON-004 Prometheus + Grafana 部署与维护
- OPS-MON-006 日志采集（ELK / Loki）配置
- OPS-SRV-003 磁盘扩容与文件系统扩容
- OPS-SRV-004 磁盘空间不足处理
