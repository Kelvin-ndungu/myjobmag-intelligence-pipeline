# MyJobMag Intelligence Pipeline
### Kenyan Job Market Intelligence — Web Scraping, Prospecting, and Semantic Analysis (2016–2026)

**Type:** Web scraping · Labour market intelligence · AI analysis  
**Domain:** B2B prospecting · AI curriculum development · Labour market intelligence  
**Geography:** Kenya  
**Stack:** Python · BeautifulSoup · aiohttp · pandas · tiktoken · Jina Embeddings v5 · LanceDB · Gradio  
**Scale:** 231,919 job listings · 9,317 companies · 11,153 unique contact emails · 99.3M tokens

---

## Background

The work that led to this project was a different system altogether. The earlier pipeline used Google My Business as its data source: programmatically pull a list of businesses in Nairobi, then deploy an AI agent to visit each company's website, process the content, and extract contact information — phone numbers and emails — to populate a prospecting database. The system worked technically. The data it produced did not work commercially.

The problem was that Google My Business lists a business the moment someone creates a profile — it does not verify whether that business is still operational, whether it has revenue, or whether it has the capacity to engage with a new vendor. The result was a database full of companies that existed in name only, with no way to distinguish a dormant entity from a growing organisation.

The reorientation came from a simple observation: **companies that are actively hiring are provably operational.** More specifically, companies that are increasing their hiring volume over time are growing — and companies posting sales and business development roles are expanding their commercial operations. A job posting is not just a recruitment notice. It is a public declaration of organisational intent: *we have budget, we have a plan, we are building something.*

MyJobMag, one of Kenya's largest job boards, carries a ten-year archive of this signal. This project was built to harvest it.

---

## Objective 1 — Kenyan Job Market Corpus Collection

| | |
|---|---|
| **Goal** | Build a structured, searchable corpus of Kenyan job descriptions spanning ten years — one that captures what employers actually ask for from specific roles, across every major industry and seniority level. This corpus is the foundation for both Objective 2 (B2B prospecting) and Objective 3 (semantic analysis for curriculum development). |
| **What Was Achieved** | **231,919 job listings** collected from MyJobMag Kenya, covering 2016 through April 2026. The dataset includes: 9,317 unique companies with enriched firmographic profiles (industry, company type, website, phone, founding year), full job description text, qualification and experience requirements, application method and deadline, and contact emails where published. Token distribution analysis across the full corpus: median job description is 359 tokens, 95th percentile is 1,031 tokens — meaning virtually every description fits inside a standard LLM (Large Language Model) context window. Total corpus size: 99.3 million tokens. |
| **How I Did It** | The scraper ran in four phases across MyJobMag's archive, covering roughly a thousand listing pages per phase, and collected both listing stubs and full detail pages. A separate enricher then visited 7,405 company profile pages using an asynchronous (concurrent) approach — running 50 requests simultaneously with randomised delays — completing the full enrichment in 7.7 minutes with a 99.8% success rate. One non-trivial engineering problem was year attribution: MyJobMag omits the year from current-year listings (a posting from April 2026 simply reads "08 April"). The solution was to use page number as a time proxy — because the site lists newest jobs first, higher page numbers correspond to older postings. A page-to-year mapping was derived from listings that did carry explicit years, allowing every listing in the dataset to receive a reliable `year_posted` value. |
| **Tools Used** | Python · BeautifulSoup · aiohttp · pandas · tiktoken (for token distribution analysis) |
| **Way Forward** | The corpus is the foundation for both Objective 2 and Objective 3. The role classification system currently covers nine Data and AI role families and can be extended to any role type using the same keyword augmentation and fuzzy matching pipeline already in place. |

---

## Objective 2 — B2B Prospecting

| | |
|---|---|
| **Goal** | Narrow the full corpus of 9,317 companies down to a qualified, contact-rich list of organisations showing clear B2B commercial expansion signals — companies worth approaching for AI training sales. |
| **What Was Achieved** | From the full universe of 9,317 companies in the corpus, the pipeline identified **2,452 companies** actively hiring for B2B-signal roles (roles with titles indicating commercial sales activity — e.g. "B2B Sales Executive", "Business Development Manager", "Sales Pipeline Lead"). These companies signal revenue-generating operations and a growing commercial team, which is the target profile for AI training sales. Of the 2,452: 1,761 have at least one scraped email address, 1,499 have a phone number, and all 2,452 have a verified company website. The full dataset carries **11,153 unique contact emails across 5,416 companies** — the broader pool not yet fully activated. Top industries in the prospect list: ICT/Telecom (453), Banking/Finance (273), Manufacturing/FMCG (243). |
| **How I Did It** | The full job listing dataset was filtered to companies posting sales, marketing, and business development roles — the clearest proxy for commercial expansion. A keyword analysis on job titles identified B2B-specific hiring signals, distinguishing companies building commercial sales teams from those hiring for unrelated purposes. Consulting firms, NGOs, and government entities were excluded: consulting and recruitment agencies tend to post sales-adjacent roles for client delivery rather than internal commercial expansion, which inflates the signal misleadingly. For each remaining company, the pipeline computed: total sales role count across all years, year-by-year hiring trend, B2B role count, sales intensity ratio (sales jobs as a percentage of all jobs), and aggregated contact emails scraped from job listings — addresses the company chose to publish alongside a hiring notice, meaning they are active and associated with a decision-maker. The final list was sorted by most-recently-active hiring, placing companies whose teams are currently engaged at the top. |
| **Tools Used** | Python · pandas · regex (keyword analysis on job titles and email extraction) |
| **Way Forward** | The prospecting layer is complete. The outreach strategy, value proposition, and conversion approach are still being developed. The broader universe of 11,153 contacts across 5,416 companies remains largely unactivated. The immediate next step is designing a sequenced outreach workflow that uses each company's hiring activity as a contextual conversation hook. |

---

## Objective 3 — Semantic Analysis for Curriculum Development

| | |
|---|---|
| **Goal** | Extract contextually rich, role-specific understanding from a large corpus of job descriptions — to inform AI training that is grounded in what employers actually demand, not generic competency frameworks. |
| **What Was Achieved** | A working semantic analysis pipeline covering 12,651 Data and AI job descriptions, classified into nine role families (Data Analyst, Business Analyst, Data Scientist, Data Engineer, Research Officer, Monitoring & Evaluation Officer, Data Manager, Data Officer, Database Administrator). The pipeline produces human-curated document sets that are fed into an AI agent for thematic analysis — generating structured reports on what each role actually demands. This is a prototype: the same workflow can be applied to any role class in the full 231,919-listing corpus. |
| **How I Did It** | Standard keyword methods (TF-IDF — Term Frequency-Inverse Document Frequency, and BM25 — Best Match 25, a ranking algorithm) were considered and deliberately set aside. These methods count word occurrences but strip out meaning — they can tell you the word "Python" appears in 340 listings but not what kind of Python work, in what context, or alongside what other expectations. Instead, every job description was converted into a semantic embedding (a numerical representation that captures the meaning of the text, not just its keywords) using the Jina Embeddings v5 API, and stored in LanceDB (a vector database that also preserves the original structured data alongside the embeddings). A custom curation interface (built in Gradio, a Python UI framework) was then built to make the large corpus navigable by a human researcher in two phases: **Phase 1 — FPS (Farthest Point Sampling):** an algorithm that selects the most diverse possible sample from the full set. If a role class has 1,148 listings, FPS finds the 20 that collectively cover the widest range of variation — junior vs senior, technical vs process-focused, NGO vs bank vs tech company. The researcher reads each description and marks what to keep. **Phase 2 — MMR (Maximal Marginal Relevance):** once the researcher has selected a handful of interesting descriptions, MMR finds a new set that is both relevant to those selections and internally diverse — avoiding redundancy. The curated output (typically 10–30 documents) is then passed to an AI agent that reads them and produces a structured thematic analysis: what employers consistently ask for, what varies across organisations, and what the role actually demands in the Kenyan market. |
| **Tools Used** | Jina Embeddings v5 API · LanceDB · numpy · Gradio · Python · AI agent (thematic analysis) |
| **Way Forward** | The Data and AI role family is the prototype. The same pipeline applies to any role type in the corpus — the classification system that identifies matching descriptions is already in place. Training content is currently being built from the thematic analysis outputs. A secondary application of the same tool is professional self-positioning: a job seeker can run MMR against a target role to get a precise, market-grounded picture of what employers in their context are actually looking for. |

---

*This project is ongoing. The dataset, the enrichment layer, the prospect list, and the semantic analysis pipeline are all actively in use. The most commercially significant outputs — outreach conversion and AI training curriculum — are still ahead.*
