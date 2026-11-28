---
title: "duckdb_mooncake 0.0.4：独立扫描连接与 DuckDB 2.0.1"
date: 2026-11-23T09:27:50Z
description: "duckdb_mooncake v0.0.4 升级至 DuckDB v2.0.1 并将 moonlink_ffi 锁定至 Moonlink v0.3.0-pgsty.1，为每次扫描分配独立连接以支持单查询重叠扫描，并支持 DuckDB 扩展缓存版本校验。"
author: "[冯若航](https://vonng.com/) · [PGSTY](https://pgsty.com/zh/)"
authors:
  - "vonng"
images:
  - "/blog/covers/duckdb-mooncake-0.0.4.svg"
release_url: "https://github.com/pgsty/duckdb_mooncake/releases/tag/v0.0.4"
tags:
  - "duckdb_mooncake"
  - "release"
upstream_source: ""
upstream_link: ""
aliases: [/blog/release/duckdb-mooncake-0.0.4/]
---

{{< release-card >}}

> [!WARNING] 配套引擎安全通告
> 与本扫描器配套的 Moonlink 工作进程（[`v0.3.0-pgsty.1`](/zh/release/moonlink-0.3.0-pgsty.1/)）可能提前确认强制快照。请**升级使用 [`duckdb_mooncake v0.0.5`](/zh/release/duckdb-mooncake-0.0.5/)、[`pg_mooncake 0.3.3`](/zh/release/pg-mooncake-0.3.3/) 或 [`0.3.4`](/zh/release/pg-mooncake-0.3.4/) 与 [`Moonlink v0.3.0-pgsty.2`](/zh/release/moonlink-0.3.0-pgsty.2/)**，并在将快照用于备份或迁移前使用新版工作进程重新生成快照。

**`duckdb_mooncake v0.0.4`** 是 `v0.0.2` 之后首个正式发布的 DuckDB 存储与目录扫描器 GitHub Release（合入了内部 `v0.0.3` 里程碑提交 [`69e0dbb3`](https://github.com/pgsty/duckdb_mooncake/commit/69e0dbb30b4e3614767d1af2a05c8fa70da2ca92) 的 DuckDB `v2.0.1` 升级）。本版本面向 **DuckDB `v2.0.1`**（`8d78114e90`），将 Rust RPC 客户端精确锁定至 [**`Moonlink v0.3.0-pgsty.1`**](/zh/release/moonlink-0.3.0-pgsty.1/)（`71c9dfcf`），与 [`pg_mooncake 0.3.2`](/zh/release/pg-mooncake-0.3.2/) 配套使用。

## 核心变更概览 {#changes}

| 领域 | 变更内容 |
| :--- | :--- |
| 每次扫描独立连接 | 重构 `MoonlinkClient`，每次扫描均通过 `Connect()` 独占一条 Moonlink Unix Socket 连接，不再共用单条加锁连接。同一条 SQL 查询中对同一镜像表的多次并发或重叠扫描（如自连接、子查询）互不干扰。 |
| 扫描读状态自动回收 | 扫描结束并关闭专属连接时自动释放 Moonlink 服务端对应的 `ReadState`，避免查询中断或并发扫描残留状态。 |
| DuckDB `v2.0.1` 与 RPC 锁定 | 将 DuckDB 基线从 `v2.0.0` 升级至 **DuckDB `v2.0.1`**（`8d78114e90a53823803660bf821f6073ac87da8c`），并将 `moonlink_ffi` 精确锁定至 `Moonlink v0.3.0-pgsty.1`（`71c9dfcf`）。 |
| 扩展缓存版本校验 | 在 `extension_config.cmake` 中将 `EXTENSION_VERSION` 递增为 `v0.0.4`，使 `pg_mooncake 0.3.2` 能够准确识别并拦截 DuckDB `v2.0.1` 本地缓存中残留的旧版 `v0.0.3` 二进制文件。 |
| 构建锁定与 RustSec 审计 | 将 `Corrosion` 锁定至提交 `a1a1aaa057`，更新 `CMake` 版本区间至 `3.15...3.29`，保留 SHA-256 校验的 `nanoarrow 0.7.0` 与 `CRoaring v5.5.4`。2026-11-23 RustSec 审计在 `moonlink_ffi/Cargo.lock` 中报告 **0 漏洞、0 unsound**（仅余 2 项未维护依赖提示：`RUSTSEC-2025-0141`、`RUSTSEC-2024-0436`）。 |
{.wide .expand}

## 为什么需要独立的扫描连接 {#per-scan-connections}

Moonlink 服务端在单条 RPC 连接上为每个 `(database, table)` 在 `ScanTableBegin` 到 `ScanTableEnd` 之间维护一份 `ReadState`。旧版 `duckdb_mooncake` 在 `MoonlinkClient` 内复用单一互斥连接，当同一条查询同时扫描同一张镜像表两次（例如 `SELECT ... FROM mirror a JOIN mirror b ...`）时，并发扫描会覆盖或过早释放彼此的读状态。

从 `v0.0.4` 起，每次扫描都持有专属的 `StreamPtr`，独立建立快照上下文并在连接关闭时由服务端自动回收临时扫描状态。

## PostgreSQL 安装与缓存刷新 {#upgrade}

在 PostgreSQL 环境中，扫描器由 `pg_mooncake` 预装至本地 DuckDB 扩展仓库（`mooncake.extension_repository`）。从 `v0.0.3` 升级时，请在执行 `ALTER EXTENSION pg_mooncake UPDATE` 之前先刷新 DuckDB 缓存并重新建立会话：

```sql
SELECT duckdb.raw_query(
    format('FORCE INSTALL mooncake FROM %L', current_setting('mooncake.extension_repository'))
);
```

随后断开重连，确保后端进程加载新版本扫描器。生产环境建议直接部署 [`duckdb_mooncake v0.0.5`](/zh/release/duckdb-mooncake-0.0.5/) 与 [`pg_mooncake 0.3.4`](/zh/release/pg-mooncake-0.3.4/)。更多内部原理请参阅 [duckdb_mooncake 架构指南](/zh/docs/intro/duckdb-mooncake/)。
