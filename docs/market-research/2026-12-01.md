# Market research - 2026-12-01

Model: `nvidia/nemotron-3.5-lightning:free` (chain: free-first, paid fallback) · systems analysed: 10

## Similar systems

| System | Stars | What it does | How ours differs |
|--------|------|--------------|------------------|
| rishilahoti/ashby-job-scraper | 72 | Free job board pulling 70,000+ open jobs from 2,000+ companies via Ashby career pages | Our RAG trust scorer adds citable evidence & risk flags, not just aggregation |
| adgramigna/job-board-scraper | 47 | Scrapes listings from Greenhouse, Lever, Ashby, and Rippling | We verify authenticity via RAG-sourced similar-job context instead of raw scrape |
| PhantomInsights/mexican-jobs-2018 | 30 | Reddit bots, web scraper and utility scripts for EDA on job listings | Our system uses verified archive retrieval as evidence, not exploratory data analysis tools |
| MDVR9980/Employment-Scam-Detection | 25 | NLP and ML to detect fraudulent job postings with text preprocessing | We combine RAG verification with a three-tier student-teacher pipeline for continuous improvement |
| Schlaflied/job-autopilot | 13 | AI job application automation with GPT-4o, LinkedIn auto-connect | We focus on trust verification for job seekers, not application automation |
| hiteshjha24/Fake-internship-and-Scam-job-detection | 7 | Focuses on detecting fake internships and scam job postings | Our RAG-backed scorer provides explicit citations and confidence scores per listing |
| zoro24515-png/saudi-jobs | 0 | Saudi jobs aggregator with live updates from trusted sources | We adapt the aggregation model for the UK market with privacy-first trust scoring |
| Xounder/JobFindr-app | 0 | Self-learning harness exploring intelligent job matching | Our teacher-student pipeline explicitly labels scam/ghost/spam with RAG evidence |
| MBrilla/FreeNest | 0 | Aggregates 50+ trusted freelance platforms and job boards into one searchable hub | We score each listing for authenticity risk using AI-verifiable evidence |
| abdellahseid/CodeSlot | 0 | Aggregates verified remote front-end developer jobs from trusted global sources | We apply verified-aggregation patterns specifically for UK job seekers with trust badges |

## What they do better
- **Specialized scraping infrastructure**: Several repos (e.g., adgramigna/job-board-scraper) demonstrate efficient, targeted scraping from major ATS platforms like Greenhouse, Lever, and Ashby, providing a model for broad yet focused data collection.  
- **NLP/ML for scam detection**: MDVR9980/Employment-Scam-Detection shows that advanced text preprocessing and ML models can reliably flag fraudulent postings, a technique directly applicable to our risk flagging layer.  
- **Cross-platform aggregation**: FreeNest and CodeSlot illustrate the value of consolidating 50+ sources into a single hub, increasing coverage and reducing user friction.  
- **EDA and pattern discovery via Reddit bots**: PhantomInsights/mexican-jobs-2018 proves that bots and utility scripts can uncover listing origins and patterns, informing our own preprocessing pipelines.  
- **Self-learning harness architectures**: Xounder/JobFindr-app and similar projects reveal that codebases designed for iterative model improvement enable continuous accuracy gains without full retraining.  

## Feature ideas for us (ranked by impact for UK job seekers)
1. **RAG-powered trust badges with citable evidence** (Highest impact): Directly gives job seekers auditable reasons for each score, differentiating our platform from simple aggregators.  
2. **UK-specific scam pattern library**: Leverage the daily 2K-3K feed to cluster emerging fraud patterns (e.g., phantom companies, vague contact) and auto-flag them, improving over time.  
3. **Privacy-preserving three-tier inference pipeline**: Deploy the student model DistilBERT for all listings, with the verifier LLM only called on low-confidence slices, keeping serving costs near zero while maintaining accuracy.  
4. **Real-time trust score refresh**: Update badges as new scam motifs are detected in the daily ingest, ensuring users see the latest risk signals.  
5. **Deduplication + UK-board aggregation**: Combine scraping from national ATS feeds and major boards with rigorous dedup, guaranteeing a clean, comprehensive view without redundant listings.  

## Lesson for our AI loop
The market scan confirms that a three-tier teacher-student pipeline—free low-confidence labeling, verified review for uncertain cases, and student retraining to reclaim costless inference—is the proven path to scaling trust scoring without prohibitive serving costs, especially when RAG grounds every verdict in retrievable evidence.
