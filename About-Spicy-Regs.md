# About Spicy Regs

**Spicy Regs** is an open platform for exploring and analyzing federal regulatory data from [regulations.gov](https://www.regulations.gov). Built by volunteers at [CivicTechDC](https://www.civictechdc.org/), it makes the U.S. rulemaking process more accessible to everyone — researchers, journalists, advocates, and curious citizens alike.

## Why Spicy Regs?

The federal government publishes enormous amounts of regulatory data — proposed rules, public comments, final rules — but navigating it is hard. Regulations.gov is the official portal, but it has significant limitations:

- **Search is limited** — you can't easily explore trends, compare agencies, or do bulk analysis
- **Data is siloed** — comments, dockets, and documents aren't easy to connect at scale
- **No analytics** — there's no way to see which rules got the most comments, track agency activity over time, or identify patterns

Spicy Regs solves this by making the full dataset queryable, browsable, and analyzable — right in your browser.

## The Dataset

Spicy Regs provides access to one of the most comprehensive open datasets of U.S. regulatory activity:

| Data Type | Count |
|-----------|-------|
| **Public Comments** | ~24.7 million |
| **Documents** | ~2 million |
| **Dockets** | ~346,000 |
| **Agencies** | 178+ |

The raw data originates from [Mirrulations](https://github.com/MoravianUniversity/mirrern), a project that mirrors the regulations.gov API into a public S3 bucket. Spicy Regs transforms this raw data into optimized, queryable formats.

## How It Works

1. **Python ETL pipeline** pulls raw JSON data from the Mirrulations S3 bucket
2. Data is cleaned, deduplicated, and converted to **Apache Parquet** format (a columnar format optimized for analytics)
3. Parquet files are uploaded to **Cloudflare R2** (a fast, free-egress object store)
4. The **Next.js web app** loads data directly in the browser using **DuckDB-WASM** — a full SQL engine running client-side

This means **no backend server is needed** for queries. Your browser does the work, which keeps costs low and makes the platform easy to deploy and maintain.

## How to Use It

- **Browse the app** at [app.spicy-regs.dev](https://app.spicy-regs.dev) or [spicy-regs.vercel.app](https://spicy-regs.vercel.app)
- **Filter by "Open for Comment"** to find dockets currently accepting public comments (live as of Feb 2025)
- **Explore Jupyter notebooks** in the [/notebooks](https://github.com/civictechdc/spicy-regs/tree/main/notebooks) directory for data analysis examples
- **Run queries** directly against the public Parquet files using DuckDB, Python, R, or any tool that reads Parquet

### Example: Query the data directly

```sql
-- Find the top 10 most-commented dockets
SELECT docket_id, COUNT(*) as comment_count
FROM read_parquet('https://pub-5fc11ad134984edf8d9af452dd1849d6.r2.dev/comments_optimized/year=2024/part-0.parquet')
GROUP BY docket_id
ORDER BY comment_count DESC
LIMIT 10;
```

## Project Links

- **GitHub:** [civictechdc/spicy-regs](https://github.com/civictechdc/spicy-regs)
- **Slack:** [#spicy-regs on CivicTechDC Slack](https://civictechdc.slack.com/archives/C09H576E6LU)
- **Notebooks (Binder):** [Launch in browser](https://mybinder.org/v2/gh/civictechdc/spicy-regs/HEAD?urlpath=%2Fdoc%2Ftree%2Fnotebooks%2FREADME.md)

## Get Involved

Spicy Regs is built by volunteers and welcomes contributors of all skill levels — whether you write code, understand policy, or just want to learn. See the [[Getting Started]] page to jump in.
