# Roadmap

This page outlines where Spicy Regs is today, where it's headed next, and the longer-term vision.

## Current Status ✅

Spicy Regs has a working end-to-end pipeline with recent major improvements:

- **ETL pipeline** — Python scripts that pull raw JSON from the Mirrulations S3 bucket, transform it into optimized Parquet files, and upload to Cloudflare R2
- **Full dataset available** — ~24.7M comments, ~2M documents, ~346K dockets across 178+ agencies
- **Web frontend** — Next.js app with DuckDB-WASM for client-side querying, now featuring a redesigned OpenPolicy-inspired light theme (launched Feb 2025)
- **Document-centric UX** — New docket detail view with DocumentList component, enriched dockets with document/comment counts, and urgency-coded comment period badges
- **Performance optimizations** — Pre-aggregated comment counts, year-partitioned queries, and intelligent partition pruning for faster data loading
- **"Open for Comment" filter** — Live filter for dockets with active comment periods
- **Jupyter notebooks** — Example analyses runnable via Binder
- **Public Parquet files** — Anyone can query the data directly with DuckDB, Python, R, or other tools
- **Pre-computed analytics** — Agency activity, comment trends, cross-agency statistics, and frequent commenter data as JSON files

## Near-Term Goals 🔧

These are active or planned for the next few months:

- **Enhanced docket filtering** — Expand UI for exploring dockets, documents, and comments by agency, date range, and keywords
- **Comment text analysis** — Surface patterns in public comments: sentiment analysis, common themes, and form letter detection
- **Docket timelines** — Visualize the lifecycle of a rulemaking: proposed rule → comment period → final rule
- **Campaign detection** — Identify coordinated commenting campaigns and mass-mailed form letters
- **Organization identification** — Link comments to known organizations and advocacy groups
- **Data freshness automation** — Automate ETL runs so data stays up-to-date (currently periodic manual runs)
- **Threaded comments view** — Improved comment browsing with threaded conversation display
- **More notebooks** — Documented analysis examples for researchers and journalists

## Long-Term Vision 🔭

- **Accessible rulemaking analytics** — Make it easy for anyone (not just data scientists) to understand what's happening in federal regulation
- **Cross-agency insights** — Enable comparisons across agencies, administrations, and time periods
- **API access** — Provide a lightweight API for programmatic access to the data
- **Embeddings and semantic search** — Use vector embeddings to find similar comments, related dockets, and thematic clusters
- **Community contributions** — Build a library of community-contributed analyses, dashboards, and tools on top of the open dataset
- **Education** — Help people understand how federal rulemaking works and why public participation matters

## How to Contribute

Want to help move the roadmap forward? Check out [[Getting Started]] or drop by the [#spicy-regs Slack channel](https://civictechdc.slack.com/archives/C09H576E6LU).

Priorities are flexible — we welcome contributors who bring their own ideas and interests. If something on this list excites you (or if you see a gap), let us know!
