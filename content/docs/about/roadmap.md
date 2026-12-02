---
title: "Roadmap"
linkTitle: "Roadmap"
description: "Historical v0.2 feature roadmap from Mooncake Labs and current PGSTY maintenance focus."
weight: 10
icon: "fa-solid fa-road"
upstream_source: "docs"
upstream_link: "https://web.archive.org/web/20251207085834/https://docs.mooncake.dev/pg/roadmap"
aliases:
  - /pg/roadmap/
  - /roadmap/
---

> The upstream roadmap preserves Mooncake Labs’ v0.2 plans. The PGSTY section follows the component versions pinned by `pg_mooncake` v0.3.4. [Release and component versions](/release/pg-mooncake-0.3.4/)

---

## PGSTY Maintenance Focus (`v0.3.0+`)

`pg_mooncake` v0.3.4 pins `moonlink` v0.3.0-pgsty.2 and `duckdb_mooncake` v0.0.5. Maintenance covers the following paths.

1. **PostgreSQL 15–19.** Keep the extension building on `pgrx 0.20.0` and verify CDC ingestion and queries on each supported major.
2. **DuckDB compatibility.** Installation and upgrade require `pg_duckdb >= 1.2.1`. The reference build uses `pg_duckdb 1.2.2` with DuckDB `2.0.1`. Build the scanner for the DuckDB version and platform used in the deployment.
3. **Correctness & Fail-Fast Guards**: Enforcing runtime `pg_duckdb` version checks, LSN-consistent snapshot reads on columnstore tables, automatic `REPLICA IDENTITY FULL` propagation across partitioned table hierarchies, and explicit `0A000` errors on deprecated helpers.
4. **Dependency Security Hygiene**: Regularly auditing and upgrading Rust dependencies across all three lockfiles (`pg_mooncake`, `moonlink`, `duckdb_mooncake/moonlink_ffi`) against the RustSec Advisory Database.

---

## Historical Upstream Roadmap (`v0.2`)

The following four capabilities were outlined by Mooncake Labs for the `v0.2` architecture:

### 1. Columnstore Table for Logs / Events

Introduce an **append-only** mode for `columnstore` tables:

- Optimized for streaming ingestion and out-of-order inserts.
- Built-in time-based partitioning and retention policies.
- Targeted at observability, telemetry, and high-throughput event pipelines.

### 2. Native Columnstore Tables (Without a Backing Rowstore)

Create and write directly to a `columnstore` table without requiring a companion PostgreSQL heap table:

```sql
CREATE TABLE table_name (
    ...
) USING columnstore;
```

- Supports standard `INSERT`, `SELECT`, `UPDATE`, `DELETE`, and `COPY` directly against the columnstore access method.
- Note: Native `USING columnstore` tables were available in [`v0.1` (Delta Lake)](/docs/v0.1/columnstore-ddl/), whereas `v0.2` and `v0.3.0` use [`mooncake.create_table(dst, src)`](/docs/reference/create-columnstore/) to mirror a PostgreSQL heap table via logical replication.

### 3. Write to Existing Iceberg Tables

Create a `columnstore` mirror in PostgreSQL that writes into an existing external Apache Iceberg table managed by a REST or JDBC catalog, allowing bilateral interoperability with Spark, Trino, and Flink writers.

### 4. Query Routing & Partitioned Tables

Transparently route analytical queries across hybrid rowstore + columnstore partitioned hierarchies without requiring manual `UNION ALL` queries or explicit dual-table references.
