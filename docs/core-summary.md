# Core Summary — how this platform uses AI (the public version)

> One page that explains the whole system: how the RAG trust scorer runs, why
> the teacher→student design exists, how jobs data is handled end-to-end, and
> where each part stands today.

## 1 · What the system is

A UK job-search platform where **every listing is judged, not just listed**: a
scam-risk score (0–100), five risk flags (fake / ghost / harvesting / spam /
reputation), and cited evidence on the job card. Built in ~3 months solo for
≈$30 of AI spend — the design principle that made that possible: **never put a
large-model call on the hot path**.

## 2 · How the RAG trust scorer runs

- **Retrieve before judging** — for each listing the system searches its own
  archive: same-company history (180 days, full-text BM25 with a title-prefix
  ladder 4→3→2→1 words) + duplicate detection (embedding cosine) + cross-agency
  copies (14 days). The corpus is the model's memory.
- **One structured call** — the teacher sees the job + a ≤10-chunk evidence
  block and must answer in strict JSON: 5 booleans, a 0–100 score, and up to 3
  evidence citations. No prose, no vibes.
- **Scope rules stop false accusations** — retrieved history is duplication
  evidence only; high salary is never scam evidence; when in doubt, don't flag.
- **Cascade, cheapest first** — Z.ai GLM-5.3-flash (primary) → OpenRouter GLM
  backup (quota-guarded) → deterministic rules (never breaks). Measured:
  20/20 on the live golden gate in 86 s; verdicts in ~2–5 s.

## 3 · Why RAG helps

1. **Memory** — a scam pattern seen once is retrievable forever; no prompt can
   hold the whole corpus.
2. **Auditable evidence** — every flag cites a retrieved fact ("reposted 3× in
   14 days, same text new URL"), so verdicts can be checked, not trusted.
3. **Cost** — retrieval is SQLite + a local embedding ($0); the LLM call only
   summarizes evidence the cheap layers already found.

## 4 · Why a teacher→student design

- **Tier 1 (student, $0)** — a local DistilBERT (276-label tag classifier,
  **F1 0.888 vs 0.575 baseline**) labels everything and flags only the
  low-confidence slice.
- **Tier 2 (teacher, plan quota)** — the large model verifies the uncertain
  slice with RAG evidence. Daily labeling fits inside an existing Z.ai plan
  subscription — no per-row market-price spend.
- **Tier 3 (promotion is earned)** — a retrained student replaces the teacher
  only if it beats the teacher's agreement on held-out, leakage-safe splits
  (grouped by title+company so no job straddles train/test).
- **Quality gate** — 20 golden cases (scam / clean / must-abstain / past
  incidents) block any change that degrades verdicts; every production
  misjudgment becomes a new regression case.
- **Status: PROMOTED (Dec 10)** — v3 cleared all gates on 33,937 held-out rows
  (**F1-macro 0.7222**, FPR 0.18 %, confidence 0.999) after the training recipe
  was fixed (class-weighted loss for the 273 rare labels) and six silent
  training failures were eliminated. The student now tags new jobs and answers
  a keyed trial API (`/product/tag-job`, MCP `tag_job`); the teacher keeps
  trust scoring and escalations. A time-separated backtest against the teacher
  baseline runs before the endpoint is charged for.

## 5 · How jobs data is handled (label → clean → train → score)

| Stage | What happens |
|---|---|
| Collect | Multi-source APIs + public ATS feeds + a scraper (vendors unnamed) → bi-daily run, ~260–360 new rows |
| Clean | exact + embedding dedup (cosine ≥ 0.88) · UK filter · ghost/spam/harvest risk screen · **PII scrub** (emails/phones → placeholders before storage) |
| Label | Tier-1 tags free → Tier-2 teacher verifies with RAG evidence → append-only, schema-versioned shards |
| Train | nightly compaction → dedup by content hash → grouped splits (148k train / 18k val / 18k test) → DistilBERT fine-tune, checkpoint-resumed |
| Score | F1-macro is the headline metric — the harmonic mean of precision and recall across all labels: "of all the tags the model claims and all the tags that exist, how often is it right on both counts." Current: **F1 0.888** vs 0.575 frequency baseline |
| Serve | verdicts become trust badges; every score is appended as the next training example |

## 6 · Why an MCP server

The same trust data is exposed as **4 MCP tools** (search jobs by keyword,
score any job, verify a link, sector stats) so external AI agents — ChatGPT,
Claude, Cursor — can query the platform directly, with input caps, a TTL cache,
and optional key auth. The model that judges jobs becomes a tool other AIs can
call, not just a web page.

## 7 · Reliability layer (learned the hard way)

- Boot warm-up absorbs cold starts; a **freshness watchdog** re-runs the
  pipeline if the served data goes stale; the Space restarts after every
  collection so the index is current; deploy triggers are allowlisted to
  runtime files (CI minutes down ~60%); weekly dependency + image audits.
- Every scheduled workflow is green; the catalog self-heals if an upload ever
  fails silently.

## 8 · What's next

1. ~~Student promotion~~ **DONE Dec 10** — v3 promoted (F1-macro 0.7222);
   serving live on the REST API and the MCP server.
2. Time-separated backtest (newest days vs training window, compared with the
   teacher baseline) before billing the tagging endpoint.
3. Self-service API trial keys: email-verified registration on the web app,
   one hashed key per address, same free quota — design ready, build next.
4. Product launch: RapidAPI + MCP Registry listing and the serving-key
   decision (owner steps).
5. Keep-warm + ONNX export to kill cold-starts; semantic cache.

---
*Design docs in this repo describe the architecture at blog-post depth. The
implementation (private repo) carries the full engineering log. Sources are
deliberately unnamed; no keys, prompts, or credentials are published.*
