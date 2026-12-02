# 2 — Data Flow (how every byte moves through the system)

Five flows, numbered in execution order. Numbers show the measured volumes from the 2026-12-02 refresh.

```mermaid
flowchart TD
    %% ===================== FLOW 1: DAILY COLLECTION (HOT PATH) =====================
    subgraph F1["FLOW 1 — Collection · 02:37 UTC every 2 days · sync-jobs-oct26.yml"]
        direction TB
        S1["Job-board APIs<br/>(commercial feeds)"] -->|"auth keys"| CO
        S2["Open web scraper<br/>(major boards, unnamed)"] -->|"scrape"| CO
        S3["Public ATS feeds<br/>(multiple boards)"] -->|"ATS boards"| CO
        CO["controller.collect()<br/>~260-360 new rows per run"] -->|"exact + vector dedup<br/>cosine ≥ 0.88"| DD["dedup.deduplicate()<br/>10,390 unique"]
        DD -->|"is_uk_location UK filter"| UK["10,390 UK jobs"]
        UK -->|"ghost / spam score"| GATE["quality gate"]
        GATE -->|"deduped_jobs.json (43 MB)"| EXPORT["exports/"]
        GATE -->|"*_latest.jsonl<br/>board-A 9,776 · scraper 225"| EXPORT
        EXPORT -->|"jobs_history.jsonl<br/>git commit 4ffe8b6"| GIT["GitHub main"]
        EXPORT -->|"upload_file"| HFD1[("HF pro-data<br/>11 canonical files")]
    end

    %% ===================== FLOW 2: TRAINING DATA (COLD PATH) =====================
    subgraph F2["FLOW 2 — Training data · finalize + nightly compact"]
        direction TB
        GATE -->|"training_data.py<br/>schema v2.0<br/>PII scrub"| SHARDS["~260-360 rows/collection<br/>data/shards/<date>/<hash>.jsonl"]
        SHARDS -->|"79 shards (through 2026-12-01)"| HFD2[("HF dev-autotrain")]
        HFD2 -->|"compact(): collect shards"| COMP["dedupe by content_hash<br/>~500,000 raw → 185,287 gated"]
        COMP -->|"grouped splits<br/>one job can't span train/test"| SPLITS["train 148,470<br/>val 18,445<br/>test 18,372"]
        SPLITS -->|"pairs + card"| HFD2
        HFD2 -->|"data/train|validation|test.parquet"| HFD2
    end

    %% ===================== FLOW 3: CV SEARCH (HOT PATH, USER-FACING) =====================
    subgraph F3["FLOW 3 — CV search · live, SSE"]
        direction TB
        CV["User resume<br/>PDF/txt upload"] -->|"profile extract"| PROF["keywords, skills,<br/>title, location"]
        PROF -->|"keyword scoring"| FTS["index_store FTS5<br/>BM25"]
        PROF -->|"embedding (all-mpnet)"| VEC["semantic_match<br/>cosine"]
        FTS -->|"rank fusion"| RANK["ranked list<br/>match_score + breakdown"]
        VEC -->|"rank fusion"| RANK
        RANK -->|"SSE stream<br/>progress events"| UI["Results view"]
    end

    %% ===================== FLOW 4: TRUST SCORE (RAG) =====================
    subgraph F4["FLOW 4 — Trust score · RAG"]
        direction TB
        JT["Job text"] -->|"embed"| EMB["all-mpnet"]
        JT -->|"title prefix ladder<br/>4→3→2→1 words"| FTS2["FTS5 corpus retrieve<br/>12,780 jobs"]
        FTS2 -->|"top-10 context<br/>+ vector dupes ≥ 0.85"| CTX["RAG context block"]
        CTX -->|"chat_completion<br/>Teacher LLM (Z.ai primary → OpenRouter backup)<br/>fallback: keyword scorer"| LLM["Teacher LLM<br/>via an OpenAI-compatible gateway API"]
        LLM -->|"strict JSON<br/>5 flags + score 0-100"| OUT["trust-score response<br/>VERIFIED_HIGH_QUALITY …"]
        OUT -->|"append (Step B)"| TL["trust_labels.jsonl<br/>~1,000 rows → student distillation"]
    end

    %% ===================== FLOW 5: CATALOG =====================
    subgraph F5["FLOW 5 — Landing catalog"]
        direction TB
        UK -->|"build_catalog()<br/>12-sector bucketing"| CAT["job_type_catalog.json<br/>8 sectors, 357 today"]
        CAT -->|"exports/ (wiped on rebuild)"| LOCAL["Space disk"]
        CAT -->|"upload_file"| HFD1
        LOCAL -->|"local first"| STRIP["Landing strip"]
        HFD1 -->|"HF fallback via /job-catalog"| STRIP
    end

    GIT -.->|"dataset mirror commit"| GHA["GitHub Actions"]
```

## Key numbers (2026-11-22 refresh)

| Stage | Volume |
|---|---|
| Raw rows written to shards | ~500,000 |
| Pass quality gate | 185,287 (2026-11-30 compact) |
| Published train split | 148,470 rows (`data/train.parquet`) |
| Daily shards on storage | 79 (uploading per collection) |
| Live deduped job pool | 10,390 UK |
| Trust labels logged (Step B) | accumulating — teacher-verified via Z.ai since 2026-12-01 |

*(Numbers refreshed 2026-12-02 from the live pipeline.)*
