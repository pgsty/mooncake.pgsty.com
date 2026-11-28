---
title: "duckdb_mooncake 0.0.5：锁定持久化修复 RPC 与 DuckDB 2.0 CI"
date: 2026-11-23T10:48:22Z
description: "duckdb_mooncake v0.0.5 面向 DuckDB v2.0.1，将 moonlink_ffi 锁定至 Moonlink v0.3.0-pgsty.2，对齐 DuckDB 2.0 维护分支 CI 工具链并新增 Alpine/musl 构建与独立 SQLLogicTest 测试。"
author: "[冯若航](https://vonng.com/) · [PGSTY](https://pgsty.com/zh/)"
authors:
  - "vonng"
images:
  - "/blog/covers/duckdb-mooncake-0.0.5.svg"
release_url: "https://github.com/pgsty/duckdb_mooncake/releases/tag/v0.0.5"
tags:
  - "duckdb_mooncake"
  - "release"
upstream_source: ""
upstream_link: ""
aliases: [/blog/release/duckdb-mooncake-0.0.5/]
---

{{< release-card >}}

**`duckdb_mooncake v0.0.5`** 面向 **DuckDB `v2.0.1`**（`8d78114e90`），将 Rust RPC 客户端（`moonlink_ffi`）精确锁定至包含快照持久化修复的 [**`Moonlink v0.3.0-pgsty.2`**](/zh/release/moonlink-0.3.0-pgsty.2/)（`bae6634b`），与 [`pg_mooncake 0.3.3`](/zh/release/pg-mooncake-0.3.3/) 及 [`pg_mooncake 0.3.4`](/zh/release/pg-mooncake-0.3.4/) 配套使用。

## 核心变更概览 {#changes}

| 领域 | 变更内容 |
| :--- | :--- |
| 锁定持久化修复版 RPC | 将 `moonlink_ffi` 锁定至 `Moonlink v0.3.0-pgsty.2`（`bae6634b`），并将 `EXTENSION_VERSION` 递增至 `v0.0.5`，使 `pg_mooncake 0.3.3` 与 `0.3.4` 在升级时能强制校验并拦截未刷新的旧版 `v0.0.3` / `v0.0.4` 扫描器。 |
| 对齐 DuckDB 2.0 CI 工具链 | 将构建与格式化工作流（`.github/workflows/MainDistributionPipeline.yml`、`CMakeLists.txt`）统一至与 `extension-ci-tools` 子模块一致的 DuckDB 2.0 维护分支提交。 |
| 扩展构建矩阵 | 在标准 Linux 与 macOS 目标之外，将 **Alpine/musl** 纳入 GitHub Actions 构建矩阵（参见 [CI Run #45157587099](https://github.com/pgsty/duckdb_mooncake/actions/runs/45157587099)）。 |
| 独立 SQLLogicTest 回归 | 扩充 `test/sql/mooncake.test`，在隔离的 DuckDB 测试目录中直接加载刚构建的 `mooncake.duckdb_extension`，验证扩展加载与存储注册状态，并覆盖 `ATTACH ... (TYPE mooncake, ...)` 参数检查。 |
{.wide .expand}

## PostgreSQL 配套关系与缓存刷新 {#pairing}

`duckdb_mooncake v0.0.5` 是 [`pg_mooncake 0.3.3`](/zh/release/pg-mooncake-0.3.3/)（`pg_duckdb 1.2.1`）与 [`pg_mooncake 0.3.4`](/zh/release/pg-mooncake-0.3.4/)（接受 `pg_duckdb >= 1.2.1`，参考构建为 `1.2.2`，二者均内嵌 DuckDB `v2.0.1`）要求的配套扫描器。若部署了内嵌更新版 DuckDB 引擎的 `pg_duckdb`，请针对目标 DuckDB 版本与平台重新编译 `duckdb_mooncake v0.0.5`。

从旧版扫描器（`v0.0.3` 或 `v0.0.4`）升级存量 PostgreSQL 集群时：

1. 将新版 `mooncake.duckdb_extension` 安装到 `mooncake.extension_repository` 指定的本地扩展仓库目录，并重启 PostgreSQL。
2. 在数据库中刷新 DuckDB 扩展缓存：
   ```sql
   SELECT duckdb.raw_query(
       format('FORCE INSTALL mooncake FROM %L', current_setting('mooncake.extension_repository'))
   );
   ```
3. 打开新会话重新连接，使后端加载 `v0.0.5`，随后执行 `ALTER EXTENSION pg_mooncake UPDATE TO '0.3.4';`（或 `'0.3.3'`）。

## 独立 DuckDB 使用与验证 {#standalone}

在 PostgreSQL 之外，启用了本地未签名扩展加载的独立 DuckDB `v2.0.1` 会话可直接加载 `mooncake.duckdb_extension` 并挂载运行中的 Moonlink Unix Socket：

```sql
LOAD '/absolute/path/to/mooncake.duckdb_extension';
ATTACH DATABASE 'mooncake' (
    TYPE mooncake,
    URI '/var/lib/postgresql/data/pg_mooncake/moonlink.sock',
    DATABASE 'postgres'
);
SELECT * FROM mooncake.public.trades LIMIT 10;
```

GitHub Actions 构建产出的扫描器（[CI Run #45157587099](https://github.com/pgsty/duckdb_mooncake/actions/runs/45157587099)）已在 Linux 与 macOS 上完成验证，并在 Debian ARM64（`PostgreSQL 18.7`）与 macOS ARM64（`PostgreSQL 19.0`）的 `pg_mooncake` 集成测试中实测加载通过。
