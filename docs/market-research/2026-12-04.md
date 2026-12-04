# Market research - 2026-12-04

Model: `nvidia/nemotron-3.5-lightning:free` (chain: free-first, paid fallback) · systems analysed: 10

## Similar systems
| System | Stars | What it does | How ours differs |
|--------|------|--------------|------------------|
| rishilahoti/ashby-job-scraper | 74 | Free job board pulling 70,000+ open jobs from 2,000+ companies via career pages | Our system validates authenticity via RAG-sourced evidence and awards a 0–100 trust badge with citable risk flags, whereas this scraper focuses on collection without verification. |
| adgramigna/job-board-scraper | 47 | Scrapes listings from Greenhouse, Lever, Ashby, and Rippling job boards | Our system adds RAG-augmented verification and structured verdicts, separating it from raw aggregation without trust scoring. |
| PhantomInsights/mexican-jobs-2018 | 30 | Reddit bots, web scraper, and EDA scripts for job listings from the official source | Our system operates as a privacy-first, evidence-grounded trust-scoring pipeline with a three-tier learning loop, unlike raw data extraction tools. |
| MDVR9980/Employment-Scam-Detection | 25 | Detects fraudulent job postings using NLP and ML with text preprocessing and TF-IDF features | Our system distinguishes ghost/spam/scam risk via RAG-grounded AI verdicts and explicit citations, offering auditable badges rather than classification-only flags. |
| Schlaflied/job-autopilot | 14 | AI-powered job application automation with GPT-4o, LinkedIn auto-connect, resume optimization, and cold email | Our system focuses on trust verification and scam prevention for job seekers, not application automation, and employs privacy-first, evidence-grounded scoring. |
| hiteshjha24/Fake-internship-and-Scam-job-detection | 7 | Project focused on detecting fake internships and scam jobs | Our system provides a structured 0–100 trust score with RAG-cited evidence and risk flags, complementing standalone detection with a user-facing badge and continuous learning pipeline. |
| zoro24515-png/saudi-jobs | 0 | Saudi jobs aggregator with live updates from trusted sources | Our system is UK-focused, employs RAG-verification with evidence citations, and adds a trust badge with scam/ghost/spam risk classification, beyond simple aggregation. |
| Xounder/JobFindr-app | 0 | Experimental self-learning codebase; intelligent multi-agent harness engineering project | Our system implements a defined three-tier teacher-student AI loop for label quality, whereas this is an experimental harness without a described verification pipeline. |
| MBrilla/FreeNest | 0 | Aggregates 50+ trusted freelance platforms, job boards, and marketplaces into one searchable hub | Our system differentiates by RAG-augmented trust scoring with citable evidence and a privacy-first, three-tier learning architecture, rather than simple aggregation. |
| abdellahseid/CodeSlot | 0 | Aggregates verified remote front-end developer jobs from trusted global sources | Our system extends verification to all job types with a generalized RAG trust scorer, UK job focus, and a student model for zero-cost serving, unlike source-specific aggregation. |

## What they do better
- Multi-platform board scraping and deduplication – proven coverage across major job boards (Greenhouse, Lever, Ashby, Rippling) ensures comprehensive source reach.
- NLP/text preprocessing for scam detection – established techniques for featurizing job descriptions to identify fraud indicators, valuable for feature engineering.
- AI-driven resume/application optimization – demonstrates usable GPT-4o patterns that could augment candidate support features on our platform.
- Real-time live aggregation with trusted-source filtering – models the importance of freshness and source credibility signaling for up-to-date listings.
- Self-improving label pipelines – illustrates iterative model improvement concepts that align with our three-tier teacher-student loop for sustained accuracy.

## Feature ideas for us (ranked by impact for UK job seekers)
1. **RAG-backed trust badges with citable evidence** – directly addresses the core need for verifiable legitimacy signals; highest impact on user trust and decision-making.
2. **Privacy-first contact info scrubbing for GDPR compliance** – UK users prioritize data privacy; essential for legal compliance and building platform credibility.
3. **Integration of UK-specific job boards and national ATS feeds** – ensures relevant, localized coverage of the UK job market alongside global sources.
4. **Tiered risk flags (scam/ghost/spam) with plain-English explanations** – helps users quickly assess risk without technical depth, improving usability and adoption.
5. **Student model (DistilBERT) integration for zero-cost labeling** – sustains the near-zero serving cost model, indirectly supporting long-term platform sustainability.

## Lesson for our AI loop
The market scan reveals that standalone scam-detection models often lack evidence grounding and user-transparent reasoning; our teacher-student pipeline should ensure teacher labels are always RAG-cited, and the student model should prioritize learning from low-evidence, high-uncertainty cases to build robust, evidence-aware verification.
