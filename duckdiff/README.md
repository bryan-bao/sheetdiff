# DuckDiff — Zero-Dependency SQLite, Parquet & JSONL Viewer, SQL Runner & Git Schema Diff

**Open `.parquet`, `.sqlite`, `.db`, and `.jsonl` files instantly inside VS Code, Cursor & Windsurf — with zero Python, zero DuckDB CLI, and zero fragile C++ `.node` binaries.**

![SQL Query Runner on Parquet & SQLite](media/hero-sql.png)

## Why Data & Backend Engineers Switch to DuckDiff

Most database and Parquet viewers break whenever VS Code or Cursor updates Electron (`NODE_MODULE_VERSION` C++ mismatch) or force you to install Python `pyarrow` / external drivers. **DuckDiff** runs 100% self-contained inside your editor:

1. **Instant Local Viewer & ANSI SQL Runner (`100% Free`)**:
   - Double-click any **`.parquet`** (Snappy, Zstd, Gzip, Brotli, LZ4, Dictionary, RLE), **`.sqlite / .sqlite3 / .db`**, or **`.jsonl / .ndjson`** file to browse tables, columns, primary keys, indexes, and row groups immediately.
   - Run full SQL queries (`SELECT`, `JOIN`, `GROUP BY`, `CTE WITH`, `WINDOW` functions) directly on **Apache Parquet** and **JSONL** files without spinning up Python or Jupyter!
2. **Git & Two-Database Schema + Primary-Key Data Diff (`Pro` — 3 Free Full Trials Included)**:
   - Binary `.sqlite` and `.parquet` files show up as `Binary files differ` in Git. Right-click any dataset in the Git SCM panel (`HEAD vs Working Tree`) or compare `staging.db ↔ prod.db` / `train_v1.parquet ↔ train_v2.parquet`:
   - Detects **Breaking Schema Drift** (dropped columns, incompatible type changes, altered primary keys, index changes) and aligns rows by Primary Key to pinpoint exact cell `before → after` deltas.
   - **Auto-Generates Safe Transactional Migration SQL** (including atomic 4-step SQLite table rebuild scripts when altering column types or constraints) + 1-click **GitHub PR Markdown Summary**.

![Git Schema & Row Diff + Auto Migration SQL](media/hero-diff.png)

3. **Column Health Profiler & Foreign-Key Integrity Guard (`Pro`)**:
   - 1-click scan across any table or Parquet dataset for **Null spikes, distinct cardinality, min/max/mean distributions, duplicate primary keys, and orphan foreign-key violations**.
4. **1-Click Polyglot Exporter (`Pro`)**:
   - Convert any SQL query result or table directly into **binary Apache `.parquet`**, **Prisma ORM `model`**, **TypeScript `interface`**, **Postgres/SQLite DDL + `INSERT` SQL**, **NDJSON**, or **RFC-4180 CSV**.

---

## Privacy & 100% Local Data Processing

- **Zero dataset upload**: All `.sqlite`, `.parquet`, and `.jsonl` parsing, SQL execution, and schema/data diffing happen **100% locally in memory** on your machine. Table names, SQL queries, and cell contents never leave your computer.
- Strictly respects VS Code's global `telemetry.telemetryLevel` and `duckdiff.telemetryEnabled` settings.
