# Market research - 2026-11-28

Model: `google/gemma-4-31b-it:free` (free tier, $0) · systems analysed: 10

## Similar systems
| System | Stars | What it does | How ours differs |
|---|---|---|---|
| rishilahoti/ashby-job-scraper | 72 | Pulls 70,000+ open jobs from 2,000+ companies via Ashby career pages | Adds RAG trust-scoring and scam/spam risk flags with evidence citations |
| adgramigna/job-board-scraper | 47 | Scrapes listings from Greenhouse, Lever, Ashby, and Rippling job boards | Deduplicates and verifies authenticity per listing, not just extraction |
| PhantomInsights/mexican-jobs-2018 | 30 | Performs EDA on job listings using Reddit bots and web scrapers | Focuses on verified trust scoring rather than raw data analysis |
| MDVR9980/Employment-Scam-Detection | 25 | Detects fraudulent job postings using NLP and ML with text preprocessing | Uses RAG-augmented verification with explicit evidence citations over features alone |
| Schlaflied/job-autopilot | 13 | AI-powered job automation with GPT-4o, LinkedIn connect, resume optimization | Targets job seeker trust verification, not application automation |
| hiteshjha24/Fake-internship-and-Scam-job-detection | 7 | Detects fake internship and scam job listings | Extends detection with RAG evidence, tiered modeling, and UK job feed integration |
| zoro24515-png/saudi-jobs | 0 | Aggregates Saudi jobs with live updates from trusted sources | Operates on UK markets with per-listing scam/ghost/spam risk scoring |
| Xounder/JobFindr-app | 0 | Experimental self-learning harness; intelligent multi‑stage job search codebase | Production-grade AI loop with student model distillation and privacy-first design |
| MBrilla/FreeNest | 0 | Aggregates 50+ trusted freelance platforms and job boards into one hub | Provides auditable trust badges per listing, not just marketplace aggregation |
| abdellahseid/CodeSlot | 0 | Aggregates verified remote front-end developer jobs from global sources | Broadens scope to full UK job market with RAG‑based scam/ghost/spam assessment |

## What they do better
- **Wide‑coverage open‑source scraping**: Systems like ashby-job-scraper and job-board-scraper prove that multi‑board job aggregation at zero license cost is feasible, confirming our daily‑feed pipeline can rely on free data sources.
- **NLP/ML‑based scam detection**: Employment‑Scam‑Detection and hiteshjha24’s work demonstrate practical use of text preprocessing and feature engineering to flag fraudulent postings, offering baseline techniques our RAG scorer can augment with evidence.
- **Student‑model self‑learning harness**: JobFindr‑app’s experimental pipeline mirrors our three‑tier teacher‑student approach, validating that distillation can maintain accuracy while slashing serving costs.
- **Evidence‑linked verification culture**: Across the detected‑scam repos, there is a clear demand for traceable verdicts, aligning with our RAG pattern that requires explicit citations—showing users trust auditable explanations.
- **Privacy‑first aggregation**: FreeNest and CodeSlot emphasize pulling from “trusted sources” and aggregating without exposing raw contact info, reinforcing the importance of our scrub‑before‑store design for GDPR compliance.

## Feature ideas for us (ranked by impact for UK job seekers)
1. **RAG‑powered trust badge with citable evidence** – Directly answers the seeker’s core need: “Why is this job legitimate?” with auditable sources displayed beside every listing.
2. **Privacy‑first auto‑scrubbing of contact details** – Ensures GDPR compliance and prevents email/phone leakage, building user trust from the first click.
3. **Student model auto‑retraining to replace Tier‑2 LLM calls** – Drives serving cost toward near zero while maintaining scoring accuracy, matching our design goal of cost‑free operation.
4. **Multi‑board deduplication with UK‑specific signals** – Reduces listing redundancy across Indeed, Reed, and company career pages, improving relevance and reducing noise for UK seekers.
5. **Dynamic sector/region risk heatmaps** – Visualizes scam prevalence by industry (e.g., tech, healthcare) and location (London vs. Northern England), helping users spot emerging threat patterns.

## Lesson for our AI loop
The market scan confirms that open‑source scam detectors and student‑model pipelines are not just viable but increasingly expected, reinforcing that our RAG‑augmented teacher‑student loop should prioritize evidence citation as the key differentiator to maintain trust while keeping serving costs near zero.
