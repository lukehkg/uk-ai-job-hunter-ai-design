# Production website status — 2026-12-16

Live at **https://jobs.ai-daily.uk** (HF Space `uklukie/uk-job-hunter-pro-space`, commit `020a421`).

## Pages (hash routes)

| Route | What it is |
|---|---|
| `/#/` | Landing: live UK jobs, AI ask box, keyword chips, resume upload, **How-it-works thumbnails grid** |
| `/#/market` | Market analysis (sector map, volumes) |
| `/#/results` | Search results with fit + trust scoring |
| `/#/mcp` | **New** — MCP server guide: endpoint, client config, 5 tools, real outputs, free trial-key form |
| `/#/how-it-works` | **New** — 5-step isometric explainer + live pipeline numbers banner |
| `/#/transparency` | **New** — flagged-jobs stats (10,903 checked / 60 flagged), real flagged listings with evidence, 8-week trend |
| `/#/saved`, `/#/apply`, `/#/ask`, `/#/about` | Saved jobs, apply pipeline (gated), market chat, about |

## Live AI layer

- Student tagger v1 serving (DistilBERT, F1-macro 0.7222) — 276 tags, per-label thresholds (v0.5.1)
- Trust scorer: scam/ghost/spam/resume-harvesting flags + evidence citations
- Teacher LLM (GLM flash): escalation only
- MCP server exposing all of it to AI clients (see docs/mcp/)

## Trial access

- REST API: free trial key (100 calls/day, 30 days) — `POST /api/v1/register`
- MCP: anonymous 100 calls/day per IP

## Backend numbers (2026-12-16)

- 10,903 deduplicated listings, 8,993 new today
- Jobs dataset: 582 MB / 362 files on HF; training dataset: 1.28 GB (private)
- Tests: 425 backend green; code-quality report 2026-12-16 (no high findings)
