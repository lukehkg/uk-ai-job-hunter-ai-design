# Market research - 2026-12-01

Model: `nvidia/nemotron-3.5-lightning:free` (chain: free-first, paid fallback) · systems analysed: 10

## Similar systems

| system | stars | what it does | how ours differs |
|---|---|---|---|
| rishilahoti/ashby-job-scraper | 72 | Free job board that pulls 70,000+ open jobs from 2,000+ companies straight from their own career pages on Ashb | Our system specializes in UK‑focused daily deduplicated feeds with RAG‑augmented trust scores (0‑100) and evidence‑cited risk flags, targeting job seeker safety rather than raw job-board scraping |
| adgramigna/job-board-scraper | 47 | Scrapes job listings from popular job boards Greenhouse, Lever, Ashby, and Rippling | We complement raw aggregation with a privacy‑first RAG verifier that scores every listing using retrieved evidence, providing auditable trust badges instead of unscraped dumps |
| PhantomInsights/mexican-jobs-2018 | 30 | Reddit bots, web scraper and utility scripts used to perform EDA on thousands of job listings from the officia | Our RAG pattern retrieves similar verified jobs as contextual evidence for trust assessment, transforming EDA insights into per‑listing verdicts with explicit citations |
| MDVR9980/Employment-Scam-Detection | 25 | 🕵️‍♂️ Detect fraudulent job postings using NLP and Machine Learning. Features advanced text preprocessing, TF‑ | We extend NLP‑based scam detection with a three‑tier student‑teacher learning loop and a 0‑100 trust badge that cites specific evidence per listing, tailored for the UK market |
| Schlaflied/job-autopilot | 13 | AI-powered job application automation with GPT‑4o, LinkedIn auto‑connect, resume optimization, and cold email | We prioritize trust verification over application automation, delivering auditable trust scores before users engage, and use a DistilBERT student model to keep serving costs near zero |
| hiteshjha24/Fake-internship-and-Scam-job-detection | 7 | Detection of fake internship and scam job postings | Our RAG‑augmented scorer provides explicit evidence citations for each risk flag, offering explainable risk breakdowns alongside detection, specifically calibrated for UK listings |
| zoro24515-png/saudi-jobs | 0 | Saudi jobs aggregator - live updates from trusted sources | We are UK‑focused, processing a daily 2,000‑3,000 listing feed with deduplication, RAG verification, and trust badges, differing in regional scope and verification depth |
| Xounder/JobFindr-app | 0 | Experimental Harness Engineering project exploring a self‑learning codebase. JobFindr is an intelligent multi‑ | Our platform combines daily collection, deduplication, and a verified trust‑scoring pipeline with a student model that replaces expensive teacher LLMs, keeping serving costs near zero |
| MBrilla/FreeNest | 0 | FreeNest aggregates 50+ trusted freelance platforms, job boards, and marketplaces into one searchable hub. | We go beyond aggregation: each listing undergoes RAG‑augmented verification, deduplication, and receives a trust score with cited evidence, all within a privacy‑first framework |
| abdellahseid/CodeSlot | 0 | CodeSlot aggregates verified remote front‑end developer jobs from trusted global sources. It’s designed to hel | Our system covers all job types (not just remote front‑end), applies daily UK feed processing, and uses a DistilBERT student model to maintain near‑zero serving costs while scoring every listing for scam/ghost/spam risk |

## What they do better

- **Multi‑board scraping efficiency**: adgramigna’s approach of pulling from Greenhouse, Lever, Ashby, and Rippling demonstrates a proven method for comprehensive source coverage, which our system can adapt to broaden UK feed diversity.
- **NLP/ML fraud‑detection methodology**: MDVR9980’s use of TF‑IDF and text preprocessing for scam identification provides a concrete technical foundation that our RAG‑augmented verifier can build upon for improved risk flagging.
- **Aggregation breadth across platforms**: FreeNest and CodeSlot show value in consolidating many trusted sources, offering a model for expanding our own listing diversity while maintaining quality gates.
- **Live‑update mechanisms**: saudi‑jobs’ real‑time updates illustrate the importance of freshness; our daily 2,000‑3,000‑listing feed can adopt similar scheduling to keep scores current.
- **Structured EDA and text preprocessing**: PhantomInsights’ bot‑and‑script ecosystem highlights useful patterns for cleaning and classifying job descriptions, directly applicable to our deduplication and scoring pipelines.

## Feature ideas for us (ranked by impact for UK job seekers)

1. **Real‑time RAG trust badge with citable evidence** – Every listing displays a 0‑100 score and a brief explanation citing similar verified jobs; this directly addresses scam anxiety and gives seekers actionable transparency.
2. **DistilBERT student‑model retraining pipeline** – Continuously update the lightweight model on newly verified labels so serving costs stay near zero while trust‑score accuracy remains aligned with the teacher’s RAG‑augmented verdicts.
3. **Daily deduplicated UK job feed with automated source diversification** – Guarantees a broad, non‑repetitive flow of real roles each morning, maximising placement chances without overwhelming users with duplicates.
4. **Privacy‑first contact‑info scrubbing before display** – Ensures compliance with UK data‑protection norms and builds seeker trust by guaranteeing no personal emails or phone numbers are stored or exposed.
5. **Tiered verification workflow** – Keep a cheap Tier‑1 model for initial triage, route uncertain cases to the RAG‑augmented Tier‑2 verifier, and let the Tier‑3 student auto‑retrain on confirmed labels, balancing cost, speed, and accuracy.

## Lesson for our AI loop

The teacher‑student pipeline should validate the DistilBERT student model’s trust‑score predictions against the RAG‑augmented teacher’s evidence‑cited verdicts across diverse UK job categories before full deployment, ensuring consistent risk assessment without inflating serving costs.
