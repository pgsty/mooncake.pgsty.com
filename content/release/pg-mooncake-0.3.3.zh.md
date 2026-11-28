---
title: "pg_mooncake 0.3.3：强制快照持久化确认修复"
date: 2026-11-23T10:52:05Z
description: "pg_mooncake 0.3.3 内置 Moonlink v0.3.0-pgsty.2 修复 CALL mooncake.create_snapshot(...) 提前返回问题，锁定在 Linux 与 macOS 验证通过的扫描器 v0.0.5，并支持从 0.3.0–0.3.2 直接 SQL 升级。"
author: "[冯若航](https://vonng.com/) · [PGSTY](https://pgsty.com/zh/)"
authors:
  - "vonng"
images:
  - "/blog/covers/pg-mooncake-0.3.3.svg"
release_url: "https://github.com/pgsty/pg_mooncake/releases/tag/v0.3.3"
tags:
  - "pg_mooncake"
  - "release"
upstream_source: ""
upstream_link: ""
aliases: [/blog/release/pg-mooncake-0.3.3/]
---

{{< release-card >}}

**`pg_mooncake 0.3.3`** 通过将内嵌引擎升级至 [**`Moonlink v0.3.0-pgsty.2`**](/zh/release/moonlink-0.3.0-pgsty.2/) 并锁定已在 Linux 与 macOS CI 上验证通过的 [**`duckdb_mooncake v0.0.5`**](/zh/release/duckdb-mooncake-0.0.5/)，彻底修复了 `CALL mooncake.create_snapshot(...)` 的快照持久化确认缺陷。

> [!IMPORTANT] 升级后请为所有镜像重新生成快照
> 旧版工作进程可能在最后一次源表提交尚未写入 Apache Iceberg 前就从 `CALL mooncake.create_snapshot(...)` 返回。升级至 `0.3.3`（或 [`0.3.4`](/zh/release/pg-mooncake-0.3.4/)）后，在将镜像用作备份或迁移边界之前，请对每个镜像重新生成一次快照；若早期恢复结果与源 PostgreSQL 表存在差异，请以源表为准比对并按需重建受影响的镜像。

## 组件版本矩阵 {#components}

| 组件 | 版本 / 标签 | 提交 | 说明 |
| :--- | :--- | :--- | :--- |
| **`pg_mooncake`** | `v0.3.3` | `e39bb19c71` | PostgreSQL 15–19（`pgrx 0.20.0`、Rust `1.99.1`） |
| **`moonlink`** | [`v0.3.0-pgsty.2`](/zh/release/moonlink-0.3.0-pgsty.2/) | `bae6634bf6` | 严格等待已发布表提交落盘 Iceberg 后再确认快照 |
| **`duckdb_mooncake`** | [`v0.0.5`](/zh/release/duckdb-mooncake-0.0.5/) | `89413ba02d` | 锁定 `Moonlink v0.3.0-pgsty.2`，附独立 SQL 回归与 Alpine/musl CI 验证 |
| **`pg_duckdb`** | `1.2.1` | `451d389a3f` | 内嵌 DuckDB `v2.0.1`（`8d78114e90`） |
{.wide .expand}

## `0.3.3` 核心变更 {#changes}

- **修复 `create_snapshot` 持久化确认**：集成 [`Moonlink v0.3.0-pgsty.2`](/zh/release/moonlink-0.3.0-pgsty.2/)，确保 `CALL mooncake.create_snapshot(...)` 必须等到已发布表提交落盘至 Iceberg 后再向客户端返回确认。
- **锁定经验证的扫描器 `v0.0.5`**：将 [`duckdb_mooncake v0.0.5`](/zh/release/duckdb-mooncake-0.0.5/) 及其独立 SQLLogicTest 回归测试纳入源码发布归档，并在 Linux 与 macOS 上验证了对应的 CI 扫描器构建产物。
- **直接升级与旧扫描器拦截**：新增 `sql/pg_mooncake--0.3.0--0.3.3.sql`、`sql/pg_mooncake--0.3.1--0.3.3.sql` 与 `sql/pg_mooncake--0.3.2--0.3.3.sql`。从 `0.3.2` 直接升级会完整保留既有镜像注册 ID 与代际标识，并主动拦截尚未刷新的 `v0.0.4` 扫描器。

## 升级步骤 {#upgrade}

- **从 `0.3.1` 或 `0.3.2` 升级**：
  1. 安装配套的 `pg_mooncake 0.3.3` 共享库与 `duckdb_mooncake v0.0.5` 扫描器至 `mooncake.extension_repository` 配置目录，并重启 PostgreSQL。
  2. 在每个数据库中刷新本地 DuckDB 扫描器缓存：
     ```sql
     SELECT duckdb.raw_query(
         format('FORCE INSTALL mooncake FROM %L', current_setting('mooncake.extension_repository'))
     );
     ```
  3. 断开并重新建立新会话，使后端加载 `v0.0.5`，然后执行：
     ```sql
     ALTER EXTENSION pg_mooncake UPDATE TO '0.3.3';
     ```
  4. 在将镜像用于备份或迁移前，为每张镜像表重新执行一次 `CALL mooncake.create_snapshot(...)`。
- **从私有 WAL 版 PGSTY `0.3.0` 升级**：停止源表写入，在旧二进制下双向核对旧快照与源表一致性，停库后将完整存储备份与旧 `_wal` 移至离线位置保存，再按[逐库升级指南](https://github.com/pgsty/pg_mooncake/blob/v0.3.3/README.md#upgrading-a-pgsty-030-installation)完成切换。

> [!TIP] 需要兼容 `pg_duckdb 1.2.2`？
> 如需同时兼容 `pg_duckdb 1.2.1` 及更高版本（包括参考构建 `1.2.2`），建议直接升级至 [`pg_mooncake 0.3.4`](/zh/release/pg-mooncake-0.3.4/)。

## 源码发布资产与校验和 {#assets}

请下载 `pg_mooncake-0.3.3-source.tar.gz` 与 `SHA256SUMS`，并运行 `sha256sum -c SHA256SUMS`（macOS 使用 `shasum -a 256 -c SHA256SUMS`）核对摘要。压缩包已包含全部锁定的 Git 子模块。

```checksums
4a96f2a7023fac2555760ce055537a7203137526528b9f19626ada1964f24b68  pg_mooncake-0.3.3-source.tar.gz
ae4ebac2ff136298837c6d49f2015510c99b729bde8bc1ab42a5ac749da81186  SHA256SUMS
```

## 验证结果与安全审计 {#validation}

- **可复现源码包**：两次独立检出生成的递归源码包校验和完全一致（`4a96f2a7...`）。
- **端到端实测**：在 **Debian ARM64（PostgreSQL 18.7，加载 GitHub Actions 构建的扫描器）** 与 **macOS ARM64（PostgreSQL 19.0）** 上，全新安装均通过 **10** 组 SQL 回归测试、**3** 项版本门禁、**15** 项集成检查、未重启负向校验与 **2** 项真实重启后核验；PostgreSQL `15`、`16`、`17` 亦通过 Release 模式 Cargo 检查。
- **就地升级验证**：PG19 从 `0.3.2` 升级测试成功拦截了未刷新的 `v0.0.4` 扫描器，在执行缓存刷新后平滑完成升级，完整保留镜像注册 ID 与代际，且在后续写入、强制快照与服务重启后保持源表与镜像完全一致。
- **RustSec 审计（2026-11-23）**：对照 RustSec `43b5554d9d64ca91c8d0839b7150d4f8ee490cdc`，`cargo audit` 在全部三个完整锁文件（`pg_mooncake`、`moonlink` 与 `duckdb_mooncake/moonlink_ffi`）中报告 **0 项漏洞告警**，仅余 5 / 3 / 2 项未维护依赖提示（与无忽略项的严格 `cargo deny` 检查结果一致）。
