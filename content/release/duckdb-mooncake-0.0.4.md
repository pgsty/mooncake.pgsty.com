---
title: "duckdb_mooncake 0.0.4: Isolated Scan Connections & DuckDB 2.0.1"
date: 2026-11-23T09:27:50Z
description: "duckdb_mooncake v0.0.4 targets DuckDB v2.0.1, pins moonlink_ffi to Moonlink v0.3.0-pgsty.1, gives every scan its own Moonlink connection for safe overlapping scans, and enables DuckDB extension cache version checks."
author: "[Ruohang Feng](https://vonng.com/en/) · [PGSTY](https://pgsty.com)"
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

> [!WARNING] Companion Engine Advisory
> The Moonlink worker paired with this scanner ([`v0.3.0-pgsty.1`](/release/moonlink-0.3.0-pgsty.1/)) can acknowledge a forced snapshot early. **Use [`duckdb_mooncake v0.0.5`](/release/duckdb-mooncake-0.0.5/) with [`pg_mooncake 0.3.3`](/release/pg-mooncake-0.3.3/) or [`0.3.4`](/release/pg-mooncake-0.3.4/) and [`Moonlink v0.3.0-pgsty.2`](/release/moonlink-0.3.0-pgsty.2/)**, and take fresh snapshots with the updated worker before relying on them for backups or migrations.

**`duckdb_mooncake v0.0.4`** is the first published GitHub Release of the DuckDB storage and catalog scanner after `v0.0.2` (rolling in the internal `v0.0.3` DuckDB `v2.0.1` upgrade at commit [`69e0dbb3`](https://github.com/pgsty/duckdb_mooncake/commit/69e0dbb30b4e3614767d1af2a05c8fa70da2ca92)). It targets **DuckDB `v2.0.1`** (`8d78114e90`), pins its Rust RPC client to [**`Moonlink v0.3.0-pgsty.1`**](/release/moonlink-0.3.0-pgsty.1/) (`71c9dfcf`), and pairs with [`pg_mooncake 0.3.2`](/release/pg-mooncake-0.3.2/).

## Summary of Changes {#changes}

| Area | Change |
| :--- | :--- |
| Per-scan isolated connections | Refactors `MoonlinkClient` so every scan opens its own Moonlink Unix-socket stream (`Connect()`) rather than sharing a single mutex-guarded connection. Two or more concurrent or overlapping scans of the same mirror in one query (such as self-joins or subqueries) no longer collide on server-side `ReadState`. |
| Automatic read-state cleanup | Each scan releases its server-side read state cleanly when its dedicated stream closes, eliminating lingering state from aborted or overlapping scans. |
| DuckDB `v2.0.1` & pinned RPC | Advances the embedded DuckDB baseline from `v2.0.0` to **DuckDB `v2.0.1`** (`8d78114e90a53823803660bf821f6073ac87da8c`) and pins `moonlink_ffi` to `Moonlink v0.3.0-pgsty.1` (`71c9dfcf`). |
| Extension cache detection | Bumps `EXTENSION_VERSION` to `v0.0.4` in `extension_config.cmake` so `pg_mooncake 0.3.2` can detect and reject an older `v0.0.3` scanner still cached in DuckDB's `v2.0.1` extension directory. |
| Build pins & RustSec audit | Pins `Corrosion` to commit `a1a1aaa057`, updates `CMake` policy range to `3.15...3.29`, and retains SHA-256-verified `nanoarrow 0.7.0` and `CRoaring v5.5.4`. The 2026-11-23 RustSec audit reports **0 vulnerabilities and 0 unsoundness** in `moonlink_ffi/Cargo.lock` (2 unmaintained-crate notices: `RUSTSEC-2025-0141`, `RUSTSEC-2024-0436`). |
{.wide .expand}

## Why Per-Scan Connections Matter {#per-scan-connections}

Moonlink tracks one active `ReadState` per `(database, table)` on each RPC connection between `ScanTableBegin` and `ScanTableEnd`. When `duckdb_mooncake` previously multiplexed all scans through a single shared stream inside `MoonlinkClient`, queries scanning the same mirror table twice simultaneously (such as `SELECT ... FROM mirror a JOIN mirror b ...`) could overwrite or prematurely release the sibling scan's state.

In `v0.0.4`, each `MooncakeScan` acquires a dedicated `StreamPtr` via `MoonlinkClient::Connect()`, binds its scan snapshot independently, and drops the stream upon completion so Moonlink reclaims temporary scan state automatically.

## PostgreSQL Installation & Cache Refresh {#upgrade}

For PostgreSQL, use the scanner staged by `pg_mooncake` inside the configured local DuckDB extension repository (`mooncake.extension_repository`). When upgrading from scanner `v0.0.3` inside an existing DuckDB `v2.0.1` cache, refresh the cached scanner and open a fresh PostgreSQL session before running `ALTER EXTENSION pg_mooncake UPDATE`:

```sql
SELECT duckdb.raw_query(
    format('FORCE INSTALL mooncake FROM %L', current_setting('mooncake.extension_repository'))
);
```

Then reconnect so the backend loads the refreshed binary. For production deployments, upgrade directly to [`duckdb_mooncake v0.0.5`](/release/duckdb-mooncake-0.0.5/) alongside [`pg_mooncake 0.3.4`](/release/pg-mooncake-0.3.4/). See the [duckdb_mooncake Architecture Guide](/docs/intro/duckdb-mooncake/) for details.
