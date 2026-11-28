---
title: "moonlink 0.3.0-pgsty.1：镜像代际、Iceberg 0.11 与零漏洞审计"
date: 2026-11-23T09:24:07Z
description: "PGSTY Moonlink v0.3.0-pgsty.1 新增镜像代际生命周期 RPC 与源端 WAL 水位线，将存储栈升级至 Iceberg 0.11、Arrow/Parquet 58.4.2、OpenDAL 0.58.2 与 SQLx 0.9.1，实现 RustSec 零漏洞并通过原子暂存加固。"
author: "[冯若航](https://vonng.com/) · [PGSTY](https://pgsty.com/zh/)"
authors:
  - "vonng"
images:
  - "/blog/covers/moonlink-0.3.0-pgsty.1.svg"
release_url: "https://github.com/pgsty/moonlink/releases/tag/v0.3.0-pgsty.1"
tags:
  - "moonlink"
  - "release"
  - "security"
upstream_source: ""
upstream_link: ""
aliases: [/blog/release/moonlink-0.3.0-pgsty.1/]
---

{{< release-card >}}

> [!WARNING] 快照持久化安全通告
> `Moonlink v0.3.0-pgsty.1` 可能在 Apache Iceberg 尚未落盘最后一次表提交前就提前确认强制快照（`create_snapshot`）。请**立即升级至 [`Moonlink v0.3.0-pgsty.2`](/zh/release/moonlink-0.3.0-pgsty.2/)**（配套 [`pg_mooncake 0.3.3`](/zh/release/pg-mooncake-0.3.3/) 或 [`0.3.4`](/zh/release/pg-mooncake-0.3.4/) 与 [`duckdb_mooncake v0.0.5`](/zh/release/duckdb-mooncake-0.0.5/)），并在将快照用于备份或迁移前为每个镜像重新生成一次快照。

**Moonlink `v0.3.0-pgsty.1`** 是随 [`pg_mooncake 0.3.2`](/zh/release/pg-mooncake-0.3.2/) 与 [`duckdb_mooncake v0.0.4`](/zh/release/duckdb-mooncake-0.0.4/) 配套发布的 PGSTY 加固引擎与 RPC 客户端。它在与上游对齐的 [`v0.3.0`](/zh/release/moonlink-0.3.0/) 基线（`dcf999a9`）之上叠加了 PGSTY 提交 [`71c9dfcf`](https://github.com/pgsty/moonlink/commit/71c9dfcfa81d970ad68bc445b6db5f0f41836090)，全面加固镜像生命周期管理与磁盘目录隔离，并将持久化依赖栈整体升级至 RustSec 零漏洞状态。

## 核心变更概览 {#changes}

| 领域 | 变更内容 |
| :--- | :--- |
| 镜像代际生命周期校验 | 每条镜像注册记录均绑定唯一代际标识（generation），确保已删除或创建中断的旧表清理请求绝不会误删同名新建的替代镜像。 |
| 追加式 RPC 协议扩展 | 完整保留既有请求编号（`0`–`9`），追加 `10` `Registration`、`11` `DropRegistration`、`12` `RegisteredDatabases`、`13` `CreateRegisteredTable` 与 `14` `ManagedRegistrations`，并新增 `SOURCE_WATERMARK`（`u64::MAX`）以支持源端 WAL 水位线采样。 |
| 存储布局与暂存安全 | 修复删除向量与文件索引的快照元数据；校验目录命名空间与表名安全性（`MooncakeTableId::storage_key` 采用 `v2-<sha256>`）；将写缓存隔离在 `temp/write_cache/v2-<digest>/`；原子写入统一暂存于 `.moonlink_atomic_tmp` 且不清理无关文件；拒绝复用已被占用的本地 Iceberg 目录，启动时拒绝非空旧版 `_wal`。 |
| 持久化依赖栈升级 | 升级至 **Apache Iceberg `0.11.0`**、**OpenDAL `0.58.2`**、**Arrow / Parquet `58.4.2`**、**SQLx `0.9.1`**（`libsqlite3-sys 0.40.0`）以及可选性能分析组件 **Inferno `0.12.8`**。 |
| RustSec 零漏洞审计 | 彻底消除工作区锁文件与默认依赖图中的全部漏洞与 unsound 告警（**0 漏洞、0 unsound**，仅余 3 项未维护 crate 提示）。 |
{.wide .expand}

## 镜像代际管理与追加式 RPC 协议 {#generations}

在早期版本中，若同名镜像经历删除、建表失败回滚、服务重启与重建，延迟到达的清理请求可能与新镜像产生竞争。`v0.3.0-pgsty.1` 为镜像引入显式代际机制：

- `CreateRegisteredTable` 返回新的代际标识，并由 `pg_mooncake` 在目标事务内原子写入 `mooncake.mirror_registrations` 目录表。
- `DropRegistration` 必须同时匹配 `(database, table)` 与精确 `generation`，确保超时重试或孤儿清理不会误伤已重建的替代镜像。
- `RegisteredDatabases` 与 `ManagedRegistrations` 支持 `pg_mooncake` 在重启后对已提交删除和中断创建执行对账清理，并安全校验数据库重命名与删除。
- `SOURCE_WATERMARK`（`u64::MAX`）使实时读取与强制快照统一以源服务器当前 WAL 位点作为新鲜度边界，本地源与远程源行为一致。

全部新增请求均严格保持线格式向后兼容，由 `src/moonlink_rpc/tests/wire_golden.rs` 与 `src/moonlink_service/src/schema_wire_golden.rs` 黄金测试守护。

## 存储加固与依赖安全升级 {#storage-and-security}

- **暂存空间与表目录解耦**：临时目录（`temp/`、`read_through_cache/`、`.moonlink_atomic_tmp/`）与 Iceberg 表目录（`<db>/<schema>.<table>/{data,metadata}`）严格分离，保留目录名禁止用作目录命名空间；新建本地镜像要求独占全新 Iceberg 目录，多套部署共享对象存储时必须配置互不重叠的表路径前缀。
- **删除向量与索引元数据修复**：修复删除向量与索引文件的快照元数据记录缺陷，并确保 `.moonlink_atomic_tmp` 中的原子写入暂存不会影响其他无关文件。
- **2026-11-23 零漏洞安全审计**：升级 `iceberg 0.11.0`、`opendal 0.58.2`、`arrow`/`parquet 58.4.2` 与 `sqlx 0.9.1`（`libsqlite3-sys 0.40.0`）后，彻底消除了 `v0.3.0` 中残留的 `quick-xml`、`thrift`、`arrow-data` 与 `libsqlite3-sys` 漏洞。`cargo audit` 与无忽略项的严格 `cargo deny` 均在 Moonlink 中报告 **0 个漏洞、0 个 unsound**（仅余 3 项未维护依赖提示：`RUSTSEC-2025-0141`、`RUSTSEC-2026-0543`、`RUSTSEC-2024-0436`）。

## 测试与迁移说明 {#migration}

- 已在本地文件系统存储与 MinIO 对象存储环境中完成验证。
- **从 `v0.0.1`（`pg_mooncake 0.3.0`）升级**：请先停止源表写入，在旧二进制下为每个镜像生成快照并双向比对源表与镜像数据，干净停止 PostgreSQL 后将完整存储备份连同旧 `_wal` 移至离线目录保存，再启动新工作进程。若检测到非空 `_wal` 目录，新工作进程将主动拒绝启动。
- **推荐版本**：请直接部署包含 `create_snapshot` 持久化修复的 [`Moonlink v0.3.0-pgsty.2`](/zh/release/moonlink-0.3.0-pgsty.2/)。
