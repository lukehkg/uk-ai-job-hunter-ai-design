# Market research - 2026-11-30

Model: `nvidia/nemotron-3.5-lightning:free` (chain: free-first, paid fallback) · systems analysed: 10

## Similar systems
| system | stars | what it does | how ours differs |
|---|---|---|---|
| rishilahoti/ashby-job-scraper | 72 | Free job board pulling 70,000+ open jobs from 2,000+ companies via Ashby career pages | Our system validates authenticity via RAG trust scoring and evidence citations, not just aggregation |
| adgramigna/job-board-scraper | 47 | Scrapes job listings from Greenhouse, Lever, Ashby, and Rippling | We supplement scraping with RAG-augmented verification and a 0–100 trust badge grounded in retrieved evidence |
| PhantomInsights/mexican-jobs-2018 | 30 | Reddit bots, web scraper and utility scripts for EDA on thousands of job listings from the official source | Our system transforms raw listings into scored trust signals with explicit AI verdicts and student model automation |
| MDVR9980/Employment-Scam-Detection | 25 | Detects fraudulent job postings using NLP and Machine Learning; features advanced text preprocessing, TF‑IDF | We combine similar ML techniques with RAG context and a three-tier learning loop that promotes a student model only after verified Tier‑2 labels |
| Schlaflied/job-autopilot | 13 | AI-powered job application automation with GPT-4o, LinkedIn auto-connect, resume optimization, and cold email | Our focus is on trust verification and safety for job seekers, not application automation; we provide auditable trust badges rather than automated applying |
| hiteshjha24/Fake-internship-and-Scam-job-detection | 7 | Detection of fake internship and scam job postings | We extend this with RAG evidence citation, daily UK‑focused collection, and a cost‑efficient teacher‑student pipeline for continuous improvement |
| zoro24515-png/saudi-jobs | 0 | Saudi jobs aggregator – live updates from trusted sources | Our system is UK‑focused, offers trust scoring (0‑100) with evidence citations, and protects privacy by scrubbing personal contact info |
| Xounder/JobFindr-app | 0 | Experimental harness engineering project; intelligent multi‑modal codebase for job finding | We provide a production‑ready, privacy‑first trust‑scoring system with RAG verification, unlike an experimental harness |
| MBrilla/FreeNest | 0 | Aggregates 50+ trusted freelance platforms, job boards, and marketplaces into one searchable hub | We differentiate by scoring each listing’s authenticity via RAG and a student model, not just aggregating links |
| abdellahseid/CodeSlot | 0 | Aggregates verified remote front‑end developer jobs from trusted global sources | Our scope covers all job types with a universal trust score, plus RAG evidence and a three‑tier learning pipeline for ongoing accuracy |

## What they do better
- **Large‑scale multi‑board scraping**: Pulling 70,000+ jobs from 2,000+ companies demonstrates the operational need for breadth and format normalization across ATS platforms.
- **Cross‑platform normalization**: Scraping Greenhouse, Lever, Ashby, and Rippling shows the value of unifying disparate job‑posting schemas into a common structure.
- **NLP‑based scam detection**: Use of TF‑IDF and advanced text preprocessing proves that statistical ML methods are effective for identifying fraudulent listings.
- **Single‑hub aggregation**: Consolidating 50+ freelance platforms and job boards into one searchable hub addresses user demand for consolidated discovery.
- **Iterative codebase experimentation**: An experimental harness engineering project signals the importance of iterative, self‑learning pipelines for continuous model improvement.

## Feature ideas for us (ranked by impact for UK job seekers)
1. **RAG‑powered trust badges with citable evidence** – Users see a 0–100 score and explicit reasons grounded in retrieved real‑world listings, building immediate transparency and trust.
2. **Privacy‑first data scrubbing before storage** – Automatically remove emails, phone numbers, and personal identifiers to ensure GDPR compliance and protect user data from the outset.
3. **Three‑teacher‑student model for near‑zero serving cost** – Retrain a DistilBERT student on verified Tier‑2 labels only when confidence gaps appear, keeping operational costs near zero while maintaining accuracy.
4. **Daily deduplication + RAG archive retrieval** – Collapse the 2,000–3,000 daily listings into unique, relevant entries and ground every verdict in the system’s own verified history, reducing spam and improving relevance.
5. **UK‑specific scam‑pattern library** – Curate common local fraud vectors (visa‑fee demands, “work‑from‑home‑only‑pay‑first” schemes) and surface them as targeted risk flags for the UK job market.

## Lesson for our AI loop
The market scan shows that many open‑source tools excel at scraping or isolated detection, but our differentiator is the RAG‑grounded, three‑tier teacher‑student loop that continuously up‑skills a student model on verified labels, ensuring scalability, cost sustainability, and audit‑ready trust scores without relying on expensive proprietary LLMs for every decision.
