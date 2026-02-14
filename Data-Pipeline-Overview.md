# Data Pipeline Overview

This page explains how Spicy Regs gets data from the federal government into your browser — in plain language. For full technical details, see the [ETL README](https://github.com/civictechdc/spicy-regs/tree/main/etl) in the repo.

## The Big Picture

```
Regulations.gov API  →  Mirrulations (S3)  →  Spicy Regs ETL  →  Cloudflare R2  →  Your Browser
     (source)            (mirror)              (transform)         (storage)        (query)
```

1. **Regulations.gov** is the official government source of regulatory data
2. **Mirrulations** mirrors that data into a public Amazon S3 bucket as raw JSON files
3. **Spicy Regs ETL** transforms the raw JSON into optimized, analytics-friendly files
4. **Cloudflare R2** hosts the processed files for fast, free access
5. **Your browser** queries the data directly using DuckDB-WASM — no server required

## Step by Step

### 1. Data Source: Mirrulations

[Mirrulations](https://github.com/MoravianUniversity/mirrern) is a project from Moravian University that continuously mirrors the regulations.gov API into a public S3 bucket. It stores raw JSON responses organized by agency, making the data available for bulk analysis.

**Why not query regulations.gov directly?**
- The official API has strict rate limits
- Bulk downloads aren't supported
- Historical data can be inconsistent or missing

### 2. Extract & Transform: The ETL Pipeline

"ETL" stands for **Extract, Transform, Load** — a standard pattern for data processing.

Our Python-based ETL pipeline:

- **Extracts** raw JSON files from the Mirrulations S3 bucket
- **Transforms** them by:
  - Parsing and normalizing fields (dates, IDs, agency codes)
  - Deduplicating records
  - Splitting data into three tables: **dockets**, **documents**, and **comments**
  - Sorting for fast querying (by agency, date, etc.)
- **Loads** the results as Apache Parquet files to Cloudflare R2

### 3. Data Format: Apache Parquet

We store data as [Apache Parquet](https://parquet.apache.org/) files — a columnar format used widely in data engineering and analytics.

**Why Parquet?**

| Feature | Benefit |
|---------|---------|
| **Columnar storage** | Read only the columns you need (fast queries) |
| **Compression (zstd)** | Files are 5–10x smaller than raw JSON |
| **Statistics in metadata** | Query engines can skip irrelevant data without reading it |
| **Universal support** | Works with DuckDB, Python, R, Spark, and many other tools |

### 4. Storage: Cloudflare R2

Processed files are uploaded to [Cloudflare R2](https://developers.cloudflare.com/r2/), an object storage service similar to Amazon S3 but with **free egress** (no charge for data downloads).

This means anyone can query the data at any time without worrying about bandwidth costs — important for a free, open-source project.

### 5. Frontend: DuckDB-WASM in the Browser

The Spicy Regs web app uses [DuckDB-WASM](https://duckdb.org/docs/api/wasm/overview.html) — a full SQL query engine compiled to WebAssembly that runs entirely in your browser.

**How it works:**
1. The browser loads the DuckDB-WASM engine
2. SQL queries are sent to Parquet files on R2 using HTTP range requests
3. DuckDB reads only the data it needs (thanks to Parquet's columnar format and metadata)
4. Results appear in the browser — no backend server needed

This architecture keeps costs near zero and means anyone can fork and deploy their own instance.

## The Three Tables

### Dockets (~346K records)

| Field | Description |
|-------|-------------|
| `docket_id` | Unique identifier (e.g., `EPA-HQ-OAR-2021-0317`) |
| `agency_code` | Agency abbreviation (e.g., `EPA`, `FDA`) |
| `title` | Docket title |
| `docket_type` | Rulemaking or Nonrulemaking |
| `modify_date` | Last modified |
| `abstract` | Description |

### Documents (~2M records)

| Field | Description |
|-------|-------------|
| `document_id` | Unique identifier |
| `docket_id` | Parent docket |
| `agency_code` | Agency abbreviation |
| `title` | Document title |
| `document_type` | Rule, Proposed Rule, Notice, etc. |
| `posted_date` | Date posted |
| `comment_start_date` | Comment period start |
| `comment_end_date` | Comment period end |
| `file_url` | Link to original document |

### Comments (~24.7M records)

| Field | Description |
|-------|-------------|
| `comment_id` | Unique identifier |
| `docket_id` | Parent docket |
| `agency_code` | Agency abbreviation |
| `title` | Commenter name/title |
| `comment` | Full text of the comment |
| `posted_date` | Date posted |
| `receive_date` | Date received by agency |

Comments are **Hive-partitioned by year** for performance — meaning comments from each year are stored in separate files, so queries filtering by year only read the relevant partition.

## Pre-Computed Analytics

In addition to the raw tables, the pipeline generates pre-computed analytics as JSON files:

- **statistics.json** — Overall counts and summary stats
- **agency_activity.json** — Activity metrics per agency
- **comment_trends.json** — Comment volume over time
- **cross_agency.json** — Cross-agency comparisons
- **frequent_commenters.json** — Most active commenters
- **campaigns.json** — Detected coordinated commenting campaigns
- **organizations.json** — Identified organizational commenters

These power dashboard views and charts without requiring real-time queries over millions of records.

## Incremental Updates

The ETL pipeline tracks which S3 keys have already been processed in a `manifest.parquet` file. On subsequent runs, only new or changed data is processed. This makes updates faster and more efficient.

## Learn More

- [ETL README](https://github.com/civictechdc/spicy-regs/tree/main/etl) — Full technical documentation
- [[About Spicy Regs]] — Project overview
- [[Getting Started]] — How to contribute to the pipeline
- [[Understanding Regulations.gov]] — Where the data comes from
