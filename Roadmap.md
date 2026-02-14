# Roadmap

This page outlines where Spicy Regs is today, where it's headed next, and the longer-term vision.

## Current Status ✅

Spicy Regs has a working end-to-end pipeline:

- **ETL pipeline** — Python scripts that pull raw JSON from the Mirrulations S3 bucket, transform it into optimized Parquet files, and upload to Cloudflare R2
- **Full dataset available** — ~24.7M comments, ~2M documents, ~346K dockets across 178+ agencies
- **Web frontend** — Next.js app with DuckDB-WASM for client-side querying
- **Jupyter notebooks** — Example analyses runnable via Binder
- **Public Parquet files** — Anyone can query the data directly with DuckDB, Python, R, or other tools
- **Pre-computed analytics** — Agency activity, comment trends, cross-agency statistics, and frequent commenter data as JSON files

## Near-Term Goals 🔧

These are active or planned for the next few months:

- **Improved search and filtering** — Better UI for exploring dockets, documents, and comments by agency, date, keyword, and topic
- **Comment text analysis** — Surface patterns in public comments: sentiment, common themes, form letter detection
- **Docket timelines** — Visualize the lifecycle of a rulemaking: proposed rule → comment period → final rule
- **Campaign detection** — Identify coordinated commenting campaigns and mass-mailed form letters
- **Organization identification** — Link comments to known organizations and advocacy groups
- **Data freshness** — Automate ETL runs so data stays up-to-date (currently periodic manual runs)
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
