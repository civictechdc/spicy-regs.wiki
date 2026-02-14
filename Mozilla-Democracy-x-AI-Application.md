# Mozilla Foundation — Democracy x AI Cohort Application

**Category 2: Build Institutional Transparency and Accountability**

**Project:** Spicy Regs — Open Intelligence for America's Public Comment System

**Organization:** CivicTechDC

**Requested Amount:** $125,000

**Project Lead:** Eugene Kim

**Deadline:** March 16, 2026

---

## Table of Contents

1. [Project Summary](#project-summary)
2. [The Problem](#the-problem)
3. [Our Solution](#our-solution)
4. [AI as Core Capability](#ai-as-core-capability)
5. [Democratic Impact](#democratic-impact)
6. [Traction & Technical Foundation](#traction--technical-foundation)
7. [Scope of Work & Milestones](#scope-of-work--milestones)
8. [Budget Breakdown](#budget-breakdown)
9. [Team](#team)
10. [Sustainability](#sustainability)

---

## Project Summary

**24.7 million public comments. 178 federal agencies. Zero tools for the public to explore them.**

Every year, millions of Americans submit comments on proposed regulations — on clean air standards, drug safety, financial protections, immigration rules. This is the public's most direct channel to shape federal policy. But once submitted, those comments enter a black box. There is no way for citizens to see patterns across millions of comments, detect coordinated astroturfing campaigns, or verify whether agencies actually considered public input before finalizing rules.

Spicy Regs is an open platform that makes the entire regulations.gov public comment record — 24.7 million comments across 346,000 dockets and 2 million documents — explorable, analyzable, and accountable. We've already built a working data pipeline and a live frontend. With Mozilla's support, we will add an AI layer that transforms this raw data into democratic intelligence: detecting coordinated comment campaigns, clustering public sentiment, summarizing thousands of comments into actionable insights, and making agency responsiveness measurable.

This is public data infrastructure that makes government data not just accessible, but *actionable for advocacy and monitoring* — exactly what Category 2 calls for.

---

## The Problem

### The Rulemaking Process Is Democracy's Blind Spot

Federal rulemaking affects more Americans more directly than most legislation. The EPA's emissions standards, the FDA's drug approval pathways, CMS's Medicare reimbursement rates — these aren't abstract policy. They determine whether your community's air is breathable, whether your medication is affordable, whether your hospital stays open.

The public comment process is supposed to be the democratic check on this power. Under the Administrative Procedure Act, agencies *must* solicit and consider public input before finalizing rules. But the system is failing on multiple fronts:

**1. Scale makes participation invisible.**
The Fish & Wildlife Service alone has received 2.5 million comments. The FDA, 1.8 million. CMS, 1.3 million. No human — and no existing tool — can make sense of participation at this scale. Individual voices disappear into the void.

**2. Astroturfing undermines legitimate input.**
Industry groups routinely submit thousands of near-identical comments to manufacture the appearance of grassroots support. Without AI-powered detection, these campaigns are indistinguishable from genuine public sentiment. A 2019 Pew study found that during the FCC's net neutrality rulemaking, millions of comments were submitted using stolen identities. We have no systematic way to identify this pattern across all agencies.

**3. Agency accountability is unverifiable.**
Agencies are legally required to consider public comments before finalizing rules. But "consider" is undefined. There is no systematic way to measure whether an agency engaged with substantive public concerns or dismissed them. Citizens have no tool to check whether their input mattered.

**4. Existing tools serve insiders, not the public.**
Regulations.gov provides basic search. Specialized databases serve lobbyists and law firms who can afford them. There is no open, public-interest tool that gives ordinary citizens, journalists, and advocacy organizations the ability to analyze regulatory participation at scale.

### Who Is Affected

- **Environmental justice communities** who submit comments on pollution permits and can't verify whether the EPA considered their health concerns
- **Patient advocacy groups** who mobilize thousands of comments on drug pricing rules with no way to measure FDA responsiveness
- **Journalists** investigating regulatory capture who need to analyze patterns across millions of records
- **Watchdog organizations** tracking whether agencies comply with their legal obligations under the APA
- **Every American** whose daily life is shaped by regulations they cannot meaningfully influence or monitor

---

## Our Solution

Spicy Regs transforms the public comment record from an opaque archive into a democratic accountability tool through three layers:

### Layer 1: Open Data Infrastructure (Built)

We've already built a complete ETL pipeline that ingests the entire regulations.gov dataset:

- **24.7 million public comments** across 178 federal agencies
- **346,000 dockets** (regulatory proceedings)
- **2 million documents** (proposed rules, final rules, supporting materials)
- **~2GB compressed** in Parquet format on Cloudflare R2
- Built with Python, Polars, and PyArrow for reproducible, efficient processing

This data is stored in an open, columnar format (Parquet) that anyone can download, query, and build on. No API keys. No rate limits. No paywalls.

### Layer 2: In-Browser Exploration (Built)

Our frontend runs DuckDB-WASM directly in the browser, meaning:

- Users query 24.7 million records without any server infrastructure
- No data leaves the user's machine — privacy by architecture
- Sub-second queries on gigabyte-scale datasets
- Zero marginal cost per user — the data sits on Cloudflare's edge network

The live prototype is deployed on Vercel today. Users can explore comments by agency, docket, date range, and keyword — across the entire federal regulatory record.

### Layer 3: AI-Powered Democratic Intelligence (Proposed)

This is where Mozilla's investment transforms the project. We will build an AI layer that answers the questions citizens actually need answered:

1. **Astroturfing Detection** — NLP models that identify coordinated comment campaigns by analyzing textual similarity, submission timing, linguistic fingerprints, and metadata patterns. When 50,000 comments use identical phrasing submitted through the same portal within 48 hours, citizens should know.

2. **Comment Clustering & Summarization** — Transformer-based models that group millions of comments by substantive position, then summarize each cluster into plain-language summaries. Instead of reading 10,000 comments, a journalist or advocate can see: "4,200 comments support the proposed emission limits, 3,100 oppose citing economic costs, 2,700 raise environmental justice concerns."

3. **Agency Responsiveness Scoring** — Comparing the substantive themes in public comments against the agency's "Response to Comments" section in final rules. Did the agency address the concerns raised? Did they change course? This creates a measurable accountability metric.

4. **Anomaly Detection** — Flagging unusual patterns: sudden spikes in submissions, comments from geographic areas unrelated to local regulations, statistical outliers in comment volume vs. rule significance.

All models and training data will be fully open source. All analysis will be reproducible. The AI serves the public — it doesn't replace human judgment, it amplifies human capacity to exercise democratic oversight.

---

## AI as Core Capability

AI isn't an add-on to Spicy Regs — it's the only way to achieve democratic accountability at this scale.

**Why AI is essential:**

- A human reading one comment per minute would need **47 years** to read all 24.7 million comments. NLP models can analyze the entire corpus in hours.
- Astroturfing detection across millions of comments requires computational pattern recognition that is impossible manually. Even well-resourced newsrooms have only analyzed individual rulemakings. We can analyze all of them, systematically.
- Comment clustering at the scale of millions requires embedding models and unsupervised learning. No manual taxonomy can capture the diversity of public input across 178 agencies.
- Agency responsiveness scoring requires semantic comparison between public comments and agency response documents — a task that demands NLP-based document understanding.

**Our AI approach:**

- **Open models first.** We will use and fine-tune open-weight models (e.g., sentence-transformers for embeddings, open LLMs for summarization) rather than proprietary APIs. This ensures reproducibility and keeps costs sustainable.
- **Hybrid AI-human verification.** AI identifies patterns; humans validate findings. We will build workflows where journalists and advocates can review AI-flagged anomalies and contribute ground-truth labels.
- **Transparent methodology.** Every model, prompt, and threshold will be documented and open source. If we flag a comment campaign as potential astroturfing, users can see exactly why.

**This approach directly serves Category 2's vision:** "Public data infrastructure that makes government and corporate data accessible, analyzable, and actionable for advocacy and monitoring" and "Community input systems that translate public voices into actionable insights for policymakers."

---

## Democratic Impact

### Short-Term (During Grant Period)

- **Journalists** will have the first open tool to investigate astroturfing across all federal rulemakings — not just high-profile cases like net neutrality
- **Advocacy organizations** (environmental, health, consumer) will be able to measure agency responsiveness to public input on the rules that affect their communities
- **Congressional oversight staff** will have data-driven evidence of whether agencies are meeting their APA obligations
- **Academic researchers** will have an open dataset and analytical toolkit for studying democratic participation in rulemaking

### Long-Term (Beyond Grant Period)

- **Structural accountability:** If citizens can measure whether agencies consider public input, agencies have incentives to actually consider it. Transparency creates accountability loops.
- **Astroturfing deterrence:** When coordinated campaigns can be detected and exposed, the cost-benefit calculus of astroturfing shifts. Sunlight is the best disinfectant.
- **Model for other democracies:** Many countries have public comment processes. An open-source toolkit for regulatory transparency is a globally replicable model.

### Concrete Example

In 2024, a proposed EPA rule on power plant emissions received over 1 million comments. With current tools, there is no way to know:
- How many were unique vs. form letters
- Whether industry groups orchestrated campaigns
- Whether the EPA's final rule addressed the most common public concerns

With Spicy Regs + AI, a journalist or advocacy group could answer all three questions in an afternoon.

---

## Traction & Technical Foundation

Spicy Regs is not a concept — it's a working system with real data.

| Metric | Status |
|--------|--------|
| Public comments ingested | 24.7 million |
| Federal agencies covered | 178 |
| Dockets tracked | 346,000 |
| Documents indexed | 2 million |
| Dataset size | ~2 GB (compressed Parquet) |
| Git commits | 110+ |
| Contributors | CivicTechDC volunteer community |
| Frontend | Live on Vercel |
| Data pipeline | Production ETL (Python/Polars/PyArrow → Cloudflare R2) |
| In-browser queries | DuckDB-WASM (no server required) |
| Notebooks | Interactive Jupyter via Binder |
| Architecture | Next.js 16 + DuckDB-WASM + Parquet on edge |
| Code | 100% open source (GitHub: civictechdc/spicy-regs) |

**What this means for Mozilla's investment:** You're funding the AI capability layer on top of a proven data platform — not funding us to build infrastructure from scratch. The foundation is solid. The data is real. The pipeline works. We need AI to unlock the democratic accountability use cases that make this data meaningful to citizens.

---

## Scope of Work & Milestones

### Phase 1: Foundation (Months 1–3) — $30,000

**Goal:** Prepare the data and infrastructure for AI analysis.

- [ ] Build text extraction pipeline for comment body content (many comments are PDFs/attachments)
- [ ] Create embeddings for the full comment corpus using open sentence-transformer models
- [ ] Set up vector database infrastructure (e.g., LanceDB, embedded and open source)
- [ ] Develop evaluation framework for AI outputs (precision/recall metrics, human validation workflows)
- [ ] Document data schema and API for downstream researchers

**Deliverable:** Complete embedded comment corpus, queryable via vector similarity search, with evaluation methodology documented.

### Phase 2: Astroturfing Detection (Months 3–6) — $35,000

**Goal:** Build and validate tools that identify coordinated comment campaigns.

- [ ] Develop textual similarity clustering pipeline (identify near-duplicate and template-derived comments)
- [ ] Build temporal analysis module (detect coordinated submission bursts)
- [ ] Create metadata fingerprinting (submission source, timing patterns, geographic anomalies)
- [ ] Validate against known astroturfing cases (FCC net neutrality, EPA emissions, etc.)
- [ ] Build interactive dashboard for exploring detected campaigns
- [ ] Publish methodology paper / blog post

**Deliverable:** Astroturfing detection tool validated against historical cases, with public dashboard and open methodology.

### Phase 3: Comment Intelligence (Months 6–9) — $35,000

**Goal:** Make millions of comments understandable through AI-powered summarization and clustering.

- [ ] Implement topic clustering across comment corpora (per-docket and cross-docket)
- [ ] Build summarization pipeline using open LLMs (generate plain-language summaries of comment clusters)
- [ ] Develop "public sentiment landscape" visualizations for major rulemakings
- [ ] Create agency responsiveness scoring prototype (compare comment themes to final rule response sections)
- [ ] User testing with journalist and advocacy partners

**Deliverable:** Comment clustering and summarization system live for top 100 most-commented rulemakings, with agency responsiveness prototype.

### Phase 4: Public Launch & Community (Months 9–12) — $25,000

**Goal:** Ship the complete platform and build the user community.

- [ ] Integrate all AI capabilities into the main Spicy Regs frontend
- [ ] Build "Rulemaking Report Card" — per-agency accountability dashboard
- [ ] Launch public access with documentation, tutorials, and API
- [ ] Partner outreach: engage 5+ journalism/advocacy organizations as active users
- [ ] Present findings at civic tech conferences (Code for America Summit, NICAR)
- [ ] Publish open-source toolkit and reproducibility guide
- [ ] Write sustainability plan for post-grant operations

**Deliverable:** Fully integrated platform live and publicly accessible, with active user community and sustainability roadmap.

---

## Budget Breakdown

**Total Requested: $125,000** (12-month project)

### Personnel — $80,000

| Role | Allocation | Cost |
|------|-----------|------|
| Project Lead (Eugene Kim) — architecture, ML/NLP development, project management | 50% time, 12 months | $45,000 |
| NLP/ML Engineer (contractor) — model development, evaluation, fine-tuning | 40% time, 9 months | $27,000 |
| Frontend/Data Visualization Developer (contractor) — dashboards, UX | 25% time, 6 months | $8,000 |

### Infrastructure — $20,000

| Item | Cost |
|------|------|
| GPU compute for embedding generation and model training (Lambda, RunPod, or equivalent) | $10,000 |
| Cloudflare R2 storage and bandwidth (expanded dataset with embeddings) | $3,000 |
| Vector database hosting (production) | $3,000 |
| Vercel hosting (pro tier for production traffic) | $2,000 |
| Domain, monitoring, CI/CD tooling | $2,000 |

### Community & Outreach — $15,000

| Item | Cost |
|------|------|
| CivicTechDC hackathon events (3x, including food/venue) | $4,500 |
| Conference travel and registration (Code for America Summit, NICAR, etc.) | $5,000 |
| Documentation, tutorials, and user guides | $2,500 |
| User research sessions with journalists and advocacy orgs | $3,000 |

### Contingency — $10,000

Buffer for unexpected compute costs, additional contractor support, or scope adjustments.

---

## Team

### Eugene Kim — Project Lead
- Software engineer and civic technologist based in Washington, DC
- Created and leads Spicy Regs at CivicTechDC
- Built the complete ETL pipeline and frontend architecture
- Experience with large-scale data systems, NLP, and open-source development

### CivicTechDC — Host Organization
- Established volunteer civic technology community in Washington, DC
- Regular meetups bringing together technologists, government staff, and advocates
- Track record of open-source civic technology projects
- Provides community infrastructure, meeting space, and volunteer network

### Advisory & Contributor Network
- Rotating volunteers from CivicTechDC contribute code, research, and domain expertise
- Connections to regulatory policy experts, government transparency advocates, and data journalists in the DC ecosystem

---

## Sustainability

Spicy Regs is designed to be structurally sustainable beyond grant funding:

1. **Near-zero marginal cost architecture.** DuckDB-WASM runs in the browser. Parquet files sit on Cloudflare's edge CDN. There is no server to scale or pay for per-user. The primary ongoing cost is data pipeline maintenance and storage (~$3,000/year).

2. **Open source community.** CivicTechDC provides an ongoing contributor community. The project is structured for modular contributions — volunteers can add agency-specific analyses, new visualizations, or improved models without touching core infrastructure.

3. **Complementary grant funding.** We are exploring NSF POSE (Pathways to Enable Open-Source Ecosystems) for longer-term institutional support, and MOSS (Mozilla Open Source Support) Track II for ongoing maintenance funding.

4. **Institutional partnerships.** Once the AI layer is operational, we will pursue partnerships with journalism organizations (ProPublica, The Markup), academic institutions (Georgetown, GW), and advocacy groups who can integrate Spicy Regs into their workflows and contribute to ongoing development.

5. **No vendor lock-in.** Every component is open source or uses commodity cloud services. The entire platform can be replicated by anyone with the open-source code and public data.

---

## Why Mozilla, Why Now

The U.S. regulatory system is under unprecedented stress. Agencies are being restructured, rulemaking processes are accelerating, and public trust in institutions is at historic lows. At the same time, AI capabilities have reached the point where analyzing millions of documents is feasible with open models at reasonable cost.

This is a narrow window. The data exists. The technology is ready. The need is urgent. What's missing is the investment to connect them.

Mozilla's Democracy x AI Cohort is the ideal home for this work because:

- **You understand that AI must serve democratic values, not just efficiency.** Our AI doesn't automate government — it empowers citizens to hold government accountable.
- **You value open source as infrastructure, not just ideology.** Every model, dataset, and tool we build will be fully open.
- **You invest in working technology, not white papers.** Spicy Regs is live. The data pipeline runs. We're asking you to fund the capability that makes the data *matter*.

24.7 million Americans submitted public comments because they believed their voice could shape policy. Spicy Regs is how we find out if they were right.

---

## Links

- **Live Platform:** [Deployed on Vercel] <!-- Add production URL when available -->
- **GitHub:** https://github.com/civictechdc/spicy-regs
- **Interactive Notebooks:** https://mybinder.org/v2/gh/civictechdc/spicy-regs/HEAD?urlpath=%2Fdoc%2Ftree%2Fnotebooks%2FREADME.md
- **CivicTechDC Slack:** https://civictechdc.slack.com/archives/C09H576E6LU
- **Mozilla Application Page:** https://www.mozillafoundation.org/en/what-we-do/grantmaking/incubator/democracy-ai-cohort/

---

*Application prepared February 2026. Contact: Eugene Kim via CivicTechDC.*
