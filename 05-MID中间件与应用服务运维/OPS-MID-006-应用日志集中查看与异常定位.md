# OPS-MID-006 应用日志集中查看与异常定位 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-MID-006 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P0 |
| 执行频率 | 按需 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

规范应用日志的集中查看与异常定位流程，实现从日志发现、聚合检索到根因确认的标准化闭环。
保障日志采集链路（Filebeat/Fluent Bit → Logstash/Elasticsearch → Kibana）持续可用，异常发现时间 ≤ 15 分钟。
通过统一的检索、过滤与分级方法，降低平均故障定位时间（MTTR），为应用发布与故障复盘提供依据。
本 SOP 适用于 Rocky 9 与 Ubuntu 22.04 上运行的 Java、Python、Go 等应用服务日志运维。

## 2 适用范围

- 适用系统：Rocky 9、Ubuntu 22.04，应用日志采集组件 Filebeat 8.x / Fluent Bit 3.x。
- 适用服务：集中存储于 Elasticsearch 8.x + Kibana 8.x 的应用日志（app.log、error.log、access.log）。
- 适用场景：按需故障定位、发布后日志抽查、P0/P1 告警触发后的日志检索、慢请求与异常堆栈分析。
- 不适用场景：日志采集架构新建与改造（见 OPS-MID-008）、Elasticsearch 磁盘满处理（见 OPS-MID-005）、日志保留策略制定。
- 检索范围：近 24 小时至 7 天日志，支持按服务名、级别（ERROR/WARN）、trace_id、关键字聚合检索。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行日志检索、异常聚合、初步定位并输出定位结论 |
| 运维主管 | 审核 P0 级异常定位结论，协调应用与中间件负责人 |
| 应用负责人 | 提供代码版本与接口说明，确认异常堆栈根因 |
| DBA / 中间件负责人 | 确认数据库、Redis、消息队列等依赖服务的日志状态 |

## 4 前置条件

- 已获得目标服务器 SSH 权限（root 或 sudo），并可访问 Kibana 控制台（5601 端口）与 Elasticsearch API（9200 端口）。
- 已确认日志采集服务运行正常：`systemctl status filebeat` 或 `systemctl status fluent-bit`。
- 已确认日志索引存在：`curl -s "http://localhost:9200/_cat/indices/log-*?v"`。
- 已准备检索工具：Kibana Discover、Grafana 日志面板、本地 `grep`、`awk`、`tail -f`。
- 已明确异常现象（时间、服务名、错误码、trace_id），并记录故障开始时间，误差 ≤ 5 分钟。
- 已通知应用负责人同步代码版本（commit ID），便于关联堆栈定位。

## 5 操作步骤

### 步骤 1：确认日志采集链路健康

- 操作：执行 `systemctl status filebeat` 与 `curl -s "http://localhost:9200/_cat/indices/log-*?v&h=index,docs.count,store.size"`。
- 预期结果：采集服务状态为 `active (running)`，近 1 小时日志索引 `docs.count` 增长 ≥ 100 条/小时，无采集中断。

### 步骤 2：在 Kibana 中按时间与级别检索

- 操作：在 Kibana Discover 中设置时间范围（故障开始前 10 分钟至故障后 30 分钟），过滤 `level:ERROR`。
- 预期结果：ERROR 日志数量可量化（如故障窗口内 ≥ 20 条），Top 错误类型占比 ≥ 60%，便于锁定主异常。

### 步骤 3：本地日志快速抽查

- 操作：执行 `grep -E 'ERROR|Exception' /var/log/app/app.log | tail -n 100` 与 `tail -f /var/log/app/error.log`。
- 预期结果：定位最近 100 条 ERROR 的时间分布与关键字，确认异常是否仍在持续增长（每分钟新增 ≤ 5 条为收敛）。

### 步骤 4：按 trace_id 聚合检索完整链路

- 操作：取一条 ERROR 的 `trace_id`，在 Kibana 中检索 `trace_id:"<id>"`，按时间升序查看全链路日志。
- 预期结果：完整链路日志 ≥ 5 条，包含请求入口、依赖调用与异常堆栈，异常节点明确到具体接口或 SQL。

### 步骤 5：统计高频错误关键字

- 操作：执行 `grep -oE 'ERROR[^"]*|Caused by:.*' /var/log/app/app.log | sort | uniq -c | sort -nr | head -n 20`。
- 预期结果：Top 3 错误关键字覆盖全部 ERROR 的 ≥ 80%，确认主因而非次生错误。

### 步骤 6：核查慢请求与性能指标

- 操作：在 Kibana 中检索 `duration_ms > 2000`，并在 Grafana 中查看应用 CPU、内存与 MySQL 8.0 / Redis 7 连接数曲线。
- 预期结果：慢请求占比 ≤ 5%，CPU ≤ 80%、内存可用 ≥ 2 GB；若慢请求 > 10%，需关联数据库慢查询排查。

### 步骤 7：关联中间件日志交叉验证

- 操作：执行 `journalctl -u nginx --since "30 minutes ago" | grep -E ' 5[0-9][0-9] '` 与 `redis-cli --latency-history -i 1`。
- 预期结果：Nginx 5xx 数量与应用 ERROR 时间吻合（误差 ≤ 2 分钟），Redis 延迟 P99 ≤ 10 ms，排除网关与缓存故障。

### 步骤 8：确认异常堆栈根因

- 操作：提取完整异常堆栈（`Caused by` 链），记录类名、方法名、行号与触发参数，并与应用负责人确认对应代码版本。
- 预期结果：根因定位到具体代码行或配置项，结论经应用负责人签字确认，定位耗时 ≤ 60 分钟。

### 步骤 9：验证修复后日志恢复

- 操作：修复后在 Kibana 中重新检索同一时间窗口，确认 `level:ERROR` 数量降至 ≤ 2 条/小时且持续 30 分钟。
- 预期结果：ERROR 数量回落至基线（≤ 2 条/小时），无新增同类异常，应用接口返回码均为 2xx。

### 步骤 10：记录定位结论并归档

- 操作：将检索条件、关键日志片段、根因与修复动作填入第 10 节执行记录模板，并同步至故障工单。
- 预期结果：记录包含时间、服务、trace_id、根因与处理人，归档至故障知识库，P0 事件在 30 分钟内完成初步结论。

## 6 验证方法

- 在 Kibana 中重新执行相同检索条件，确认 ERROR 数量与记录一致，误差 ≤ 5%。
- 执行 `curl -s "http://localhost:9200/log-*/_count?pretty"`，确认日志索引文档数与采集预期一致。
- 检查 Grafana 日志面板中 ERROR 曲线，确认修复后 30 分钟内无反弹峰值。
- 由应用负责人复核根因结论，确认代码行与配置项无误后关闭工单。

## 7 回滚/恢复方法

- 若误改日志级别：执行 `systemctl restart <app-service>` 后恢复 `log4j2.xml` / `logging.yaml` 原配置，再重启服务验证。
- 若误过滤日志采集：执行 `systemctl restart filebeat` 并检查 `filebeat.yml` 的 `paths` 配置，确认日志重新写入索引。
- 若应用修复导致回退：按发布回滚流程恢复上一版本镜像（Docker/Kubernetes 1.29），并重新检索日志确认 ERROR ≤ 2 条/小时。

## 8 异常处理

| 异常现象 | 处理方法 |
|---|---|
| 日志采集中断 | 执行 `systemctl restart filebeat`，检查网络与 ES 连接，1 小时内恢复写入 |
| Kibana 检索超时 | 缩小时间范围至 1 小时，分段检索；必要时在 Elasticsearch 中优化索引 |
| ERROR 突增 >100 条/小时 | 升级为 P0 告警，立即通知应用负责人并冻结发布 |
| trace_id 缺失 | 按时间与关键字聚合检索，必要时在入口网关补打 trace_id |
| 日志磁盘占用 >80% | 按 OPS-MID-005 处理磁盘，并清理 7 天前冷日志索引 |

## 9 注意事项

- 检索时务必先限定时间范围再加过滤条件，避免全量扫描导致 Kibana 超时。
- 定位根因时以 `Caused by` 最底层异常为准，禁止只看表层 ERROR 文案。
- 敏感日志（密码、Token）禁止截图外发，记录时需脱敏处理。
- 保留原始日志至少 7 天，P0 事件日志保留 30 天以备复盘。
- 所有检索条件均需原文记录，便于他人复现定位过程。

## 10 执行记录模板

| 故障时间 | 服务名 | trace_id | ERROR 数量 | 根因 | 处理动作 | 执行人 |
|---|---|---|---|---|---|---|
| 2026-12-30 |  |  |  |  |  |  |
|  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- [OPS-MID-005 Elasticsearch日常巡检与磁盘满处理](OPS-MID-005-Elasticsearch日常巡检与磁盘满处理.md)
- [OPS-MID-007 应用服务端口占用与进程僵死处理](OPS-MID-007-应用服务端口占用与进程僵死处理.md)
- [OPS-MID-008 中间件版本升级](OPS-MID-008-中间件版本升级.md)
- [DB-014 MySQL 主从切换与故障恢复](../04-DB数据库运维/DB-014-MySQL主从切换与故障恢复.md)
