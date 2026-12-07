# Market research - 2026-12-07

Model: `nvidia/nemotron-3.5-lightning:free` (chain: free-first, paid fallback) · systems analysed: 10

## Similar systems
| system | stars | what it does | how ours differs |
|---|---|---|---|
| rishilahoti/ashby-job-scraper | 76 | Free job board: 850K+ open jobs from 23,000+ companies, pulled daily from their own career pages on 15 sources | Our RAG trust-scorer verifies authenticity with evidence citations, unlike raw aggregation |
| adgramigna/job-board-scraper | 47 | Scrapes job listings from popular job boards Greenhouse, Lever, Ashby, and Rippling | We deduplicate and risk-score every listing; their focus is extraction without verification |
| PhantomInsights/mexican-jobs-2018 | 30 | EDA on job listings using Reddit bots and scripts | Our system provides actionable trust badges with auditable RAG evidence, not just analysis tools |
| MDVR9980/Employment-Scam-Detection | 25 | NLP/ML detection of fraudulent postings with text preprocessing and TF-IDF features | We combine RAG retrieval with a three-tier student-teacher model for continuous improvement |
| Schlaflied/job-autopilot | 14 | AI-powered job application automation with GPT-4o, LinkedIn auto-connect, resume optimization, and cold email | Our trust-scoring prevents scam engagement; theirs automates applications post-verification |
| hiteshjha24/Fake-internship-and-Scam-job-detection | 7 | Detection of fake internships and scam jobs | Our RAG-backed verdicts cite specific retrieved evidence; theirs is a standalone detector |
| zoro24515-png/saudi-jobs | 0 | Saudi jobs aggregator with live updates from trusted sources | We focus on UK daily feed with deduplication and per-listing trust scoring |
| Xounder/JobFindr-app | 0 | Self-learning harness engineering for intelligent multi-stage codebase | Our DistilBERT student replaces costly teacher LLM, keeping serving cost near zero |
| MBrilla/FreeNest | 0 | Aggregates 50+ trusted freelance platforms, job boards, and marketplaces into one searchable hub | We verify each listing’s authenticity with RAG-sourced evidence, not just curation |
| abdellahseid/CodeSlot | 0 | Aggregates verified remote front-end developer jobs from trusted global sources | Our system scores scam/ghost/spam risk with a trust badge; theirs is a curated list |

## What they do better
- Multi-source scraping infrastructure for comprehensive job coverage (adgramigna/job-board-scraper scraping Greenhouse, Lever, Ashby, Rippling)  
- NLP preprocessing pipelines for cleaning and normalizing job descriptions prior to analysis (MDVR9980/Employment-Scam-Detection’s text preprocessing and TF-IDF)  
- Open-source EDA frameworks for iterative model improvement on job data (PhantomInsights/mexican-jobs-2018’s Reddit/bot scripts for analysis)  
- Aggregation of diverse platform types (freelance, boards, marketplaces) into unified hubs (MBrilla/FreeNest and abdellahseid/CodeSlot)  
- Transparent feature sets (e.g., TF-IDF, text features) that can inform evidence extraction for RAG queries (MDVR9980)

## Feature ideas for us
1. Real-time RAG trust badges with citable evidence directly on job cards, giving seekers immediate, auditable confidence.  
2. DistilBERT student model fine-tuned on UK-specific scam patterns, maintaining near-zero serving cost while matching teacher accuracy.  
3. Daily deduplication with trust-score decay for expired or reposted ghost jobs, reducing noise in search results.  
4. Privacy-preserving contact info scrubbing before any model processing, ensuring compliance and building user trust.  
5. Tiered alert workflow: auto-accept high-confidence scores, prompt review for medium, block low-confidence scams, optimizing both safety and usability.

## Lesson for our AI loop
The market scan shows that teacher-student pipelines must ground student labels in retrievable evidence rather than pure prediction confidence, ensuring the DistilBERT student inherits the RAG verifier’s caution on ambiguous listings and maintains trust score reliability as job markets evolve.
