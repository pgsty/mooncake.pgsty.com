---
title: "pg_mooncake 0.3.4：兼容 pg_duckdb 1.2.1+ 与全路径直接升级"
date: 2026-11-24T01:56:00Z
description: "pg_mooncake 0.3.4 在安装与升级时接受 pg_duckdb 1.2.1 及更高版本（参考构建为基于 DuckDB v2.0.1 的 1.2.2），修复源码包 PGXS 模块版本传递，提供 0.3.0–0.3.3 全路径直接 SQL 升级并细化 0.3.0 私有 WAL 安全退场流程。"
author: "[冯若航](https://vonng.com/) · [PGSTY](https://pgsty.com/zh/)"
authors:
  - "vonng"
images:
  - "/blog/covers/pg-mooncake-0.3.4.svg"
release_url: "https://github.com/pgsty/pg_mooncake/releases/tag/v0.3.4"
tags:
  - "pg_mooncake"
  - "release"
upstream_source: ""
upstream_link: ""
aliases: [/blog/release/pg-mooncake-0.3.4/]
---

{{< release-card >}}

**`pg_mooncake 0.3.4`** 解除对 `pg_duckdb` 单一精确版本的硬性绑定，在创建与升级扩展时接受 **`pg_duckdb 1.2.1` 及更高版本**，并将参考构建升级至 **`pg_duckdb 1.2.2`**（内嵌 **DuckDB `v2.0.1`**）。本版本继续内置 [**`Moonlink v0.3.0-pgsty.2`**](/zh/release/moonlink-0.3.0-pgsty.2/) 与 [**`duckdb_mooncake v0.0.5`**](/zh/release/duckdb-mooncake-0.0.5/)，提供从 PGSTY `0.3.0` 至 `0.3.3` 全部历史版本的直接 SQL 升级路径，并在 **PostgreSQL 15 至 19** 全系列大版本上完成端到端验证。

## 组件版本矩阵 {#components}

| 组件 | 版本 / 标签 | 提交 | 说明 |
| :--- | :--- | :--- | :--- |
| **`pg_mooncake`** | `v0.3.4` | `479f8ec8c2` | PostgreSQL 15–19（`pgrx 0.20.0`、Rust `1.99.1`） |
| **`pg_duckdb`** | `>= 1.2.1`（参考 `1.2.2`） | `4e921ffbe4` | 语义化版本下界校验；实测 `1.2.2` 与 `1.2.1` 均内嵌 DuckDB `v2.0.1` |
| **`moonlink`** | [`v0.3.0-pgsty.2`](/zh/release/moonlink-0.3.0-pgsty.2/) | `bae6634bf6` | 强制快照持久化确认；Iceberg `0.11.0`、Arrow/Parquet `58.4.2`、SQLx `0.9.1` |
| **`duckdb_mooncake`** | [`v0.0.5`](/zh/release/duckdb-mooncake-0.0.5/) | `89413ba02d` | DuckDB `v2.0.1`（`8d78114e90`）；独立扫描连接与持久化修复版 RPC |
{.wide .expand}

## 核心变更概览 {#changes}

| 领域 | 变更内容 |
| :--- | :--- |
| `pg_duckdb >= 1.2.1` 版本下界校验 | 在安装与升级 SQL 中以语义化版本下界（支持 `major.minor.patch` 数值比较与预发布后缀优先级）替代精确的 `= 1.2.1` 限制。实测 `pg_duckdb` `1.2.1` 与 `1.2.2` 均内嵌 DuckDB `v2.0.1` 并可直接共用内置扫描器 `v0.0.5`；若部署内嵌其他 DuckDB 版本的更新版 `pg_duckdb`，请核验其 PostgreSQL 接口并提供针对目标引擎与平台编译的 `v0.0.5` 扫描器。 |
| PGXS 源码构建版本精确传递 | 新增 `scripts/pg_duckdb.mk`，通过 `override CPPFLAGS` 从 `versions.json` 注入 `-DPG_DUCKDB_VERSION` 并在锁定版本变更时自动重建 `src/pgduckdb.o`，确保 Git 检出与解压源码包构建出的 `pg_duckdb` 模块版本号完全一致。 |
| `0.3.0`–`0.3.3` 全路径直接 SQL 升级 | 提供 `0.3.0--0.3.4`、`0.3.1--0.3.4`、`0.3.2--0.3.4` 与 `0.3.3--0.3.4` 直接升级脚本。从 `0.3.2` 与 `0.3.3` 升级完整保留既有镜像注册记录与代际标识，同时校验 `pg_duckdb >= 1.2.1` 与已加载的 `v0.0.5` 扫描器。 |
| `0.3.0` 私有 WAL 安全退场流程 | 详细规范在退役旧版 `0.3.0` 工作进程私有 `_wal` 目录之前，如何写入事务逻辑 WAL 消息并核对 `flush_lsn`，确保最后一笔源表变更已完整持久化至 Iceberg。 |
{.wide .expand}

## 升级至 `0.3.4` {#upgrade}

### 从 `0.3.1`、`0.3.2` 或 `0.3.3` 升级 {#upgrade-031-033}

1. 安装 `pg_mooncake 0.3.4` 共享库、兼容的 `pg_duckdb`（`>= 1.2.1`，参考版本 `1.2.2`）以及本地 `mooncake.extension_repository` 中的 `v0.0.5` 扫描器，随后重启 PostgreSQL。
2. 若从 `0.3.1` 或 `0.3.2` 升级，请先刷新 DuckDB 缓存的旧扫描器，并断开重连以加载 `v0.0.5`：
   ```sql
   SELECT duckdb.raw_query(
       format('FORCE INSTALL mooncake FROM %L', current_setting('mooncake.extension_repository'))
   );
   ```
3. 在每个安装了 `pg_mooncake` 的数据库中，先将 `pg_duckdb` SQL 扩展升级至与共享库一致的版本（如已升级 `pg_duckdb` 软件包），再升级 `pg_mooncake`：
   ```sql
   ALTER EXTENSION pg_duckdb UPDATE TO '1.2.2';
   ALTER EXTENSION pg_mooncake UPDATE TO '0.3.4';
   ```
4. 若从 `0.3.1` 或 `0.3.2` 升级，请先对每个镜像重新执行一次 `CALL mooncake.create_snapshot(...)`，再将其作为备份或迁移边界使用。

### 从私有 WAL 版 PGSTY `0.3.0` 升级 {#upgrade-030}

PGSTY `0.3.0` 使用 `Moonlink v0.0.1`（`b298ef74`），可能在数据仅写入私有 `_wal`、尚未落盘 Iceberg 时就确认源变更。在切换二进制文件前，请对**每个包含镜像的数据库**依次执行以下步骤：

1. 停止对所有源表（含远程源表）的写入，并为 PostgreSQL 集群与完整 Moonlink 目录做好可恢复备份。
2. 在**旧版 `0.3.0` 二进制**下等待所有镜像追平静默源表，使用 `EXCEPT ALL` 双向比对全部列，并记录 `mooncake.list_tables()` 返回的 `commit_lsn`。对同实例源表，请在开启自动提交的**同一会话**中依次执行以下两条语句，使快照获得晚于最后一笔源写入的提交 LSN：
   ```sql
   SELECT pg_catalog.pg_logical_emit_message(true, 'pg_mooncake_upgrade', 'snapshot');
   CALL mooncake.create_snapshot('schema.mirror');
   ```
   再次查询 `mooncake.list_tables()`，**仅当** `flush_lsn` 已覆盖所记录的最后一次源变更（包括清空整张表的删除操作）时才继续下一步。
3. 干净停止 PostgreSQL，将旧 `_wal` 目录移出活跃 Moonlink 数据目录并与备份一同离线保存（新工作进程检测到非空 `_wal` 会拒绝启动）。
4. 安装配套的 `pg_mooncake 0.3.4`、`pg_duckdb` 与 `v0.0.5` 扫描器，启动 PostgreSQL，在新会话中执行 `ALTER EXTENSION pg_duckdb UPDATE TO '1.2.2';`（如已升级）与 `ALTER EXTENSION pg_mooncake UPDATE TO '0.3.4';`。
5. 再次双向核验源表与镜像数据一致，在源表提交一笔可识别的验证变更、确认镜像同步并生成一次新快照后再恢复业务写入。远程源表升级细节请参阅[完整升级指南](https://github.com/pgsty/pg_mooncake/blob/v0.3.4/README.md#upgrading-a-pgsty-030-installation)。

## 源码发布资产与校验和 {#assets}

附件 `pg_mooncake-0.3.4-source.tar.gz` 包含全部锁定的 Git 子模块。下载后请运行 `sha256sum -c SHA256SUMS`（macOS 使用 `shasum -a 256 -c SHA256SUMS`）校验完整性。完整代码差异请参阅 [`v0.3.3...v0.3.4`](https://github.com/pgsty/pg_mooncake/compare/v0.3.3...v0.3.4)。

```checksums
0b92e9d2ceb297be4862fc54444b40f585f0a0aceaa96b018de18b89c528e7bb  pg_mooncake-0.3.4-source.tar.gz
470812b9d2f53397dc964a3134a3bf08af0475682af54b7ad2c7fe8fbf7aa036  SHA256SUMS
```

## 验证总结 {#validation}

| 平台与引擎 | 测试覆盖 |
| :--- | :--- |
| **Linux ARM64 · PostgreSQL 15、16、17、18、19** | 分别使用 `pg_duckdb 1.2.1` 与 `pg_duckdb 1.2.2` 完成测试；在 `1.2.2` 下，全部五个 PostgreSQL 大版本（`15`–`19`）均通过 **10** 组 `pg_regress` SQL 回归与跨真实重启的完整集成验证。 |
| **macOS ARM64 · PostgreSQL 19** | 通过全套 SQL 回归测试与跨重启集成验证。 |
| **升级路径矩阵** | 使用真实存量镜像数据端到端验证了从全部四个历史 PGSTY 版本（`0.3.0`、`0.3.1`、`0.3.2`、`0.3.3`）的直接升级。 |
{.wide .expand}
