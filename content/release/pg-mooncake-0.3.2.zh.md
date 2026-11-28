---
title: "pg_mooncake 0.3.2：支持 PG 15–19、镜像代际与 Iceberg 0.11"
date: 2026-11-23T09:39:13Z
description: "pg_mooncake 0.3.2 带来 PostgreSQL 15–19（pgrx 0.20.0）、DuckDB v2.0.1 / pg_duckdb 1.2.1、Moonlink v0.3.0-pgsty.1、duckdb_mooncake v0.0.4、镜像代际对账、智能关机、可复现源码包与 RustSec 零漏洞。"
author: "[冯若航](https://vonng.com/) · [PGSTY](https://pgsty.com/zh/)"
authors:
  - "vonng"
images:
  - "/blog/covers/pg-mooncake-0.3.2.svg"
release_url: "https://github.com/pgsty/pg_mooncake/releases/tag/v0.3.2"
tags:
  - "pg_mooncake"
  - "release"
  - "security"
upstream_source: ""
upstream_link: ""
aliases: [/blog/release/pg-mooncake-0.3.2/]
---

{{< release-card >}}

> [!WARNING] 快照持久化安全通告
> 在 `pg_mooncake 0.3.2` 中，`CALL mooncake.create_snapshot(...)` 可能在 Apache Iceberg 尚未落盘最后一次源表提交前提前返回。请**直接升级至 [`pg_mooncake 0.3.3`](/zh/release/pg-mooncake-0.3.3/) 或 [`pg_mooncake 0.3.4`](/zh/release/pg-mooncake-0.3.4/)**，并在将快照用于备份或迁移之前为每个镜像重新生成快照；若已有基于旧快照恢复的镜像，请与源 PostgreSQL 表比对核验。

**`pg_mooncake 0.3.2`** 是 [`pg_mooncake 0.3.0`](/zh/release/pg-mooncake-0.3.0/) 之后首个正式发布的 GitHub 源码版本，完整整合了 `0.3.1` 平台升级里程碑（提交 [`7fa3202a`](https://github.com/pgsty/pg_mooncake/commit/7fa3202aaaefc4105705fe4025a9850bb7bcb10f)，在发布前由 `0.3.2` 直接替代）以及镜像代际对账、智能关机、可复现全子模块源码归档和零漏洞持久化存储栈升级。

## 组件版本矩阵 {#components}

| 组件 | 版本 / 标签 | 提交 | 说明 |
| :--- | :--- | :--- | :--- |
| **`pg_mooncake`** | `v0.3.2` | `4084aaf85c` | PostgreSQL 15–19（`pgrx 0.20.0`、Rust `1.99.1`） |
| **`moonlink`** | [`v0.3.0-pgsty.1`](/zh/release/moonlink-0.3.0-pgsty.1/) | `71c9dfcfa8` | 基于 [`v0.3.0`](/zh/release/moonlink-0.3.0/)（`dcf999a9f3`）；Iceberg `0.11.0`、Arrow/Parquet `58.4.2`、SQLx `0.9.1` |
| **`duckdb_mooncake`** | [`v0.0.4`](/zh/release/duckdb-mooncake-0.0.4/) | `da60e59d96` | 每次扫描独立 Moonlink 连接；DuckDB `v2.0.1` |
| **`pg_duckdb`** | `1.2.1` | `451d389a3f` | 内嵌 DuckDB `v2.0.1`（`8d78114e90`） |
{.wide .expand}

## 核心变更概览（自 `0.3.0` 起） {#changes}

| 领域 | 变更内容 |
| :--- | :--- |
| PostgreSQL 15–19 与 `pgrx 0.20.0` | 将 `pgrx`/`cargo-pgrx` 升级至 `0.20.0`（要求 Rust `1.99.1+`）；新增 PostgreSQL 19 支持（`pg19` 特性，适配 `TableAmRoutine` 与 `planner_hook`）；遵循 pgrx 策略移除 PostgreSQL 14（PG14 用户请继续使用 `0.3.0`）；对齐 PG18 运行时与编译期头文件版本（`heap_datum_check`）。 |
| 吸收上游 0.3 加固特性 | 引入 `mooncake.data_directory` postmaster GUC 与 `moonlink.lock` 排他锁（支持 `pg_basebackup` 与流复制备库）；通过 `planner_hook` 与 `ProcessUtility_hook` 拦截对镜像表的直接写入（`INSERT`/`UPDATE`/`DELETE`/`MERGE`/`TRUNCATE`/`COPY FROM`）和不支持的 DDL（`RENAME`/`SET SCHEMA`/`SET ACCESS METHOD`/`ATTACH PARTITION`/`INHERIT`）；移除 `mooncake.load_files`；采用原生 `parse_ident` 标识解析；在 `RecoveryFinished` 阶段于信号隔离线程中启动 `moonlink` 工作进程。 |
| 镜像代际绑定与生命周期对账 | 新增 `mooncake.mirror_registrations` 目录表、`_bind_mirror`、`_reconcile_drops`、提交前回调及 `sql_drop` 事件触发器。每个镜像绑定建表返回的唯一 Moonlink 代际标识，重启后可安全对账已提交删除与中断创建，且旧清理请求绝不会误删同名新建的替代镜像。 |
| 源端水位线与智能关机 | 配套 [`duckdb_mooncake v0.0.4`](/zh/release/duckdb-mooncake-0.0.4/) 的独立扫描连接，实时查询与快照统一读取源端 WAL 位点（`SOURCE_WATERMARK`）；PostgreSQL 进入 smart shutdown 时主动关闭 Moonlink 源连接，避免本地镜像阻塞 postmaster 优雅退出。 |
| 直接 SQL 升级与本地扫描器 | 新增从 `0.3.0` 与 `0.3.1` 直接升级的 SQL 脚本，自动校验已加载扫描器、导入存量镜像绑定并移除 `mooncake.load_files`；明确文档化本地扫描器仓库配置（`mooncake.extension_repository` 与 `duckdb.allow_unsigned_extensions = on`，无需开启 `duckdb.allow_community_extensions`）。 |
| 零漏洞存储栈与安全审计 | 存储栈升级至 **Iceberg `0.11.0`**、**OpenDAL `0.58.2`**、**Arrow/Parquet `58.4.2`** 与 **SQLx `0.9.1`**。2026-11-23 RustSec 审计在全部三个完整锁文件及默认依赖图中均报告 **0 漏洞、0 unsound**（仅余 `pg_mooncake` 5 项、`moonlink` 3 项、扫描器 FFI 2 项未维护依赖提示）。 |
| 可复现全子模块源码归档 | 新增 `scripts/source_archive.py` 生成逐字节可复现的 `pg_mooncake-0.3.2-source.tar.gz`（含全部锁定子模块共 `36,086` 个文件），并支持解压后无 `.git` 元数据直接构建 `pg_duckdb`。 |
{.wide .expand}

## 全新安装与配置 {#install}

使用目标 PostgreSQL 大版本的 `pg_config --sharedir` 拼接 `/extension/pg_mooncake` 作为本地扫描器仓库路径，并在 `postgresql.conf` 中配置：

```ini
duckdb.allow_unsigned_extensions = on
mooncake.extension_repository = '/usr/pgsql-18/share/extension/pg_mooncake'
# 使用 pg_basebackup 或流复制备库时，请在创建镜像前将数据目录设在 $PGDATA 之外：
# mooncake.data_directory = '/var/lib/pgsql/18/mooncake'
shared_preload_libraries = 'pg_duckdb,pg_mooncake'
wal_level = logical
```

保持 `duckdb.allow_community_extensions` 为默认 `off` 即可。重启 PostgreSQL 后在新会话中执行 `CREATE EXTENSION pg_mooncake CASCADE;`。若 PostgreSQL 数据路径包含非 UTF-8 字符，请同时将 `duckdb.temporary_directory` 与 `duckdb.extension_directory` 设为可写的 UTF-8 路径。

## 存量集群升级说明 {#upgrade}

- **从 PGSTY `0.3.0`（私有 WAL 版）升级**：先停止源表写入，在旧二进制下为每个镜像生成并核验快照、使用 `EXCEPT ALL` 双向比对源表与镜像数据，干净停止 PostgreSQL 后将完整存储备份与旧 `_wal` 目录离线妥善保存，再启动新工作进程。
- **从 `0.3.1` 升级**：将配套 `v0.0.4` 扫描器安装至本地扩展仓库，通过 `FORCE INSTALL mooncake FROM ...` 刷新缓存后重新建立连接，再执行 `ALTER EXTENSION pg_mooncake UPDATE TO '0.3.2';`。
- **推荐升级目标**：建议直接部署已包含 `create_snapshot` 持久化修复及 `pg_duckdb >= 1.2.1` 支持的 [`pg_mooncake 0.3.4`](/zh/release/pg-mooncake-0.3.4/)。

## 源码发布资产与校验和 {#assets}

下载后请运行 `sha256sum -c SHA256SUMS`（macOS 使用 `shasum -a 256 -c SHA256SUMS`）校验完整性。此处提供的是源码分发包，原生 Linux 软件包状态请参阅 [PGEXT 软件包矩阵](https://pgext.cloud/ext/pg_mooncake)。

```checksums
ef5b2b8006ddfdad5b9fd4ad48e485052cf4fb2fcb49cec374c23818aad12d4e  pg_mooncake-0.3.2-source.tar.gz
f0762e3661ef3c5e7c785acd123a33a637a8ff1f1b2ab2e482a2ab5c7dd1aa24  SHA256SUMS
```

## 验证总结 {#validation}

- **可复现源码包**：两次独立检出生成的源码压缩包逐字节一致（`36,086` 个跟踪文件），解压后在无 Git 元数据环境下完成 `pg_duckdb` 与 `pg_mooncake` 构建并通过 PG19 全套测试。
- **多版本运行矩阵**：覆盖 Linux ARM64 上的 PostgreSQL `15.20`、`16.16`、`17.12`（开发构建）与 `18.7`（发布构建）以及 macOS ARM64 上的 PostgreSQL `19.0`（发布构建），全部通过 **10** 组 `pg_regress` 回归测试、**3** 项版本门禁、**15** 项集成检查、未重启负向校验及 **2** 项真实重启后核验，并验证了从 `0.3.0` / `0.3.1` 的直接升级与 MinIO 对象存储场景。
