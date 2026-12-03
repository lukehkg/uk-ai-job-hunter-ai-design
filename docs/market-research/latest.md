# Market research - 2026-12-03

Model: `nvidia/nemotron-3.5-lightning:free` (chain: free-first, paid fallback) · systems analysed: 10

## Similar systems
| System | Stars | What it does | How ours differs |
|--------|-------|--------------|------------------|
| rishilahoti/ashby-job-scraper | 73 | Free job board that pulls 70,000+ open jobs from 2,000+ companies straight from their own career pages on Ashb | Our system augments aggregation with RAG‑verified trust scores (0‑100), scam/ghost/spam risk flags, and a three‑tier student‑teacher cost‑optimization loop, unlike bare job pulling. |
| adgramigna/job-board-scraper | 47 | Scrapes job listings from popular job boards Greenhouse, Lever, Ashby, and Rippling | Our system verifies authenticity via RAG evidence citation and structured verdicts, rather than providing raw scraped listings. |
| PhantomInsights/mexican-jobs-2018 | 30 | Reddit bots, web scraper and utility scripts used to perform EDA on thousands of job listings from the official | Our system is a production trust‑scoring service with auditable evidence citations, not an EDA or scraper toolkit. |
| MDVR9980/Employment-Scam-Detection | 25 | 🕵️‍♂️ Detect fraudulent job postings using NLP and Machine Learning. Features advanced text preprocessing, TF- | Our system adds RAG‑augmented verification with explicit evidence citations and a three‑tier learning loop for continuous, cost‑controlled improvement. |
| Schlaflied/job-autopilot | 14 | AI-powered job application automation with GPT-4o, LinkedIn auto-connect, resume optimization, and cold email | Our system focuses on trust verification and risk signaling for job seekers, not application automation. |
| hiteshjha24/Fake-internship-and-Scam-job-detection | 7 | *No description provided in source* | Our system broadens risk scoring to ghost/spam categories beyond fake internships, with RAG‑backed confidence scores and UK job focus. |
| zoro24515-png/saudi-jobs | 0 | Saudi jobs aggregator - live updates from trusted sources | Our system is UK‑specific with daily dedup and RAG verification, unlike a region‑specific aggregator. |
| Xounder/JobFindr-app | 0 | Experimental Harness Engineering project exploring a self-learning codebase. JobFindr is an intelligent multi- | Our system is a structured, privacy‑first pipeline with RAG and teacher‑student distillation, rather than an experimental harness. |
| MBrilla/FreeNest | 0 | FreeNest aggregates 50+ trusted freelance platforms, job boards, and marketplaces into one searchable hub | Our system provides per‑listing trust badges with auditable evidence, whereas FreeNest aggregates platforms without granular risk scoring. |
| abdellahseid/CodeSlot | 0 | CodeSlot aggregates verified remote front-end developer jobs from trusted global sources. It’s designed to hel* | Our system covers the broader UK job market with comprehensive risk flags, not just remote front‑end dev aggregation. |

## What they do better
- **Specialized NLP/ML scam detection** – Repos like MDVR9980 and hiteshjha24 demonstrate proven text‑preprocessing and feature‑engineering techniques for identifying fraudulent postings, a core capability our RAG scorer can build upon.
- **Multi‑platform job aggregation** – adgramigna and FreeNest show how to pull from diverse sources (Greenhouse, Lever, Rippling, 50+ freelance sites), proving the feasibility of wide‑covering daily feeds similar to our 2,000–3,000‑listing target.
- **Region‑specific trusted‑source aggregation** – zoro24515-png/saudi-jobs illustrates the value of curating updates from trusted origins, informing our approach to UK‑focused source selection and credibility signaling.
- **Large‑scale free job pulling** – rishilahoti/ashby-job-scraper proves that retrieving 70,000+ listings at zero cost is achievable, validating our daily 2k–3k UK feed pipeline without prohibitive infrastructure.
- **Self‑learning codebase patterns** – Xounder/JobFindr‑app exemplifies iterative model‑improvement concepts that can inspire the design and evolution of our teacher‑student distillation loop.

## Feature ideas for us (ranked by impact for UK job seekers)
1. **RAG‑grounded trust badges with citable evidence** – Directly answers “why this score?” and differentiates our platform from simple aggregators; highest impact on user trust and decision‑making.
2. **Three‑tier student‑teacher distillation to keep serving costs near zero** – Core economic advantage; enables daily processing of 2k–3k listings without recurring LLM expenses, aligning with our system’s cost‑near‑zero goal.
3. **Privacy‑preserving deduplication and contact‑info scrubbing** – Critical for UK GDPR compliance and building user trust; ensures no personal emails/phone numbers reside in raw system data.
4. **Daily UK job feed with automated dedup and scam/ghost/spam risk scoring** – Tailors the platform to the target market, unlike global‑focused tools; provides timely, relevant signals when job seekers need them most.
5. **Structured risk flags (scam/ghost/spam) with confidence percentages** – Gives job seekers actionable, nuanced verdicts rather than binary real/fake labels, improving the usability of the trust score.

## Lesson for our AI loop
The market scan reveals that many open‑source tools stop at scraping or basic NLP detection; our teacher‑student pipeline must therefore prioritize RAG‑augmented labeling of low‑confidence listings so the student model learns to reproduce the verifier’s evidence‑grounded verdicts, enabling scalable, cost‑free improvement as volumes grow.
