---
title: "moonlink 0.3.0-pgsty.2：Iceberg 强制快照持久化确认修复"
date: 2026-11-23T10:41:48Z
description: "PGSTY Moonlink v0.3.0-pgsty.2 修复 create_snapshot 在表提交尚未落盘 Iceberg 时提前返回的问题，强制等待已发布表提交写入 Iceberg 后再确认，并通过混沌、单元测试与 PostgreSQL 19 CDC 全量验证。"
author: "[冯若航](https://vonng.com/) · [PGSTY](https://pgsty.com/zh/)"
authors:
  - "vonng"
images:
  - "/blog/covers/moonlink-0.3.0-pgsty.2.svg"
release_url: "https://github.com/pgsty/moonlink/releases/tag/v0.3.0-pgsty.2"
tags:
  - "moonlink"
  - "release"
upstream_source: ""
upstream_link: ""
aliases: [/blog/release/moonlink-0.3.0-pgsty.2/]
---

{{< release-card >}}

**Moonlink `v0.3.0-pgsty.2`** 修复了 `create_snapshot` 的快照持久化确认缺陷：此前强制快照可能在最新源表提交尚未持久化到 Apache Iceberg 前就提前返回。本版本与 [`pg_mooncake 0.3.3`](/zh/release/pg-mooncake-0.3.3/)、[`pg_mooncake 0.3.4`](/zh/release/pg-mooncake-0.3.4/) 及 [`duckdb_mooncake v0.0.5`](/zh/release/duckdb-mooncake-0.0.5/) 配套使用。

## 修复详情 {#fix}

在 [`v0.3.0-pgsty.1`](/zh/release/moonlink-0.3.0-pgsty.1/)（及上游 `v0.3.0` 基线）中，复制流水位线（`replication_lsn`）可能已覆盖某次源事务提交，而对应镜像的 `TableHandler` 仍在处理或刷写较早版本。此时若 `create_snapshot` 仅检查复制水位线，就会在 Iceberg 尚未落盘最新表提交的情况下提前向调用方返回成功。

`v0.3.0-pgsty.2`（提交 [`bc99ce4d`](https://github.com/pgsty/moonlink/commit/bc99ce4d07fe6af9675cecd7e2c199fe76abd17c) 与 [`bae6634b`](https://github.com/pgsty/moonlink/commit/bae6634bf691c3153ff41985d823dcedc2bd949b)）从根源上消除了该竞态：

- **为 `TableHandler` 引入表提交监控通道**：`TableHandler` 现同时观测表级已发布提交水位线（`commit_lsn_rx`）与复制流水位线（`replication_lsn_rx`）。
- **严格等待表提交落盘 Iceberg**：`create_snapshot` 必须等到所有已发布的表提交真正持久化到 Iceberg 快照之后，才会向调用方返回确认。
- **发布目录布局回归测试**：补充针对旧版源指纹（`source_fingerprints`）以及被占用 Iceberg 目录路径的 CDC 回归测试，确保与 PGSTY 发布目录布局完全一致。

## 升级后必做操作 {#upgrade-action}

> [!IMPORTANT] 升级后请重新生成镜像快照
> 安装包含 `Moonlink v0.3.0-pgsty.2` 的新版工作进程（`pg_mooncake 0.3.3` 或 `0.3.4`）后，在将镜像用于备份或迁移边界之前，请先对每个镜像重新执行 `CALL mooncake.create_snapshot(...)`。若此前基于旧版快照恢复的镜像已发现数据缺失，请以源 PostgreSQL 表为准进行比对，并按需重建受影响的镜像。

## 嵌入式 Rust API 变更说明 {#rust-api}

直接构造 `TableHandler` 的独立 Rust 应用现在必须在传入复制水位线监控通道（`replication_lsn_rx`）的同时提供表提交监控通道（`commit_lsn_rx`），详见[对应标签 README](https://github.com/pgsty/moonlink/blob/v0.3.0-pgsty.2/README.md)：

- 在将提交事件入队**之前**发布表提交位点；
- 在提交事件入队**之后**推进复制流水位线。

本版本保持与 `v0.3.0-pgsty.1` 相同的持久化依赖栈（`Iceberg 0.11.0`、`OpenDAL 0.58.2`、`Arrow`/`Parquet 58.4.2`、`SQLx 0.9.1`、`libsqlite3-sys 0.40.0`）以及 RustSec 零漏洞审计状态。

## 验证结果 {#validation}

| 测试套件 | 结果 |
| :--- | :--- |
| 原始复现失败的混沌种子 | 修复后连续通过 **3/3** 次运行 |
| 本地工作区单元测试（`cargo nextest`） | **771/771** 项全部通过 |
| PostgreSQL 19 CDC 集成测试集 | **131/131** 项全部通过（含真实服务重启） |
| Linux CI 流水线 | [Run #45153482056](https://github.com/pgsty/moonlink/actions/runs/45153482056)，覆盖混沌测试、对象存储与 PostgreSQL 集成 |
{.wide .expand}
