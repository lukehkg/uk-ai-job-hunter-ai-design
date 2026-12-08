# Market research - 2026-12-08

Model: `nvidia/nemotron-3.5-lightning:free` (chain: free-first, paid fallback) · systems analysed: 10

## Similar systems

| System | Stars | What it does | How ours differs |
|---|---|---|---|
| rishilahoti/ashby-job-scraper | 76 | Free job board: 850K+ open jobs from 23,000+ companies, pulled daily from their own career pages on 15 sources. | Our system adds RAG‑augmented trust scoring with evidence‑cited badges and a three‑tier student‑teacher learning loop for near‑zero serving costs, which this scraper lacks. |
| adgramigna/job-board-scraper | 47 | Scrapes job listings from popular job boards Greenhouse, Lever, Ashby, and Rippling. | We complement listing extraction with RAG‑verified authenticity assessment and privacy‑first data handling, offering structured risk flags absent in raw‑scrape tools. |
| PhantomInsights/mexican-jobs-2018 | 30 | Reddit bots, web scraper and utility scripts for EDA on thousands of job listings. | Our system provides real‑time trust verification with structured risk flags and evidence citations, whereas this EDA focused on historical analysis without per‑listing scoring. |
| MDVR9980/Employment-Scam-Detection | 25 | Detects fraudulent job postings using NLP and Machine Learning with advanced text preprocessing. | We expand scam detection across all job types via a three‑tier pipeline and RAG evidence citation, maintaining continuous improvement with minimal ongoing cost. |
| Schlaflied/job-autopilot | 14 | AI-powered job application automation with GPT‑4o, LinkedIn auto‑connect, resume optimization, and cold email. | Our system is a read‑only verification layer for job seekers, prioritizing trust badges and privacy over application automation. |
| hiteshjha24/Fake-internship-and-Scam-job-detection | 7 | Detection of fake internship and scam job postings. | We generalize the scope to all job listings, use RAG for contextual verdicts, and train a student model to keep serving costs near zero. |
| zoro24515-png/saudi-jobs | 0 | Saudi jobs aggregator - live updates from trusted sources. | Our UK‑focused system employs RAG from a private verified archive and trust badges with citations, not regional aggregation. |
| Xounder/JobFindr-app | 0 | Experimental self‑learning codebase for an intelligent job‑search harness. | We provide a production‑ready RAG trust‑scoring pipeline with a verified three‑tier learning loop, unlike an experimental harness. |
| MBrilla/FreeNest | 0 | FreeNest aggregates 50+ trusted freelance platforms, job boards, and marketplaces into one searchable hub. | We add AI‑driven authenticity verification per listing with a student model for zero‑cost serving, beyond simple aggregation. |
| abdellahseid/CodeSlot | 0 | Aggregates verified remote front‑end developer jobs from trusted global sources. | Our system verifies authenticity for any job role via RAG and includes privacy‑by‑design contact‑info scrubbing, unlike role‑specific aggregators. |

## What they do better

- Daily collection from 15+ corporate career pages ensures fresh, high‑volume job data.  
- Multi‑board scraping covering Greenhouse, Lever, Rippling and other major platforms broadens reach.  
- NLP‑based fraud detection with advanced text preprocessing provides a proven technique for identifying fake postings.  
- AI‑driven application automation including resume optimization and LinkedIn auto‑connect adds direct user value.  
- Experimental self‑learning codebase design demonstrates an adaptive architecture for continuous improvement.  

## Feature ideas for us (ranked by impact for UK job seekers)

1. **RAG‑backed trust badges with citable evidence** – UK seekers see exactly why a listing is scored as it is, reducing uncertainty around fake remote roles and visa scams.  
2. **Three‑tier student‑teacher pipeline covering 100% of listings** – Keeps serving costs near zero while ensuring every job receives a trust score, scaling reliably during peak application seasons.  
3. **UK‑specific scam pattern library embedded in RAG context** – Targets region‑common risks (e.g., fake graduate schemes, contractor mis‑classification) for higher relevance and precision.  
4. **Privacy‑by‑design contact‑info scrubbing before storage** – Guarantees no personal emails or phone numbers leak, complying with UK data protection expectations and building seeker trust.  
5. **Real‑time budget guards on model calls** – Prevents cost overruns during traffic spikes, sustaining the free‑at‑point‑of‑use model for users.  

## Lesson for our AI loop

The market scan reveals that many competing systems excel at collection or automation but lack evidence‑grounded verification; our teacher‑student pipeline must learn to replicate the teacher’s RAG‑citation behavior so the student model preserves trustworthiness at near‑zero cost. Prioritizing contextual evidence over raw text patterns will ensure the student model generalizes reliably across novel job types and emerging scam tactics.
