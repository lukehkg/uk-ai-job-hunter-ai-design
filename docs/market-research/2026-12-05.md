# Market research - 2026-12-05

Model: `nvidia/nemotron-3.5-lightning:free` (chain: free-first, paid fallback) · systems analysed: 10

## Similar systems
| system | stars | what it does | how ours differs |
|---|---|---|---|
| rishilahoti/ashby-job-scraper | 75 | Free job board that pulls 70,000+ open jobs from 2,000+ companies via Ashby career pages | Focuses on direct company-page scraping; ours adds RAG trust-scoring and per-listing risk flags |
| adgramigna/job-board-scraper | 47 | Scrapes listings from Greenhouse, Lever, Ashby, and Rippling job boards | Multi-board aggregation; ours integrates verification layer and trust scoring rather than raw scraping |
| PhantomInsights/mexican-jobs-2018 | 30 | Reddit bots, web scraper and EDA scripts for job listings from official sources | EDA-focused analysis; ours provides real-time trust badges and RAG-grounded verdicts |
| MDVR9980/Employment-Scam-Detection | 25 | Detects fraudulent postings using NLP, ML, text preprocessing, TF-IDF features | Specialized scam detection; ours unifies retrieval-augmented verification with a three-tier learning loop |
| Schlaflied/job-autopilot | 14 | AI-powered job application automation with GPT-4o, LinkedIn auto-connect, resume optimization, cold email | Automation-centric; ours is verification- and trust-signaling-first for job seeker safety |
| hiteshjha24/Fake-internship-and-Scam-job-detection | 7 | Detection of fake internships and scam job postings (NLP/ML implied) | Focuses on internship scams; ours covers broader job landscape with tiered confidence handling |
| zoro24515-png/saudi-jobs | 0 | Saudi jobs aggregator with live updates from trusted sources | Region-specific aggregation; ours is UK-focused with privacy-first, evidence-sourced trust scores |
| Xounder/JobFindr-app | 0 | Self-learning codebase exploring intelligent multi-agent harness for job search | Self-learning pipeline; ours explicitly separates teacher-student model training with RAG evidence |
| MBrilla/FreeNest | 0 | Aggregates 50+ trusted freelance platforms, job boards, and marketplaces into searchable hub | Multi-platform aggregation; ours adds per-listing trust scoring and scam risk explanation |
| abdellahseid/CodeSlot | 0 | Aggregates verified remote front-end developer jobs from trusted global sources | Remote-front-end focus; ours provides generalized trust scoring across all job categories with RAG citations |

## What they do better
- Specialized job board scraping (Ashby, Greenhouse, Lever) for comprehensive coverage across platforms  
- NLP-based scam detection using TF-IDF and text preprocessing (Employment-Scam-Detection)  
- Multi-source aggregation into single, searchable hubs (FreeNest, CodeSlot)  
- Automation features like auto-apply, resume optimization, and cold-email workflows (job-autopilot)  
- Region-specific aggregators providing live, trusted updates (saudi-jobs)  

## Feature ideas for us (ranked by impact for UK job seekers)
1. **Integrated RAG trust scoring with live evidence citations** – Ground every trust badge in retrieved real job data; UK seekers increasingly demand transparency and auditable explanations.  
2. **Tiered low-confidence routing mimicking the three-pipeline economics** – Automatically send only uncertain listings to the larger verifier, keeping serving costs near zero while maintaining accuracy on edge cases.  
3. **UK-sector scam pattern library** – Curate region-specific fraud signals (e.g., remote-tech, freelance) to refine the trust scorer’s confidence thresholds and risk flags for the local market.  
4. **Privacy-preserving data pipeline by default** – Scrub all personal contact info at ingestion; align with UK GDPR expectations and reduce legal risk for users.  
5. **Real-time aggregate freshness alerts** – Flag listings that haven’t been re-verified in 24h, helping seekers avoid stale or reposted scams common in fast-moving markets.  

## Lesson for our AI loop
The teacher-student pipeline should prioritize retrieving diverse, real-world job evidence (RAG) over relying on model memory alone, ensuring the student model learns robust, verifiable patterns that generalize across evolving scam tactics while keeping inference costs negligible.
