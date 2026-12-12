# Market research - 2026-12-12

Model: `nvidia/nemotron-3.5-lightning:free` (chain: free-first, paid fallback) · systems analysed: 10

## Similar systems

| System | Stars | What it does | How ours differs |
|--------|-------|--------------|------------------|
| rishilahoti/ashby-job-scraper | 77 | Free job board: 850K+ open jobs from 23,000+ companies, pulled daily from their own career pages on 15 sources | Our RAG trust scorer adds verification, risk flags, and a 0‑100 trust badge with evidence citations per listing; this repo provides raw daily pulls without authenticity scoring. |
| adgramigna/job-board-scraper | 47 | Scrapes job listings from popular job boards Greenhouse, Lever, Ashby, and Rippling | We deduplicate every listing and generate structured verdicts using a verifier model; this scraper delivers unprocessed feeds without deduplication or trust assessment. |
| PhantomInsights/mexican-jobs-2018 | 31 | Reddit bots, web scraper and utility scripts used to perform EDA on thousands of job listings | Our privacy-first, fail-closed design and RAG evidence citation contrast with EDA scripts that expose no trust signals, user‑facing scores, or privacy safeguards. |
| MDVR9980/Employment-Scam-Detection | 25 | Detects fraudulent job postings using NLP and Machine Learning with advanced text preprocessing | Our RAG verifier grounds each score in retrieved similar‑job evidence; this model uses NLP classification without retrieval‑based explanations or audit trails. |
| Schlaflied/job-autopilot | 14 | AI-powered job application automation with GPT-4o, LinkedIn auto-connect, resume optimization, and cold email | We focus on trust verification for job seekers, not application automation; we prioritize authenticity and auditability over auto‑apply velocity and GPT‑4o integration. |
| jimmytherat33/linkedin-hunter | 9 | AI-powered job scraping, scam detection, and batch auto-apply via Easy Apply | Our system provides a 0‑100 trust badge with explicit evidence citations per listing; this tool blends scraping with auto‑apply, lacking scored trust outputs or RAG grounding. |
| hiteshjha24/Fake-internship-and-Scam-job-detection | 7 | Focuses on detecting fake internships and scam job postings | Our platform scales to 2,000–3,000 daily UK listings with a three‑tier learning loop (cheap label → verifier → student model); this repo targets detection without the cost‑optimized, retrieval‑augmented pipeline. |
| zoro24515-png/saudi-jobs | 0 | Saudi jobs aggregator - live updates from trusted sources | Our UK‑focused RAG trust scorer operates under GDPR and privacy regulations; this aggregator targets KSA and lacks per‑listing risk scoring or evidence‑based verdicts. |
| Xounder/JobFindr-app | 0 | Experimental harness exploring a self‑learning codebase for intelligent job search | Our production three‑tier model (DistilBERT student, teacher LLM, RAG verifier) aims for near‑zero serving cost at scale; this experimental harness lacks the economic pipeline, trust‑badge output, or retrieval augmentation. |
| MBrilla/FreeNest | 0 | Aggregates 50+ trusted freelance platforms, job boards, and marketplaces into one searchable hub | We deduplicate daily UK listings with RAG‑augmented trust scoring; FreeNest provides a search hub without per‑listing authenticity scores, AI‑verifiable evidence, or a learning loop for continuous improvement. |

## What they do better
- **Multi‑source scraping at scale**: ashby-job-scraper demonstrates pulling 850K+ jobs from 15 sources, showing how to build broad coverage across diverse job boards.
- **NLP/ML scam detection**: MDVR9980/Employment-Scam-Detection validates that ML can effectively flag fraudulent postings, a technique our RAG verifier can enhance with retrieval grounding.
- **Cross‑platform aggregation**: FreeNest’s consolidation of 50+ platforms illustrates the value of unifying diverse job sources into one hub for wider discoverability.
- **Self‑learning codebase architecture**: Xounder/JobFindr‑app demonstrates a self‑updating harness, aligning with our need for a sustainable student‑teacher loop that evolves with minimal overhead.
- **Reddit/EDA data processing pipelines**: PhantomInsights/mexican-jobs-2018 provides utility scripts for exploratory analysis, useful for understanding market trends before scaling the verification system.

## Feature ideas for us (ranked by impact for UK job seekers)
1. **RAG‑grounded trust badges with citable evidence** – Users see not just a score but why, built from verified similar jobs, directly addressing uncertainty and fraud fear.
2. **Three‑tier student‑teacher labeling pipeline** – Keeps serving costs near zero as volume grows, ensuring the platform remains free or low‑cost for UK seekers.
3. **GDPR‑compliant, privacy‑scrubbed UK aggregation** – Scrubs contact info, stores only essentials, and respects local data laws, building user trust from day one.
4. **Real‑time ghost/scam/spam flags with plain‑English explanations** – Immediate risk signals help seekers avoid wasted applications and financial harm.
5. **Integration with UK public‑sector & ATS feeds** – Captures civil service, NHS, and corporate roles often missed by commercial boards, widening legitimate options.

## Lesson for our AI loop
The market scan reveals that most competing tools either scrape raw feeds or offer simple scam flags without retrieval‑augmented evidence; our teacher‑student pipeline must therefore train DistilBERT to preserve the RAG citation logic, not just verdicts, so the student model sustains near‑zero cost while maintaining auditable trust scores.
