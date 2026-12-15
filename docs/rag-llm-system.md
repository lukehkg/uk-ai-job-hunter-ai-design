# RAG LLM System — the whole solution on one page

> UK AI Job Hunter scores every UK job listing for scam / ghost / spam risk with a
> retrieval-augmented (RAG) teacher LLM whose verdicts **cite evidence**, persist
> every label, and train a small student model that progressively absorbs the
> teacher. Serving cost ≈ **$0**.

## What it is

- **Public trust API** — POST raw job text, receive JSON: `overall_classification`, `total_trust_score` (0–100), five risk labels, and `rag_evidence_used` (the exact retrieved lines behind the verdict).
- **Evidence-grounded, not vibes** — the teacher only judges the listing *plus* retrieved temporal history and duplicate evidence; abstention is supported on thin input.
- **Tiered teachers** — Z.ai GLM-5.3-flash primary → OpenRouter GLM-flash paid backup → deterministic rule floor, so the API never hard-fails.
- **Learning loop** — every verdict persists a teacher label to private HF repos; a DistilBERT student retrains on quality-gated labels to take over routine scoring.
- **Cheap by design** — HF free-CPU serving, Coding-Lite plan quota for the teacher, free-tier OpenRouter models for research jobs.

## Solution design (pipeline)

| Stage | Component | Key facts |
|---|---|---|
| Collect | `sync-jobs-oct26.yml` cron **02:00 UTC** (off-peak ×0.5 credits), APIs + permitted scrapers | ≈**10,100 deduped listings**; **250–360 new/day** |
| Normalize + dedup | exact/fuzzy + `all-mpnet-base-v2` embeddings | 16 MB deduped export |
| Index | SQLite **FTS5/BM25** title-prefix shards + vector store | ≤7 shards per query |
| Retrieve | same-company history (**180 d**), cross-agency dupes (**14 d**), vector dupes (cosine) | same-company filter removed ghost-noise false flags on clean golden cases |
| Context build | ≤**10 chunks × 300 chars** appended under the listing | inline, capped |
| Teacher cascade | Z.ai → OpenRouter → rules | strict JSON mode, `reasoning_effort=low` |
| Verdict | parse → clamp 0–100 → persist label | label JSONL → training repos |

## Teacher cascade

| Tier | Model | Used when | Cost |
|---|---|---|---|
| Primary | **glm-5.3-flash @ `reasoning_effort=low`** (Z.ai direct) | every scored job | ≈**0.031 credits/call** (Coding-Lite plan quota; ≈¼ of glm-5.4) |
| Backup | `~z-ai/glm-flash-latest` via OpenRouter | Z.ai 401/429/no-balance | ≈**$0.06 per 1,000-call run**; spend guard aborts >80% quota |
| Floor | deterministic heuristics | both teachers down | $0 |

Guards: **≤1,000 teacher calls/run**; JSON-mode enforced (`response_format=json_object`); quota check *before* any spend; `reasoning_effort=low` is load-bearing (flash at `max` returns empty verdicts).

## Measured performance

| Metric | Result | Context |
|---|---|---|
| 20-case live golden gate | **20/20 in 86 s** | identical to glm-5.4's 20/20 — at ~¼–⅕ credits |
| Clean listing probe | **VERIFIED_HIGH_QUALITY · 85 · 1.9 s** | warm Space, 2026-11-30 |
| Scam listing probe | **BLOCK_SCAM_RISK · 20 · 1.8 s** | + 3 cited evidence lines |
| Cold start | 90–100 s first hit | boot warm-up call absorbs model + index load |
| Z.ai burst limit | ~130 calls/25 min → 429 (clears ≈2.5 h) | drives the off-peak cron + brake |
| Teacher call | 2.9 s @ low effort | vs 3.3 s glm-5.4 |
| **Honest time-separated backtest (2026-12-11)** | **FAILED — F1-macro 0.181** vs teacher | student memorised its own labels (self-consistency ≠ accuracy); `tag_job` stays **beta/free** until a relabelled retrain passes |
| **Golden teacher slice** | 4,923 → ~14.7k rows (vocab-constrained labels) | fixed eval standard; corpus = 11,795 jobs so the 40k target is unreachable; relabel resumes via the Z.ai quota watchdog (Mondays) |

## Teacher → student loop

- Verdicts persist as labels → candidate training (DistilBERT, 276-label
  vocabulary) on private HF repos. A student is promoted only after it clears
  hard gates on a held-out test set (F1-macro ≥ 0.70, false-positive rate ≤
  0.10, confidence ≥ 0.50) — until then the teacher keeps serving.
- **PROMOTED (2026-12-10).** Fourteen days of debugging uncovered six stacked
  silent failures (token permissions, import paths, unset repo ids, a stale
  label vocabulary, partial epochs counted as full, failed pushes exiting as
  success). The recipe fix — a class-weighted loss so the 273 rare labels of
  the long tail actually get learned, plus a warm start — closed the gap:
  **F1-macro 0.7222 · micro 0.9288 · recall 0.806 · FPR 0.18 % · confidence
  0.999** on 33,937 held-out rows. All gates pass; the model is promoted.
- Promotion is never silently automatic: promoted metrics are recorded in the
  repo, the serving layer self-heals to a promoted model only (a weaker or
  unpromoted run can never overwrite a better one), and the nightly trainer
  idles while the gates hold.

## API trials (new)

The promoted student now answers a keyed trial API:

| Endpoint | Purpose | Free quota |
|---|---|---|
| POST /product/tag-job | 276-label skill tags + confidences + the model version that answered | 100 calls/day per key |
| POST /product/score | scam/ghost trust verdict with cited evidence | shared quota |

Every answer carries `model_version` and `model_loaded` — a missing model can
never fake a result. Keys are hashed at rest (only a SHA-256 id is logged),
shown once at issue, rate-limited per key, and revocable. MCP clients can
already call `tag_job` through the public server.

## Interfaces & guards

| Surface | Guard / detail |
|---|---|
| `POST /api/v1/trust-score` | public; nginx **30 req/min per IP** |
| `POST /api/v1/product/score` | keyed product API; hashed key ids + usage log |
| `GET /api/v1/job-catalog`, `/exports/*` | catalog + 16 MB export; **2 r/s** |
| **MCP server** (5 tools, incl. `tag_job`) | real keyword search, trust score, link verify, sector stats; 24k/2k input caps; 10-min TTL cache |
| Billing rule | key type decides billing on every endpoint: Coding Plan = plan quota; Standard keys need balance (1113 when empty) |

## Retrieval design — why BM25-first

- **Title-prefix FTS5/BM25** answers "has this company posted this role before?" — the ghost/stale question — in milliseconds across 7 date-ordered shards, with no embedding index dependency for the primary path.
- **Vector dupes** (all-mpnet cosine) catch reworded cross-listing copies that exact dedup misses; both signals ship to the teacher as context.
- **Same-company filtering** (2026-11-25 live-gate fix) stops unrelated companies' similar roles from being fed to the teacher as "history" — measured false BLOCK flags on clean golden cases disappeared after the fix.
- **Honest history**: `posted_date` vs `date_fetched` stay distinct; retrieval proves recurrence, never vacancy.

## Operational notes

- **Warm-up**: a background `score_trust()` runs at boot, absorbing the 1–3 min cold model + index load so the first user request is warm.
- **Cold reality**: free-CPU proxy kills idle connections ≈100 s; the Space is kept warm by the probe schedule, and ONNX-int8 export is queued for the student.
- **Key rotation lesson (2026-11-30)**: Z.ai key *type* decides billing on every endpoint — a Coding Plan key serves all three surfaces on plan quota; Standard keys need account balance (error 1113 = "no resource package", not a broken key).

## AI assistant — grounded market chat (live, Dec 2026)

`https://jobs.ai-daily.uk/#/ask` is a retrieval-augmented chat over the same
pool the trust pipeline guards. Same architecture, different question:

| | AI alone | With our RAG (this chat) |
|---|---|---|
| Facts | training data — months old, generic | our collected UK postings, refreshed every 2 days |
| Counts / salaries | invented or "no current data" | real numbers from matched rows |
| Job links | hallucinated URLs | rendered from retrieved rows — fabrication impossible |
| Scam safety | none | flagged postings filtered before the model sees them |

Pipeline per question: **(1)** the member's sentence is translated into a
search plan (strict JSON: terms, filters, or one clarifying question),
**(2)** the pool is searched (BM25, scam rows filtered first),
**(3)** the answer is written strictly from the retrieved rows + pool facts,
citing jobs as links. Limits are explicit: UK pool only, refreshed every
2 days, 20 questions/day/IP, refusal when the data can't support the answer.

The page itself teaches the mechanism — a "why the answers stay real" table
and a five-step worked example (translate → retrieve → filter fakes →
grounded answer → decide) sit on `#/ask` below the chat.

Quality gate: 6 deterministic golden cases (search, stats, refusal, clarify,
per-IP cap, scam exclusion) wired into the RAG quality-gate workflow, plus a
live mode that checks real answers cite only retrieved jobs.

## Known limits & next

- Lite-tier plan quota may throttle a full 1,000-call burst → some verdicts silently fall back; levers ready (Standard top-up swap, or the OpenRouter flag). A **daily Z.ai quota watchdog** (probe + held-job resume, Mondays 22:23 UTC) now guards the relabel pipeline.
- **The market chat answers from a corpus that is mostly student-tagged.** Per-label thresholds + confidence escalation are built (flag off) and the honest golden-slice gate is the arbiter — the chat labels are therefore marked *indicative* until a promoted retrain passes the teacher-agreement gate.
- **Before charging for `tag_job`**: relabel → retrain → re-run the honest time-separated backtest (pass rule F1-macro ≥ 0.70). Ranked next actions with cost/time estimates: `docs/uk-job-hunter-redesign/14-SYSTEM-OVERVIEW.md` §8.4.
- Cold-start latency → ONNX-int8 student export + embedding cache queued.
- Weekly design-repo update (this doc + progress log) ships every Monday 07:30 UTC.

*(~750 words · source of truth: private repo `docs/uk-job-hunter-redesign/PROGRESS.md`; published weekly to this design repo.)*
