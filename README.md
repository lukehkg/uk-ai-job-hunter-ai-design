# UK AI Job Hunter — AI trust & matching for UK jobs

> Every UK job listing, scored for scam / ghost / spam risk with **cited
> evidence**, matched to your CV, and served through an API and MCP server
> that other AI agents can call. Serving cost ≈ **$0**.

**Live:** web [`jobs.ai-daily.uk`](https://jobs.ai-daily.uk) · MCP
[`api01.ai-daily.uk/mcp`](https://api01.ai-daily.uk/mcp) · health
[`api01.ai-daily.uk/healthz`](https://api01.ai-daily.uk/healthz)

![Landing](docs/screenshots/landing.png)

## The numbers

| | |
|---|---|
| Listings scored daily | ~11,000 deduplicated UK jobs |
| Adversarial trust gate (live) | **20/20** — clean, scam, must-abstain and regression cases |
| Trust verdict latency | 3–5 s, evidence cited |
| Student tagger (DistilBERT, 276 labels) | **F1-macro 0.7222 · FPR 0.18 %** on 33,937 held-out rows — **promoted** |
| Serving cost | **≈ $0** (free-CPU inference; teacher only escalates) |

![Results](docs/screenshots/results.png)

## How the RAG trust scoring works (60 seconds)

1. **Retrieve before judging** — for each listing the system searches its own
   archive: same-company history (180 days, BM25), duplicate detection
   (embedding cosine), cross-agency copies (14 days). The corpus is the
   model's memory.
2. **One structured call** — the teacher sees the job + a ≤10-chunk evidence
   block and must answer strict JSON: 5 risk booleans, a 0–100 score, up to 3
   evidence citations. No prose, no vibes.
3. **Cascade, cheapest first** — rules → Z.ai GLM teacher → OpenRouter backup
   → deterministic floor. The API never hard-fails.
4. **Verdicts are indicators** — they prove what the archive shows (recurrence,
   wording), never what a listing claims.

## Teacher → student: the model that trains itself cheaper

The teacher's verdicts are **weak labels, not truth**: quality-gated, then used
to train a small student (DistilBERT, 276 skill/role labels) on 169,682 job
rows. A student is promoted only when it clears hard gates on held-out data
(F1-macro ≥ 0.70, FPR ≤ 0.10, confidence ≥ 0.50) — **cleared Dec 10
(F1-macro 0.7222)** — after which it tags every new job for $0 and the teacher
drops back to escalation-only duty. A weaker run can never overwrite a better
promoted model.

## Use it

| Surface | URL | Auth |
|---|---|---|
| Web app | https://jobs.ai-daily.uk | none |
| **Ask the market (chat)** | https://jobs.ai-daily.uk/#/ask | none — 20 questions/day |
| MCP server (5 tools) | `https://api01.ai-daily.uk/mcp` | read tools open |
| REST: tag a job | `POST …/api/v1/product/tag-job` | `X-API-Key` |
| REST: trust score | `POST …/api/v1/product/score` | `X-API-Key` |

Free trial keys: 25 calls/day, self-serve registration rolling out. Claude:
Settings → Connectors → add custom connector → paste the MCP URL.

## Docs

- [`docs/core-summary.md`](docs/core-summary.md) — the whole system, one page
- [`docs/rag-llm-system.md`](docs/rag-llm-system.md) — RAG pipeline, teacher
  cascade, measured performance
- [`docs/progress-log.md`](docs/progress-log.md) — weekly live-metric reviews
  (older entries in [`docs/progress-archive.md`](docs/progress-archive.md))

## Contact

jobs@ai-daily.uk
