# UK Job Trust MCP — launch & results (2026-12-16)

The platform's AI layer is now exposed to other users through two surfaces, both live:

## 1 · MCP server (AI clients)

- **Endpoint:** `https://uklukie-uk-job-trust-mcp.hf.space/mcp` (Streamable HTTP, official MCP schema, registered `io.github.lukehkg/uk-job-trust`)
- **Tools (5):** `search_jobs` · `trust_score_job` · `verify_job_link` · `sector_stats` · `tag_job` (trained DistilBERT student, 276-label vocabulary, $0 per call)
- **Isolation:** standalone Space, zero shared code/database with the backend — consumes only public read-only HTTP APIs
- **Abuse guard:** `DailyLimitMiddleware` — 100 tool calls/day per client IP (UTC reset), deployed 2026-12-16 18:32 UTC
- **Security audit:** 2026-11-29 — runtime dependency tree zero CVEs, supply-chain typosquat check passed
- **Planned alias:** `mcp.ai-daily.uk` (pending: custom domain in the MCP Space settings + DNS CNAME → the Space; current TLS cert does not cover the hostname)

## 2 · REST API with free trial keys

- `POST /api/v1/register {email}` → instant trial key: **100 calls/day, 30-day trial** (raised from 25/day on 2026-12-16)
- Auth: `X-API-Key` header; per-key quotas; keys stored in a private HF repo
- Guide page with connect snippets, tool docs, real outputs and a live key form: `https://jobs.ai-daily.uk/#/mcp`

## Real outputs captured at launch (uncut)

### Scam caught by trust_score_job

Input: *"Urgent work-from-home data entry job. Pay a 50 GBP processing fee via gift card before your interview. Contact via WhatsApp only, no company website."*

- Verdict: **BLOCK_SCAM_RISK** · Trust score: **20/100**
- Evidence: gift-card processing fee · WhatsApp-only contact · no company details

### search_jobs

`python developer london`, last 30 days → 10,903 in catalog, 2 matched, 8,993 new today; top result: Senior Developer Success Engineer, Temporal Technologies, London.

### sector_stats (2026-12-16)

Other 5,078 · Warehouse & Logistics 543 · Sales & Marketing 486 · Admin & HR 409 · Hospitality 407 · Education 451 · Finance 529 · Tech & IT 398 · Construction 269 · Industrial 362 · Retail 108 · Healthcare 98 — total 10,903, 8,993 new today.

## Model note

`tag_job` runs the promoted **student v1** (DistilBERT, F1-macro 0.7222) with per-label thresholds tuned on the 14.5k golden slice (macro-F1 0.303 → 0.318 over flat 0.5), enabled in v0.5.1. Teacher LLM = escalation only.

## Compliance notes

- Listings are served **metadata + apply links**; redistribution volume bounded by the 100/day caps
- Adzuna attribution to be added to listing responses (pending)
- Flag language: "flagged", never "proven fake" — evidence-cited
- Trial emails: retention/notice to be added at registration (UK GDPR)

## Platform notes

- Deploy mechanics: MCP Space deploys by manual git push to `uklukie/uk-job-trust-mcp` (no workflow) — remember when changing `mcp-server/`
- Main Space `OPENROUTER_API_KEY` secret needs the fresh key (old one 401)
