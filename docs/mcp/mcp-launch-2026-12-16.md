## Endpoints (single source of truth)

| Surface | URL | Status |
|---|---|---|
| Production website **and** REST API | `https://jobs.ai-daily.uk` (web: `/#/...`, API: `/api/v1/...`) | live — one domain serves both (nginx same-origin) |
| MCP server (AI clients) | `https://uklukie-uk-job-trust-mcp.hf.space/mcp` | live |
| MCP alias | `https://mcp.ai-daily.uk/mcp` | **pending** — DNS points at the Space but the TLS cert does not cover the hostname yet; needs the custom domain added in the MCP Space settings + CNAME. Not usable until then; `server.json` stays on the hf.space URL |
| `api.ai-daily.uk` | does not exist — the REST API is on `jobs.ai-daily.uk` itself | n/a |

There is exactly one production domain. Web, REST API and images are same-origin on `jobs.ai-daily.uk`. The MCP server is the only separate origin.

# UK Job Trust MCP — launch & results (2026-12-16)

The platform's AI layer is now exposed to other users through two surfaces, both live:

## 1 · MCP server (AI clients)

- **Endpoint:** `https://uklukie-uk-job-trust-mcp.hf.space/mcp` (Streamable HTTP, official MCP schema, registered `io.github.lukehkg/uk-job-trust`)
- **Tools (5):** `search_jobs` · `trust_score_job` · `verify_job_link` · `sector_stats` · `tag_job` (trained DistilBERT student, 276-label vocabulary, $0 per call)
- **Isolation:** standalone Space, zero shared code/database with the backend — consumes only public read-only HTTP APIs
- **Abuse guard:** `DailyLimitMiddleware` — 100 tool calls/day per client IP (UTC reset), deployed 2026-12-16 18:32 UTC
- **Security audit:** 2026-11-29 — runtime dependency tree zero CVEs, supply-chain typosquat check passed

## 2 · REST API with free trial keys

- `POST /api/v1/register {email}` → instant trial key: **100 calls/day, 30-day trial** (raised from 25/day on 2026-12-16)
- Auth: `X-API-Key` header; per-key quotas; keys stored in a private HF repo
- Guide page: `https://jobs.ai-daily.uk/#/mcp`

## Real outputs captured at launch (uncut)

### Scam caught by trust_score_job

Input: *"Urgent work-from-home data entry job. Pay a 50 GBP processing fee via gift card before your interview. Contact via WhatsApp only, no company website."*

- Verdict: **BLOCK_SCAM_RISK** · Trust score: **20/100**
- Evidence: gift-card processing fee · WhatsApp-only contact · no company details

### search_jobs

`python developer london`, last 30 days → 10,903 in catalog, 2 matched, 8,993 new today; top result: Senior Developer Success Engineer, Temporal Technologies, London.

## Model note

`tag_job` runs the promoted **student v1** (DistilBERT, F1-macro 0.7222) with per-label thresholds tuned on the 14.5k golden slice (macro-F1 0.303 → 0.318 over flat 0.5), enabled in v0.5.1. Teacher LLM = escalation only.

## Compliance notes

- Listings are served **metadata + apply links**; redistribution volume bounded by the 100/day caps
- Adzuna attribution to be added to listing responses (pending)
- Flag language: "flagged", never "proven fake" — evidence-cited
- Trial emails: retention/notice to be added at registration (UK GDPR)

## Platform notes

- MCP Space deploys by manual git push to `uklukie/uk-job-trust-mcp` (no workflow)
- Main Space `OPENROUTER_API_KEY` secret needs the fresh key (old one 401)
