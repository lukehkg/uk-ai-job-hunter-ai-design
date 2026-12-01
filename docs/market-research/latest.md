# Market research - 2026-12-01

Model: `nvidia/nemotron-3.5-lightning:free` (chain: free-first, paid fallback) · systems analysed: 10

## Similar systems

| System | Stars | What it does | How ours differs |
|--------|------|--------------|------------------|
| rishilahoti/ashby-job-scraper | 72 | Pulls 70,000+ open jobs from 2,000+ companies via Ashby career pages. | Our RAG-augmented trust scoring provides per-listing authenticity verification with citable evidence, not just aggregation. |
| adgramigna/job-board-scraper | 47 | Scrapes job listings from Greenhouse, Lever, Ashby, and Rippling job boards. | We deduplicate, score for scam/ghost/spam risk, and deliver trust badges via retrieval-augmented verification. |
| PhantomInsights/mexican-jobs-2018 | 30 | EDA scripts and bots for job listing analysis from official sources. | Our system operates as a daily verified pipeline with RAG-backed verdicts and user-facing trust scores. |
| MDVR9980/Employment-Scam-Detection | 25 | NLP and ML fraud detection for job postings with advanced text preprocessing. | We combine RAG retrieval with a three-tier student-teacher pipeline for continuous improvement at near-zero cost. |
| Schlaflied/job-autopilot | 13 | AI-powered job application automation with GPT-4o, LinkedIn auto-connect, resume optimization. | Focus is on verified trust signals for job seekers, not application automation; privacy-first by design. |
| hiteshjha24/Fake-internship-and-Scam-job-detection | 7 | Detection of fake internships and scam job listings. | Our RAG system cites explicit evidence for each score, lacking in pure detection-only tools. |
| zoro24515-png/saudi-jobs | 0 | Saudi jobs aggregator with live updates from trusted sources. | We target the UK job market with GDPR-compliant, RAG-verified trust scoring across all job types. |
| Xounder/JobFindr-app | 0 | Self-learning codebase project exploring intelligent multi-agent job search. | Our three-tier learning loop (student replaces teacher for cost near zero) is a structured, cost-aware pipeline. |
| MBrilla/FreeNest | 0 | Aggregates 50+ trusted freelance platforms, job boards, and marketplaces into one searchable hub. | We add per-listing trust scoring with auditable evidence, extending beyond freelance-only aggregation. |
| abdellahseid/CodeSlot | 0 | Aggregates verified remote front-end developer jobs from trusted global sources. | Our system covers all job categories with RAG trust scoring and UK-market tailoring. |

## What they do better

- Multi-source scraping at scale: Successfully pulls 70,000+ jobs from 2,000+ companies, proving the feasibility of high-volume daily feeds essential for our 2,000–3,000 listings/day pipeline.  
- NLP/ML for scam/fraud detection: Validated techniques for identifying illegitimate postings, directly adaptable to our trust scoring risk flags.  
- Aggregation into unified search hubs: Demonstrates user value in consolidating diverse job sources into one accessible platform, informing our coverage strategy.  
- Open-source EDA and analysis scripts: Enables rapid feature engineering and risk factor exploration on job listing text, accelerating model development.  
- Self-learning codebase patterns: Illustrates how to structure code for continuous improvement without proprietary lock-in, aligning with our cost-near-zero goals.  

## Feature ideas for us

1. **RAG-powered trust badges with explicit evidence citations** – Directly fulfills the core user need for auditable job legitimacy signals; grounded in our system’s RAG concept, providing confidence beyond simple scraping.  
2. **Cost-efficient student model to label the daily 2k–3k job feed** – Keeps serving costs near zero while maintaining accuracy; critical for scaling the daily processing pipeline without escalating model expenses.  
3. **GDPR-compliant privacy scrubbing before any data storage** – Essential for UK/EU user trust and legal compliance; ensures no personal contact information ever enters the raw system, building seeker confidence.  
4. **Aggregation of UK-dominant job boards (Indeed UK, Reed, LinkedIn UK) alongside existing sources** – Broadens coverage to where UK seekers actually search, increasing relevant job supply and platform utility.  
5. **Dynamic risk stratification (scam/ghost/spam badges) with brief explanations** – Helps users make quick, informed decisions, improving safety and conversion rates on the platform.  

## Lesson for our AI loop

The market scan reveals that while several open-source tools perform scam detection or job aggregation, few combine retrieval-augmented verification with a cost-aware teacher-student pipeline that preserves privacy and scales daily feeds at near-zero marginal cost; our student model must therefore master RAG evidence-citation patterns to maintain accuracy on edge cases without escalating teacher-dependent costs.
