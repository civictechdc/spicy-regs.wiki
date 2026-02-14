# Understanding Regulations.gov

[Regulations.gov](https://www.regulations.gov) is the U.S. government's official portal for public participation in the federal regulatory process. It's where agencies publish proposed rules, accept public comments, and post supporting documents.

## What It Is

Launched in 2003, regulations.gov is managed by the [eRulemaking Program](https://www.regulations.gov/about) within the General Services Administration (GSA). It serves as a central hub for:

- **Publishing** proposed rules and notices from federal agencies
- **Accepting** public comments during open comment periods
- **Providing access** to dockets, documents, and comments across the federal government

Nearly all federal agencies that engage in rulemaking use regulations.gov to manage public participation.

## How It's Structured

Regulations.gov organizes regulatory data into three layers:

### Dockets

A **docket** is a folder that contains everything related to a single regulatory action. Think of it as the "case file" for a rulemaking proceeding.

- Each docket has a unique ID (e.g., `EPA-HQ-OAR-2021-0317`)
- Dockets are categorized as **Rulemaking** or **Nonrulemaking**
- A docket contains all related documents and comments

### Documents

**Documents** are the individual items within a docket:

- **Proposed Rules** — The NPRM (Notice of Proposed Rulemaking) that kicks off a comment period
- **Rules** — The final rule published after the comment period closes
- **Notices** — Other agency communications (meetings, guidance, extensions, etc.)
- **Supporting Materials** — Regulatory impact analyses, scientific studies, public hearing transcripts, etc.

Each document has its own ID (e.g., `EPA-HQ-OAR-2021-0317-0001`).

### Comments

**Comments** are public submissions in response to a proposed rule or notice. They can be:

- **Text comments** submitted through the website
- **Uploaded documents** (PDFs, letters, research papers)
- **Form letters** submitted by advocacy campaigns (often thousands of near-identical comments)

Each comment is associated with a parent docket and has its own ID.

## How to Navigate It

### Searching

- Go to [regulations.gov](https://www.regulations.gov) and use the search bar
- Filter by **Document Type** (Rule, Proposed Rule, Notice, etc.)
- Filter by **Agency**
- Filter by **Comment Period** (open, closed, all)
- Sort by date, relevance, or number of comments

### Finding Open Comment Periods

- From the homepage, look for "Open for Comment" sections
- Or search and filter for documents with **Open** comment periods
- You can subscribe to email alerts for specific agencies or topics

### Submitting a Comment

1. Find the proposed rule or notice
2. Click "Comment" (available only during the open comment period)
3. Write your comment or upload a document
4. Submit — your comment becomes part of the public record

## Limitations

Regulations.gov is an important tool, but it has real limitations:

| Limitation | Impact |
|-----------|--------|
| **Search is basic** | Hard to find patterns, trends, or related dockets across agencies |
| **No bulk data access** | You can't easily download or analyze all comments for a docket, let alone across dockets |
| **API rate limits** | The [regulations.gov API](https://open.gsa.gov/api/regulationsgov/) exists but is rate-limited (requests per minute) and requires an API key |
| **No analytics** | No way to see comment volume trends, agency activity patterns, or cross-agency comparisons |
| **Comment text not always available** | Many comments are scanned PDFs or images, not machine-readable text |
| **Form letter identification** | No built-in way to detect mass campaigns or form letters |
| **Historical gaps** | Data before ~2005 can be incomplete or missing |

## How Spicy Regs Fills the Gaps

Spicy Regs addresses these limitations by:

- **Making the full dataset available** — ~24.7M comments, ~2M documents, ~346K dockets in fast, queryable Parquet format
- **Enabling bulk analysis** — Query millions of records in seconds using DuckDB (in your browser or locally)
- **Providing analytics** — Pre-computed statistics on agency activity, comment trends, and frequent commenters
- **Supporting research** — Jupyter notebooks and open data for anyone to analyze
- **No rate limits** — Data is on Cloudflare R2 with free egress; query as much as you want
- **Open source** — All code, data pipelines, and analyses are public and reproducible

## Learn More

- [Regulations.gov About Page](https://www.regulations.gov/about)
- [Regulations.gov FAQ](https://www.regulations.gov/faq)
- [Regulations.gov API Documentation](https://open.gsa.gov/api/regulationsgov/)
- [[How Federal Rulemaking Works]] — The process behind what's on regulations.gov
- [[Guide to Reading a Docket]] — How to navigate a specific docket
- [[About Spicy Regs]] — How this project makes the data accessible
