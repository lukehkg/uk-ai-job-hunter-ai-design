# UK AI Job Hunter — AI trust & matching for UK jobs

> Every UK job listing, scored for scam / ghost / spam risk with **cited
> evidence**, matched to your CV, and served through an API and MCP server
> that other AI agents can call. Serving cost ≈ **$0**.

**Live:** web + REST API [jobs.ai-daily.uk](https://jobs.ai-daily.uk) · MCP server [`uk-job-trust-mcp.hf.space/mcp`](https://uklukie-uk-job-trust-mcp.hf.space/mcp) · health [`jobs.ai-daily.uk/api/v1/healthz`](https://jobs.ai-daily.uk/api/v1/healthz)

![Landing](docs/screenshots/landing.png)

## Pages on the live site

| Route | What it is |
|---|---|
| [`/#/`](https://jobs.ai-daily.uk/#/) | Landing: daily refreshed UK jobs, AI ask box, resume upload, how-it-works thumbnails |
| [`/#/market`](https://jobs.ai-daily.uk/#/market) | Market analysis: sector volumes and trends |
| [`/#/results`](https://jobs.ai-daily.uk/#/results) | Search results with fit + trust scoring |
| [`/#/mcp`](https://jobs.ai-daily.uk/#/mcp) | **MCP guide**: endpoint, client config, the 5 tools, real outputs, free trial-key form |
| [`/#/how-it-works`](https://jobs.ai-daily.uk/#/how-it-works) | **5-step isometric explainer** with a live pipeline-numbers banner |
| [`/#/transparency`](https://jobs.ai-daily.uk/#/transparency) | **Flagged-jobs stats**: 10,903 checked / 60 flagged, real flagged listings with evidence badges, 8-week trend |
| [`/#/ask`](https://jobs.ai-daily.uk/#/ask) | Market chat (grounded, free chain) |
| [`/#/extension`](https://jobs.ai-daily.uk/#/extension) | **JobGuard browser extension**: download zip (served same-origin), 2-min install, instant trial-key form, verdict-pill legend with a live-output demo |

## The numbers

| | |
|---|---|
| Listings scored daily | ~11,000 deduplicated UK jobs (10,903 live now) |
| Flagged by rule checks | 60 of 10,903 (0.55%) — see [transparency](https://jobs.ai-daily.uk/#/transparency) |
| Adversarial trust gate (live) | **20/20** — clean, scam, must-abstain and regression cases |
| Trust verdict latency | 3–5 s, evidence cited |
| Student tagger (DistilBERT, 276 labels) | **F1-macro 0.7222 — FPR 0.18 %** on 33,937 held-out rows — **promoted** |
| Per-label thresholds (v0.5.1) | tuned on the 14.5k golden slice: macro-F1 0.303 → 0.318 over flat 0.5 |
| Serving cost | **≈ $0** (free-CPU inference; teacher only escalates) |

![Results](docs/screenshots/results.png)

## How the RAG trust scoring works (60 seconds)

1. **Retrieve before judging** — for each listing the system searches its own
   archive: same-company history (180 days, BM25), duplicate detection
   (embedding cosine), cross-agency copies (14 days). The corpus is the
   model's memory.
2. **One structured call** — the teacher sees the job + a ≈10-chunk evidence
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
promoted model. v0.5.1 adds per-label sigmoid thresholds tuned on the 14.5k
golden slice.

## Use it

| Surface | URL | Auth |
|---|---|---|
| Web app | https://jobs.ai-daily.uk | none |
| **Ask the market (chat)** | https://jobs.ai-daily.uk/#/ask | none — 20 questions/day |
| **MCP server (5 tools)** | `https://uklukie-uk-job-trust-mcp.hf.space/mcp` | anonymous 100 calls/day per IP |
| REST: tag a job | `POST https://jobs.ai-daily.uk/api/v1/product/tag-job` | `X-API-Key` |
| REST: trust score | `POST https://jobs.ai-daily.uk/api/v1/product/score` | `X-API-Key` |
| REST: trust stats | `GET https://jobs.ai-daily.uk/api/v1/trust-stats` | none |

**Free trial keys:** 100 calls/day for 30 days — instant self-serve
registration, or use the form on [the MCP guide page](https://jobs.ai-daily.uk/#/mcp).

The **JobGuard browser extension** (scam/ghost verdict pills on any job board;
auto-badges Indeed/Reed/Glassdoor, hover-to-check elsewhere) downloads from the
site itself and registers its key in-page:
[extension guide](https://jobs.ai-daily.uk/#/extension) ·
[download](https://jobs.ai-daily.uk/downloads/JobGuard-0.1.4.zip).
The extension's remote selector config lives at
[`extension/sites.json`](extension/sites.json) in this repo — selector fixes
ship daily without an extension update.

Claude: Settings → Connectors → add custom connector → paste the MCP URL.

## Docs

- [`docs/core-summary.md`](docs/core-summary.md) — the whole system, one page
- [`docs/rag-llm-system.md`](docs/rag-llm-system.md) — RAG pipeline, teacher
  cascade, measured performance
- [`docs/mcp/mcp-launch-2026-12-16.md`](docs/mcp/mcp-launch-2026-12-16.md) — MCP launch, results, endpoint table
- [`docs/production-site-2026-12-16.md`](docs/production-site-2026-12-16.md) — live production site status
- [`docs/progress-log.md`](docs/progress-log.md) — weekly live-metric reviews
  (older entries in [`docs/progress-archive.md`](docs/progress-archive.md))

## Contact

jobs@ai-daily.uk
