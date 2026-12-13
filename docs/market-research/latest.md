# Market research - 2026-12-13

Model: `nvidia/nemotron-3.5-lightning:free` (chain: free-first, paid fallback) · systems analysed: 10

## Similar systems
| System | Stars | What it does | How ours differs |
|--------|------|--------------|------------------|
| rishilahoti/ashby-job-scraper | 77 | Free job board: 850K+ open jobs from 23,000+ companies, pulled daily from 15 career pages | UK-focused RAG trust scoring with evidence citations; DistilBERT student model keeps serving costs near zero vs. pure scraping |
| adgramigna/job-board-scraper | 48 | Scrapes listings from Greenhouse, Lever, Ashby, and Rippling | Our system adds RAG-verified trust scores and scam/ghost/spam risk flags absent in raw scrapers |
| PhantomInsights/mexican-jobs-2018 | 31 | Utility scripts and bots for EDA on thousands of job listings from official sources | We transform similar analysis into daily verified trust scores with auditable RAG evidence for job seekers |
| MDVR9980/Employment-Scam-Detection | 25 | NLP/ML-based fraud detection for job postings with advanced text preprocessing | Our RAG pattern grounds every verdict in retrieved real-job evidence, not just model-only classification |
| Schlaflied/job-autopilot | 15 | AI-powered job application automation with GPT-4o, LinkedIn auto-connect, resume optimization | We focus on trust verification before application, not automation, protecting users from scams |
| jimmytherat33/linkedin-hunter | 9 | AI-powered job scraping, scam detection, and batch auto-apply via Easy Apply | Our system scores every listing independently of apply flows, with UK-deduced risk patterns and RAG citations |
| hiteshjha24/Fake-internship-and-Scam-job-detection | 7 | Detects fake internship and scam job postings | Extends detection to internships with explicit RAG evidence citations and a 0-100 trust badge format |
| zoro24515-png/saudi-jobs | 0 | Saudi jobs aggregator – live updates from trusted sources | Our UK-focused RAG trust scorer and DistilBERT student model adapt to local market nuances and cost constraints |
| Xounder/JobFindr-app | 0 | Self-learning harness engineering for an intelligent multi-source job platform | Our teacher-student pipeline explicitly decouples verification cost from scale, keeping serving costs near zero |
| MBrilla/FreeNest | 0 | Aggregates 50+ trusted freelance platforms, job boards, and marketplaces into one searchable hub | We provide per-listing trust scores with evidence-backed explanations, not just aggregation |

## What they do better
- **Wide-multi-source scraping at scale** – proven ability to pull from 15+ job boards and freelance platforms, ensuring comprehensive market coverage.  
- **NLP/ML scam detection pipelines** – established methodologies using TF-IDF, text preprocessing, and classification to flag fraudulent postings.  
- **Aggregation from curated/trusted source lists** – filtering low-quality signals by relying on vetted platforms and reputable boards.  
- **Daily freshness pulls (2K–3K listings/day)** – keeping job data timely, which is critical for dynamic markets and reducing ghost/stale listings.  
- **User-facing trust badges/explanations** – precedent for visual, interpretable risk signaling that users can act on immediately.

## Feature ideas for us (ranked by impact for UK job seekers)
1. **Evidence-backed trust badge with RAG citations** – directly answers the seeker’s core question “Is this job real?” with auditable proof, differentiating from vague “safe/risk” tags.  
2. **Daily deduplicated feed with real-time scam/ghost spam flags** – UK jobs move fast; freshness prevents stale scams from circulating, and dedup ensures each listing is counted once.  
3. **DistilBERT student model for zero-cost daily scoring at 2K–3K volume** – sustains the platform’s economics by replacing expensive teacher LLM calls while maintaining scoring accuracy on new listings.  
4. **Similarity-based dedup + ghost‑job detection** – uses the same RAG retrieval mechanism to identify and filter repeated or fraudulent posts, improving signal‑to‑noise ratio.  
5. **Sector-specific risk patterns (e.g., remote-work, graduate, freelance)** – tailors trust signals to the distinct scam vectors UK seekers face in popular role categories, increasing relevance and trust.

## Lesson for our AI loop
The market scan shows that many open‑source tools detect scams but lack evidence‑grounded RAG citations and cost‑efficient daily production pipelines; our teacher‑student loop must prioritize retrieval quality over model complexity, ensuring the DistilBERT student retains trust‑scoring accuracy on the daily churn of new UK listings without increasing serving costs.
