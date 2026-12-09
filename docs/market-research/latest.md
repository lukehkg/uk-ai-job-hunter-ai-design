# Market research - 2026-12-09

Model: `nvidia/nemotron-3.5-lightning:free` (chain: free-first, paid fallback) · systems analysed: 10

## Similar systems
| System | Stars | What it does | How ours differs |
|--------|-------|--------------|------------------|
| rishilahoti/ashby-job-scraper | 76 | Free job board: 850K+ open jobs from 23,000+ companies, pulled daily from their own career pages on 15 sources | No RAG trust scoring or AI verification; focuses on extraction only |
| adgramigna/job-board-scraper | 47 | Scrapes job listings from Greenhouse, Lever, Ashby, and Rippling | No built-in trust scores or RAG evidence; our system adds RAG-augmented verification |
| PhantomInsights/mexican-jobs-2018 | 31 | Reddit bots, web scraper and utility scripts for EDA on thousands of job listings from the official source | Analysis-focused; lacks automated trust badges, RAG citations, or student-teacher labeling |
| MDVR9980/Employment-Scam-Detection | 25 | Detects fraudulent job postings using NLP and Machine Learning; features advanced text preprocessing, TF-IDF... | Specialized scam detection but no RAG evidence grounding or continuous student-teacher cost loop |
| Schlaflied/job-autopilot | 14 | AI-powered job application automation with GPT-4o, LinkedIn auto-connect, resume optimization, and cold email | Focuses on post-verification application, not pre-application trust badges with RAG evidence |
| jimmytherat33/linkedin-hunter | 9 | AI-powered job scraping, scam detection, and batch auto-apply via Easy Apply | Combines scraping+apply; our system separates trust verification with citable RAG answers |
| hiteshjha24/Fake-internship-and-Scam-job-detection | 7 | Detection of fake internships and scam job listings | Similar goal but no RAG retrieval or distilled student model for cost-efficient scaling |
| zoro24515-png/saudi-jobs | 0 | Saudi jobs aggregator - live updates from trusted sources | Region-specific (Saudi); no RAG trust scoring or UK-focused student-teacher economics |
| Xounder/JobFindr-app | 0 | Experimental harness exploring a self-learning codebase; intelligent multi-... | Research prototype; no production RAG trust pipeline or three-tier labeling economics |
| MBrilla/FreeNest | 0 | Aggregates 50+ trusted freelance platforms, job boards, and marketplaces into one searchable hub | Aggregation only; no AI trust scoring, RAG verification, or student model cost optimization |

## What they do better
- Multi-board scraping from major platforms (Greenhouse, Lever, Ashby, Rippling) provides broad job market coverage.  
- Proven NLP scam-detection pipelines (using TF-IDF, text preprocessing) offer baseline models for identifying fraudulent postings.  
- Aggregation of 50+ freelance and job platforms (FreeNest) demonstrates strong user demand for consolidated search.  
- Batch Easy-Apply and auto-apply features (linkedin-hunter, job-autopilot) improve user engagement and conversion rates.  
- Structured EDA and data exploration scripts enable market trend analysis and informed feature engineering.

## Feature ideas for us (ranked by impact for UK job seekers)
1. **RAG-grounded trust badges** with citable evidence displayed on every job card, giving seekers immediate, auditable confidence signals.  
2. **DistilBERT student model integration** for zero-cost daily scoring across all listings, keeping serving costs near zero while maintaining coverage.  
3. **UK-market scam pattern library** built from accumulated verified British jobs, improving regional accuracy and reducing false positives.  
4. **Confidence-tiered job cards** (green/amber/red) with one-click risk explanations, clarifying score rationale at a glance.  
5. **Connectors for UK ATS feeds** (Greenhouse, Lever, Ashby variants) to expand local listing breadth while preserving the RAG verification pipeline.

## Lesson for our AI loop
The teacher-student pipeline must ensure the student only promotes itself when it matches or exceeds Tier‑2 accuracy on held-out verified jobs, preventing drift and maintaining trust score reliability without escalating costs—unlike many GitHub projects that lack a continuous, cost‑aware feedback loop.
