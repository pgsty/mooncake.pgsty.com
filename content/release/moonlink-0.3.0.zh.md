---
title: "moonlink 0.3.0：无私有 WAL 恢复与 CDC 稳定性加固"
date: 2026-11-22T08:29:58Z
description: "Moonlink v0.3.0 同步上游 Mooncake-Labs/moonlink v0.3-dev（dcf999a9），彻底移除私有 WAL 并改为基于 Iceberg 持久化确认复制槽，新增单表错误隔离、Iceberg 自动垃圾回收、资源有界控制与 Arrow/Parquet 56。"
author: "[冯若航](https://vonng.com/) · [PGSTY](https://pgsty.com/zh/)"
authors:
  - "vonng"
images:
  - "/blog/covers/moonlink-0.3.0.svg"
release_url: "https://github.com/pgsty/moonlink/releases/tag/v0.3.0"
tags:
  - "moonlink"
  - "release"
  - "iceberg"
upstream_source: ""
upstream_link: ""
aliases: [/blog/release/moonlink-0.3.0/]
---

{{< release-card >}}

**Moonlink `v0.3.0`** 将 [`pgsty/moonlink`](https://github.com/pgsty/moonlink) 同步至上游 [`Mooncake-Labs/moonlink` `v0.3-dev`](https://github.com/Mooncake-Labs/moonlink/tree/v0.3-dev) 的 [`dcf999a9`](https://github.com/pgsty/moonlink/commit/dcf999a9f342f8e74242b85cfe4d893c26f9e4be) 提交，构成 PGSTY `0.3.x` 引擎发布线（[`v0.3.0-pgsty.1`](/zh/release/moonlink-0.3.0-pgsty.1/) 与 [`v0.3.0-pgsty.2`](/zh/release/moonlink-0.3.0-pgsty.2/)）的上游对齐基线。

> [!NOTE] 基线标签与 PGSTY 补丁版本说明
> `v0.3.0` 完整保留上游 `v0.3-dev` 基线（`dcf999a9`）。在生产环境部署 [`pg_mooncake 0.3.3`](/zh/release/pg-mooncake-0.3.3/) 或 [`pg_mooncake 0.3.4`](/zh/release/pg-mooncake-0.3.4/) 时，请使用 [`Moonlink v0.3.0-pgsty.2`](/zh/release/moonlink-0.3.0-pgsty.2/)，它在此基线之上叠加了镜像代际校验生命周期管理、零漏洞存储栈升级（`Iceberg 0.11` / `Arrow 58.4.2` / `SQLx 0.9.1`）以及强制快照持久化确认修复。

## 核心变更概览 {#changes}

| 领域 | 变更内容 |
| :--- | :--- |
| 无私有 WAL 的 Iceberg 恢复 | 彻底移除 Moonlink 私有 `_wal` 目录。PostgreSQL 逻辑复制槽的 `confirmed_flush_lsn` 现严格依据该源库下所有健康镜像已持久化到 Apache Iceberg 的最小 LSN 推进。 |
| 单表错误状态隔离 | 用持久化到 `errored_tables/` 的单表错误状态替代工作进程 panic。失步镜像会明确返回报错原因，同实例下的其他健康镜像继续正常复制，互不影响。 |
| CDC 正确性与模式漂移检测 | 在 `source_fingerprints/` 中记录源表 OID、列定义与分区拓扑，持续检测模式变更、`TRUNCATE`、继承子表、unlogged 分区及枚举值重命名；严格校验类型与值保真度，并修复初始拷贝中 `\\N` 文本被误判为 `NULL` 的缺陷。 |
| 复制恢复与初始拷贝加固 | 仅在初始全量拷贝持久化写入 Iceberg 后才从 `create_table` 返回；加速初始拷贝行转换；按表 OID 删除发布成员；安全处理磁盘写满取消与建表中途删除；在流式大事务中止或未应用结束时恢复一致视图。 |
| 存储引擎、Iceberg GC 与资源有界 | 引入原子 Iceberg 元数据写入、过期文件自动垃圾回收（`MOONLINK_ICEBERG_GC`）、有界 LSN 等待超时（`MOONLINK_LSN_WAIT_TIMEOUT_SECS`，默认 `30` 秒）、磁盘满退避（`30` 分钟 / `512 MiB` 上限）以及写放大、内存切片和缓存预算控制。 |
| 依赖瘦身与 RPC 线格式稳定 | 移除未使用的 Delta Lake、DataFusion、REST/Glue 目录、Kafka、OpenTelemetry、GCS 与 Postgres 元数据存储；将 Arrow/Parquet 升级至 `56`；通过字节级黄金测试（`tests/wire_golden.rs`）锁定追加式 `moonlink_rpc` 与 `moonlink_table_metadata` 协议。 |
{.wide .expand}

## 关键架构演进 {#highlights}

### 1. 移除私有 WAL，以 Iceberg 作为唯一持久化边界 {#wal-free-recovery}

在随 [`pg_mooncake 0.3.0`](/zh/release/pg-mooncake-0.3.0/) 发布的 `v0.0.1` 中，Moonlink 依赖私有 `_wal` 日志，并可能在变更写入 Iceberg 之前就确认 PostgreSQL 复制槽。`v0.3.0` 彻底移除了 `_wal`：

- **基于 Iceberg 推进复制槽**：`compute_confirmed_flush_lsn` 仅在源库下全部健康镜像均已将数据刷入 Iceberg 后，才推进对应逻辑复制槽（`moonlink_slot_<db>`）的确认位点。
- **可控的源库 WAL 保留**：活跃写入的镜像至少约每 300 秒强制持久化一次快照（写入量达阈值时会更早刷盘）；空闲镜像与已进入错误状态的镜像不会阻塞源库 `pg_wal` 回收。
- **简洁的重启恢复路径**：进程重启后，Moonlink 从 `moonlink_metadata_store.sqlite` 载入元数据、按最新 Iceberg v3 快照（含 Roaring 删除向量）恢复各镜像，再从 PostgreSQL 复制槽重放尚未落盘的事务。

### 2. 单表故障隔离与严格 CDC 语义 {#cdc-hardening}

- **收敛故障爆炸半径**：当源表发生不支持的 DDL（增删改列、改类型、将 `REPLICA IDENTITY` 改为非 `FULL`、`TRUNCATE`、新增继承子表、卸载/删除分区、挂载非空分区，或在超过 `logical_decoding_work_mem` 的流式大事务中执行 `ROLLBACK TO SAVEPOINT`）时，仅对应镜像转入持久化 `errored` 状态，不再导致整个后台进程崩溃。
- **确定性行位置索引**：消除旧版每次重启更换哈希种子导致已刷盘行更新/删除失效的问题。升级后首次启动时，存量镜像会自动基于数据文件重建一次查询索引。
- **显式拒绝不可精确表示的类型与值**：对 `interval`、`timetz`、多维数组、精度超过 38 的 `numeric`，以及 `numeric` `NaN`/`Infinity`、正负无穷日期时间戳等值明确报错，避免静默失真。

### 3. Iceberg 文件回收与资源上限保护 {#gc-and-bounds}

- **自动 Iceberg 垃圾回收**：在无活跃扫描引用且当前及上一版本均不再需要时，自动清理被压实替换的数据文件、旧删除向量、清单与元数据文件。可通过 `MOONLINK_ICEBERG_GC=dry-run` 仅记录待删统计，或设为 `off` 保留全部历史文件。
- **有界等待与磁盘满保护**：读取等待复制 LSN 默认在 30 秒后超时（可通过 `MOONLINK_LSN_WAIT_TIMEOUT_SECS` 调整）并返回包含请求与已复制 LSN 的可重试错误；磁盘空间耗尽时自动退避重试，并在所有镜像累计等待超过 30 分钟或 512 MiB 时将占用最多的镜像标记为失步以释放内存，防止后台工作进程触发 OOM。

## 升级与安全说明 {#upgrade-notes}

- **从 `v0.0.1`（`pg_mooncake 0.3.0`）升级**：由于 `v0.3.0` 不再使用私有 `_wal`，存量 `pg_mooncake 0.3.0` 部署必须先停止源表写入，在旧二进制下核对镜像一致性并触发覆盖最后一次变更的 Iceberg 快照，停库后将旧 `_wal` 随完整备份移至离线目录保存，再启动 `0.3.x` 工作进程。
- **RustSec 依赖审计**：移除 Delta Lake、DataFusion、Kafka 与 OpenTelemetry 后依赖树大幅精简；2026-11-22 的 RustSec 快照在完整 `v0.3.0` 锁文件中仍匹配到 22 项上游依赖漏洞（主要来自 `iceberg 0.7`、`opendal 0.54`、`parquet 56` 与 `sqlx-sqlite 0.8`），上述全部漏洞已在 [`Moonlink v0.3.0-pgsty.1`](/zh/release/moonlink-0.3.0-pgsty.1/) 中彻底清零。

完整架构与运行机制请参阅 [Moonlink 摄取引擎文档](/zh/docs/intro/moonlink/)与[架构总览](/zh/docs/intro/architecture/)。
