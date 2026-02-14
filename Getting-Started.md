# Getting Started

Welcome to Spicy Regs! 🌶️ This page will help you get set up and contributing, whether you're a developer, data analyst, policy wonk, writer, or just curious.

## Before You Start

1. **Join the Slack** — [CivicTechDC Slack](https://civictechdc.slack.com), channel: `#spicy-regs`. Introduce yourself!
2. **Read the basics** — Check out [[About Spicy Regs]] to understand what the project does
3. **Browse the repo** — [civictechdc/spicy-regs](https://github.com/civictechdc/spicy-regs) on GitHub

No prior experience with regulations or civic tech is required. We'll help you get up to speed.

## Find Your Lane

Spicy Regs needs many kinds of contributions. Pick what interests you:

### 🖥️ Frontend Development

The web app is built with **Next.js 16** and uses **DuckDB-WASM** for client-side data querying.

**Getting started:**
```bash
git clone https://github.com/civictechdc/spicy-regs.git
cd spicy-regs/frontend
npm install
npm run dev
```

**Good first tasks:**
- Improve search/filter UI
- Build data visualizations
- Fix bugs from the issue tracker
- Improve mobile responsiveness

**Tech you'll use:** TypeScript, React, Next.js, DuckDB-WASM, Tailwind CSS

### 🔧 ETL / Data Engineering

The ETL pipeline is written in **Python** and transforms raw JSON from the Mirrulations S3 bucket into optimized Parquet files.

**Getting started:**
```bash
cd spicy-regs/etl
python -m venv .venv
source .venv/bin/activate
pip install -e .
cp .env.example .env  # Fill in credentials (ask in Slack)
```

**Good first tasks:**
- Run the ETL for a single agency and explore the output
- Improve data quality checks
- Add new computed fields or analytics
- Optimize performance

**Tech you'll use:** Python, PyArrow, Parquet, boto3, Cloudflare R2

### 📊 Data Analysis

Explore the dataset and find interesting stories, patterns, or insights.

**Getting started:**
- Launch the [example notebooks on Binder](https://mybinder.org/v2/gh/civictechdc/spicy-regs/HEAD?urlpath=%2Fdoc%2Ftree%2Fnotebooks%2FREADME.md) (no setup required!)
- Or clone the repo and run notebooks locally with Jupyter

**Good first tasks:**
- Analyze comment patterns for a specific agency or docket
- Identify form letter campaigns
- Visualize trends in regulatory activity over time
- Compare agencies by comment volume, docket types, or activity patterns

**Tech you'll use:** Python, Pandas, DuckDB, Jupyter, matplotlib/plotly

### 📚 Research & Policy

You don't need to write code to make a big impact. If you understand policy, regulations, or government:

**Good first tasks:**
- Identify interesting dockets or regulatory actions to highlight
- Write plain-language explanations of complex rules
- Research how public comments actually influence final rules
- Help categorize or annotate dockets by topic area
- Contribute to wiki documentation

### ✍️ Writing & Documentation

Clear documentation makes the project accessible. Help us explain things:

**Good first tasks:**
- Improve this wiki (you're reading it!)
- Write tutorials or how-to guides
- Create blog posts about findings from the data
- Review and edit existing documentation for clarity

## Development Workflow

1. **Check the issues** on [GitHub Issues](https://github.com/civictechdc/spicy-regs/issues) — look for `good first issue` or `help wanted` labels
2. **Claim an issue** — Comment that you're working on it
3. **Create a branch** — `git checkout -b your-feature-name`
4. **Make your changes** — Commit early and often
5. **Open a pull request** — Describe what you did and why
6. **Get a review** — Someone will review and provide feedback

Don't worry about making mistakes — that's what code review is for!

## Querying the Data Directly

You can explore the full dataset without setting up the project at all. Use DuckDB (or any Parquet-compatible tool):

```sql
-- Install DuckDB: https://duckdb.org/docs/installation
-- Then run:

-- Count comments by agency
SELECT agency_code, COUNT(*) as n
FROM read_parquet('https://pub-5fc11ad134984edf8d9af452dd1849d6.r2.dev/comments_optimized/year=2024/part-0.parquet')
GROUP BY agency_code
ORDER BY n DESC
LIMIT 10;
```

## Getting Help

- **Slack:** Ask in `#spicy-regs` — no question is too basic
- **GitHub Issues:** File a bug or feature request
- **Hack nights:** Come to a CivicTechDC meetup — we'll help you get set up in person
- **Wiki:** Browse these pages for background on rulemaking, the data, and the project

## Useful Links

- **Repo:** [civictechdc/spicy-regs](https://github.com/civictechdc/spicy-regs)
- **Slack:** [#spicy-regs](https://civictechdc.slack.com/archives/C09H576E6LU)
- **Notebooks:** [Binder](https://mybinder.org/v2/gh/civictechdc/spicy-regs/HEAD?urlpath=%2Fdoc%2Ftree%2Fnotebooks%2FREADME.md)
- **Data Pipeline:** [[Data Pipeline Overview]]
- **Rulemaking 101:** [[How Federal Rulemaking Works]]
- **Civic Tech 101:** [[Civic Tech 101]]
