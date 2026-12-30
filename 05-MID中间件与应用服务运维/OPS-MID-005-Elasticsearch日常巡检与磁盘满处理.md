# OPS-MID-005 Elasticsearch日常巡检与磁盘满处理 SOP

## 文档信息

| 项目 | 内容 |
|---|---|
| 编号 | OPS-MID-005 |
| 版本 | V1.0 |
| 编制日期 | 2026-12-30 |
| 优先级 | P1 |
| 执行频率 | 每日 |
| 编制人 | 运维工程师 |
| 审核人 | 运维主管 |

## 1 目的

规范 Elasticsearch 8.x 集群的每日巡检与磁盘满处置流程，保障集群健康状态为 green、磁盘水位不高于 85%。
通过标准化检查与分级处理方法，及时发现节点故障、索引分片未分配、磁盘水位异常与慢查询风险。
本 SOP 适用于 Rocky 9 与 Ubuntu 22.04 上的单机与多节点 Elasticsearch 集群日常运维。
执行后应形成可追溯的巡检记录，为容量规划与故障复盘提供依据。

## 2 适用范围

- 适用系统：Rocky 9、Ubuntu 22.04，Elasticsearch 8.11 及以上版本。
- 适用服务：Elasticsearch 集群（含 master、data、coordinating 节点），配套 Kibana 8.x。
- 适用场景：每日巡检、磁盘水位超过 75% 预警处理、超过 85% 紧急处理、磁盘满导致索引只读（read-only）恢复。
- 不适用场景：Elasticsearch 大版本升级（见 OPS-MID-008）、索引生命周期策略（ILM）新建与调整、集群扩容架构设计。
- 巡检范围：集群健康、节点状态、磁盘水位、JVM 堆内存、未分配分片、慢日志、系统资源（CPU/内存）。

## 3 角色与职责

| 角色 | 职责 |
|---|---|
| 运维工程师 | 执行每日巡检、磁盘满分级处理、记录巡检结果并上报异常 |
| 运维主管 | 审核巡检记录，对 P1 级磁盘满事件进行审批与复盘 |
| 应用负责人 | 提供索引写入来源说明，确认可删除或归档的历史索引 |
| DBA / 数据负责人 | 确认冷数据迁移与快照备份策略 |

## 4 前置条件

- 已获得目标服务器 SSH 登录权限（root 或 sudo 权限），并确认可访问 Elasticsearch REST API（9200 端口）。
- 已确认集群版本与节点清单：`curl -s http://localhost:9200 | grep -E 'number|version'`。
- 已准备磁盘清理工具：`df -h`、`du -sh`，以及索引管理命令（`curl -X DELETE`、`PUT _settings`）。
- 已确认快照仓库可用：`curl -s "http://localhost:9200/_snapshot"`，确保删除索引前有备份。
- 已通知值班同事当日巡检窗口（建议每日 09:00–10:00），避免与批量导入任务冲突。
- 巡检工具：Prometheus + Grafana 中已导入 Elasticsearch Exporter 面板，可辅助核查。

## 5 操作步骤

### 步骤 1：检查集群健康状态

- 操作：执行 `curl -s "http://localhost:9200/_cluster/health?pretty"`。
- 预期结果：`status` 为 `green`，`number_of_nodes` 与实际节点数一致，`unassigned_shards` 为 0，`active_shards_percent_as_number` 为 100.0。

### 步骤 2：检查各节点磁盘水位

- 操作：执行 `curl -s "http://localhost:9200/_cat/allocation?v&h=node,disk.percent,store"` 与 `df -h /var/lib/elasticsearch`。
- 预期结果：所有节点 `disk.percent` ≤ 75%，文件系统使用率 ≤ 80%；若任一节点 > 85%，立即进入步骤 7 紧急处理。

### 步骤 3：检查未分配分片与索引状态

- 操作：执行 `curl -s "http://localhost:9200/_cat/shards?v&h=index,shard,prirep,state,unassigned.reason"`。
- 预期结果：`state` 均为 `STARTED`，无 `UNASSIGNED`；如有未分配分片，记录 `unassigned.reason` 并继续排查。

### 步骤 4：检查 JVM 堆内存与 GC 情况

- 操作：执行 `curl -s "http://localhost:9200/_cat/nodes?v&h=name,heap.percent,ram.percent,cpu,load_1m"`。
- 预期结果：`heap.percent` ≤ 75%，`cpu` ≤ 80%，`load_1m` ≤ CPU 核数 × 0.7；超过阈值需记录并观察 15 分钟趋势。

### 步骤 5：检查索引总存储与大索引占用

- 操作：执行 `curl -s "http://localhost:9200/_cat/indices?v&h=index,store.size,docs.count,prirep"` 并按 `store.size` 降序排序。
- 预期结果：识别 Top 5 大索引，确认其增长是否与业务量一致（日增量 ≤ 历史均值 × 1.5），异常增长需定位写入来源。

### 步骤 6：检查慢日志与系统资源

- 操作：执行 `grep -E 'WARN|ERROR' /var/log/elasticsearch/*.log | tail -n 50` 与 `free -h`、`top -bn1 | head -n 15`。
- 预期结果：近 24 小时 ERROR 数量 ≤ 10 条，无 `OutOfMemoryError`；系统内存可用 ≥ 2 GB，Swap 使用率 ≤ 20%。

### 步骤 7：磁盘水位 75%–85% 预警处理

- 操作：按顺序执行：① `PUT /<历史索引>/_settings {"index.blocks.write": true}` 暂停写入；② 删除 30 天前且已有快照的历史索引；③ 执行 `curl -X POST "http://localhost:9200/_snapshot/<repo>/<snap>?wait_for_completion=true"` 验证备份。
- 预期结果：磁盘水位在 2 小时内降至 ≤ 75%，集群状态保持 green，删除索引均有快照凭证。

### 步骤 8：磁盘水位 >85% 或索引只读紧急处理

- 操作：执行 `curl -s "http://localhost:9200/_cat/indices?v&h=index,health,status,prirep"` 定位只读索引，执行 `PUT /<index>/_settings {"index.blocks.read_only_allow_delete": null}` 解锁只读，并删除最旧索引直至水位 ≤ 80%。
- 预期结果：`status` 恢复为 `open`，磁盘水位 ≤ 80%，写入恢复正常，`_cluster/health` 返回 green。

### 步骤 9：验证分片重新分配与写入恢复

- 操作：执行 `curl -s "http://localhost:9200/_cluster/health?wait_for_status=green&timeout=120s&pretty"`。
- 预期结果：等待 120 秒内状态为 green，`unassigned_shards` 为 0，`active_shards_percent_as_number` 为 100.0。

### 步骤 10：记录巡检结果并上报

- 操作：将集群状态、磁盘水位、未分配分片数、处理动作填入第 10 节执行记录模板，并同步至 Grafana 巡检面板。
- 预期结果：记录完整可追溯；若磁盘水位 > 75% 或存在未分配分片，已在 30 分钟内通知运维主管。

## 6 验证方法

- 重新执行 `curl -s "http://localhost:9200/_cluster/health?pretty"`，确认 `status=green` 且 `unassigned_shards=0`。
- 执行 `curl -s "http://localhost:9200/_cat/allocation?v"`，确认所有节点 `disk.percent` ≤ 80%。
- 在 Kibana Dev Tools 中执行 `GET _cat/indices?h=index,store.size`，抽查 Top 3 索引存储与巡检记录一致。
- 检查 Grafana 面板中 Elasticsearch 磁盘与堆内存曲线，确认处理后指标回落并持续 30 分钟无反弹。

## 7 回滚/恢复方法

- 若误删索引：通过快照恢复，执行 `POST /_snapshot/<repo>/<snap>/_restore?wait_for_completion=true`，恢复后确认 `GET _cat/indices` 包含该索引。
- 若误设 `index.blocks.write`：执行 `PUT /<index>/_settings {"index.blocks.write": null}` 解除写入阻塞。
- 若误设只读：执行 `PUT /<index>/_settings {"index.blocks.read_only_allow_delete": null}` 解除只读。
- 若集群状态降为 red/yellow：执行 `POST /_cluster/reroute?retry_failed=true` 强制重分配分片，并重启对应节点 `systemctl restart elasticsearch`。

## 8 异常处理

| 异常现象 | 处理方法 |
|---|---|
| 集群状态为 red | 检查未分配主分片原因，执行 `POST /_cluster/reroute?retry_failed=true`，必要时重启节点 |
| 磁盘水位 >90% | 紧急删除最旧索引与日志，磁盘降至 ≤80% 后再恢复写入 |
| heap.percent >85% | 检查慢查询与大批量写入，必要时调大 JVM 堆并重启服务 |
| 节点 DOWN | 执行 `systemctl status elasticsearch`，查看日志后重启，确认节点重新加入集群 |
| 索引只读 | 释放磁盘至 ≤80% 后执行 `PUT /<index>/_settings` 解锁只读 |

## 9 注意事项

- 删除索引前务必确认快照已完成且可恢复，禁止直接删除生产主索引。
- 磁盘水位阈值以 75% 预警、85% 紧急为标准，禁止等到 95% 才处理。
- JVM 堆内存建议设置为物理内存的 50% 且不超过 32 GB，修改后需重启服务验证。
- 巡检期间禁止执行大批量 `DELETE` 或 `reindex`，避免影响集群性能。
- 所有操作均需记录命令原文与执行时间，便于复盘与审计。

## 10 执行记录模板

| 执行日期 | 执行人 | 集群状态 | 磁盘水位(%) | 未分配分片数 | 处理动作 | 备注 |
|---|---|---|---|---|---|---|
| 2026-12-30 |  |  |  |  |  |  |
|  |  |  |  |  |  |  |

## 11 相关 SOP 链接

- [OPS-MID-008 中间件版本升级](OPS-MID-008-中间件版本升级.md)
- [OPS-MID-006 应用日志集中查看与异常定位](OPS-MID-006-应用日志集中查看与异常定位.md)
- [DB-014 MySQL 主从切换与故障恢复](../04-DB数据库运维/DB-014-MySQL主从切换与故障恢复.md)
- [BKP-005 备份恢复演练](../08-BKP备份与灾备/BKP-005-备份恢复演练.md)
