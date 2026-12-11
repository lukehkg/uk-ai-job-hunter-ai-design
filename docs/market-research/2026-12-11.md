# Market research - 2026-12-11

Model: `nvidia/nemotron-3.5-lightning:free` (chain: free-first, paid fallback) · systems analysed: 10

## Similar systems
| System | Stars | What it does | How ours differs |
|---|---|---|---|
| rishilahoti/ashby-job-scraper | 76 | Free job board: 850K+ open jobs from 23,000+ companies, pulled daily from their own career pages on 15 sources | Our system verifies each listing with RAG-backed trust scores and risk flags, rather than pure aggregation; we deduplicate and score scam/ghost/spam risk with evidence citations. |
| adgramigna/job-board-scraper | 47 | Scrapes job listings from popular job boards Greenhouse, Lever, Ashby, and Rippling | We augment scraping with RAG verification and a three-tier student-teacher model for continuous, cost-efficient trust scoring, not just raw listing pull. |
| PhantomInsights/mexican-jobs-2018 | 31 | Reddit bots, web scraper and utility scripts used to perform EDA on thousands of job listings from the official | Our system is daily-updated, privacy-first, and provides per-listing trust badges with auditable evidence, whereas this is an EDA-focused script set from 2018. |
| MDVR9980/Employment-Scam-Detection | 25 | Detects fraudulent job postings using NLP and Machine Learning. Features advanced text preprocessing, TF-... | We use RAG to ground verifier judgments in a retrievable archive of real jobs, with explicit citations, plus a tiered learning loop to keep scoring accuracy high at near-zero serving cost. |
| Schlaflied/job-autopilot | 14 | AI-powered job application automation with GPT-4o, LinkedIn auto-connect, resume optimization, and cold email | Our platform is a trust-verification tool for job seekers, focusing on scam risk scoring and authenticity, not automated application submission. |
| jimmytherat33/linkedin-hunter | 9 | LinkedIn Hunter - AI-powered job scraping, scam detection, and batch auto-apply via Easy Apply. Find jobs fast | We operate across 2,000–3,000 daily UK listings from many sources with a RAG trust scorer that cites evidence, whereas this is LinkedIn-centric with auto-apply focus. |
| hiteshjha24/Fake-internship-and-Scam-job-detection | 7 | (Title implies) Fake-internship-and-Scam-job-detection | Our system covers all job types with a 0–100 trust score, RAG evidence citations, and a privacy-scrubbed, deduplicated daily pipeline for the UK market. |
| zoro24515-png/saudi-jobs | 0 | Saudi jobs aggregator - live updates from trusted sources | We focus on the UK job market with per-listing RAG verification and trust scoring, not regional aggregation without risk flags. |
| Xounder/JobFindr-app | 0 | Experimental Harness Engineering project exploring a self-learning codebase. JobFindr is an intelligent multi-... | Our system has a documented three-tier student-teacher model for cost-efficient continuous improvement, with RAG-augmented verification and evidence-backed badges. |
| MBrilla/FreeNest | 0 | FreeNest aggregates 50+ trusted freelance platforms, job boards, and marketplaces into one searchable hub | We provide per-listing trust scores with RAG evidence, scam/ghost/spam risk flags, and a student-teacher pipeline for ongoing verification accuracy. |

## What they do better
- **Large-scale multi-source scraping** (ashby-job-scraper, job-board-scraper) demonstrates robust techniques for pulling from diverse ATS and career pages without duplicating effort.  
- **NLP/ML scam-detection pipelines** (Employment-Scam-Detection, hiteshjha24) show effective text-preprocessing and classification methods for identifying fraudulent postings.  
- **Evidence-grounded verification mindset** (Employment-Scam-Detection) reinforces the value of grounding AI decisions in retrievable text features, aligning with our RAG design.  
- **Self-learning codebase patterns** (JobFindr-app) illustrate how a harness architecture can support continuous model iteration without restarting from scratch.  
- **Aggregation from many trusted platforms** (FreeNest) proves the demand for a unified hub that consolidates signals from 50+ sources—our per-listing scoring builds on this need.

## Feature ideas for us (ranked by impact for UK job seekers)
1. **UK‑focused RAG archive** – Build a curated, verified repository of real UK jobs so retrieved context is geographically and sector‑relevant, directly improving trust‑score precision.  
2. **Emerging‑scam trend detection** – Use the tiered model pipeline to flag new scam patterns in real time, surfacing dynamic risk warnings beyond static badges.  
3. **User‑feedback retraining loop** – Allow job seekers to flag mis‑scored listings, feeding labeled corrections back into the student (DistilBERT) model to continuously close accuracy gaps.  
4. **Salary‑band transparency** – Integrate aggregated salary data from trusted sources alongside trust scores, helping users compare offers value‑for‑money, not just legitimacy.  
5. **Privacy‑preserving apply flow** – Enable “apply via proxy” messaging that keeps contact info hidden until genuine interest, reinforcing the system’s privacy‑first promise and reducing spam risk.

## Lesson for our AI loop
The market scan shows that successful scam‑detection systems pair NLP models with explicit evidence and user‑feedback loops; our teacher‑student pipeline should train DistilBERT on the structured RAG verdicts (risk flags + citations) rather than raw labels, ensuring the student model preserves the audit trail that makes trust scores credible and keeps serving costs near zero.
