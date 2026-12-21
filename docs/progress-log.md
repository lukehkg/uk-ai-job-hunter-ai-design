# Progress log — most recent milestones

> Feeds the daily status email (`log-mailer`). Newest last. Updated on each
> major milestone; the authoritative log lives in the private implementation
> repo's `docs/uk-job-hunter-redesign/PROGRESS.md`.

### 21 · Daily status email live (2026-11-27)

log-mailer Worker deployed: consolidated system summary emailed twice daily
(09:05 / 21:05 UTC) from logs@ai-daily.uk — Space health, jobs dataset,
visitor traffic, AI gates, OpenRouter spend, raw access-log attachment.
Secrets and manual trigger in place; first email delivered.

### 22 · Product API live-verified (2026-11-28)

`/api/v1/product/score` shipped on the production Space: API-key auth (401 on
bad key), per-key daily quota (429), hashed-key usage logs, self-service usage
endpoint. OpenRouter key rotated (the Space secret was 401-ing every teacher
call). Backend suite 322 passed.

### 23 · RapidAPI listing pack ready (2026-11-28)

Step 2 of the product plan: complete copy-paste listing pack (description,
request/response examples, four pricing tiers FREE/$9/$29/$99, publishing
steps, hub-key-to-upstream-key mapping). Owner blocker documented: OpenRouter
credits at 86.9% trip the quota guard.

### 24 · Consolidated daily notice v2 (2026-11-28)

log-mailer v2: the email is now the ONE daily notice — product API usage,
AI training gates (student vs teacher), OpenRouter spend, live GLM teacher
probe added as sections. Per-section error logging; deploy verified.

### 25 · Daily System Status Email workflow (2026-11-28)

GitHub Action `daily-system-email.yml`: daily 09:10 UTC trigger of the
log-mailer + the same tables published as the job's step summary. Needs the
`TRIGGER_KEY` secret; red X in Actions = email did not go out.

### 26 · Student-model root cause found + fixed (2026-11-28)

F1-macro collapse (0.0065) root-caused: the in-Space training ran without the
canonical `labels.json` (gitignored), so the vocabulary was derived from a
12k-row sample. Fix shipped: the trainer now fetches the canonical 276-skill
vocab from the C1 teacher model repo before any data-derived fallback.
Full-corpus training (138k rows) running on the Space; gates re-evaluated
automatically as nightly epochs converge.

### Advisory 2026-11-28 - whole-system review + improvement priorities

Full-system review verified live: the platform serves updated UK jobs daily
(436 new in the latest collection), the product score API is key-gated and
logging usage, and the student-model retrain is running on the full corpus
after a label-vocabulary root-cause fix.

Improvement priorities (next 3 weeks, part-time):

1. Reliability first - kill cold-starts (keep-warm ping + ONNX export of the
   scoring models), verify email deliverability (DMARC record), and top up the
   AI verification budget so paying customers always get full RAG verdicts.
2. Self-serve - an API-keys page with billing so customers sign up without
   manual steps, plus a semantic cache and per-request cost tracking.
3. Depth - saved searches with daily alerts and a small reranker so search
   results feel relevant, not just fast.
4. Distribution - SEO sector pages, the free published model as a funnel, and
   shareable trust badges.

Cost posture stays lean: serving is $0 on free CPU tiers, labeling trends to
$0 as the student absorbs the teacher, and the only planned cash outlay is a
small AI verification budget top-up.

(The detailed spend figures live in the private implementation repo.)

### Weekly review — week of 2026-12-01

- **Space:** ok, serving `7390f275285fd20a6b9d56d931e9e5f2abb2e6bb`; catalog **10114** listings, **359** new in the latest collection.
- **Trust probes (live):** clean → VERIFIED_HIGH_QUALITY · 85; scam → BLOCK_SCAM_RISK · 20.
- **Teacher:** glm-5.3-flash @ effort low on Coding-Lite plan quota; OpenRouter backup ≈$0.06/1,000 calls; brake 1,000 calls/run; collection 02:00 UTC off-peak.
- **Student:** DistilBERT retrain cadence toward F1-macro 0.70 (gates: FPR ✓, confidence ✓) — teacher keeps serving until all gates pass.
- **Docs:** the consolidated RAG LLM system page (`docs/rag-llm-system.md`) is refreshed from the private repo weekly; detailed engineering log stays in the private implementation repo.

### Weekly review — week of 2026-12-07

- **Space:** ok, serving `61c5abb80c0ea18976e7b580d8f15aa36f4e737e`; catalog **10886** listings, **70** new in the latest collection.
- **Trust probes (live):** clean → VERIFIED_HIGH_QUALITY · 85; scam → BLOCK_SCAM_RISK · 20.
- **Teacher:** glm-5.3-flash @ effort low on Coding-Lite plan quota; OpenRouter backup ≈$0.06/1,000 calls; brake 1,000 calls/run; collection 02:00 UTC off-peak.
- **Student:** DistilBERT retrain cadence toward F1-macro 0.70 (gates: FPR ✓, confidence ✓) — teacher keeps serving until all gates pass.
- **Docs:** the consolidated RAG LLM system page (`docs/rag-llm-system.md`) is refreshed from the private repo weekly; detailed engineering log stays in the private implementation repo.

### Weekly review — week of 2026-12-10

- **Space:** ok, serving `2b393e6850e77dc6b0a36f8dafa92b4138c0b749`; catalog **11204** listings, **9391** new in the latest collection.
- **Trust probes (live):** clean → VERIFIED_HIGH_QUALITY · 85; scam → BLOCK_SCAM_RISK · 20.
- **Teacher:** glm-5.3-flash @ effort low on Coding-Lite plan quota; OpenRouter backup ≈$0.06/1,000 calls; brake 1,000 calls/run; collection 02:00 UTC off-peak.
- **Student:** DistilBERT retrain cadence toward F1-macro 0.70 (gates: FPR ✓, confidence ✓) — teacher keeps serving until all gates pass.
- **Docs:** the consolidated RAG LLM system page (`docs/rag-llm-system.md`) is refreshed from the private repo weekly; detailed engineering log stays in the private implementation repo.

### Weekly review — week of 2026-12-15

- **Space:** ok, serving `192045223fb1f13d4a67fd72b0d9af946d710f4c`; catalog **11795** listings, **9928** new in the latest collection.
- **Trust probes (live):** clean → CAUTION_NOISE · 70; scam → BLOCK_SCAM_RISK · 20.
- **Teacher:** glm-5.3-flash @ effort low on Coding-Lite plan quota; OpenRouter backup ≈$0.06/1,000 calls; brake 1,000 calls/run; collection 02:00 UTC off-peak.
- **Student:** DistilBERT retrain cadence toward F1-macro 0.70 (gates: FPR ✓, confidence ✓) — teacher keeps serving until all gates pass.
- **Docs:** the consolidated RAG LLM system page (`docs/rag-llm-system.md`) is refreshed from the private repo weekly; detailed engineering log stays in the private implementation repo.

### Weekly review — week of 2026-12-21

- **Space:** ok, serving `21145dcde8b11498413d86f760c86ddab1a513f9`; catalog **9497** listings, **7642** new in the latest collection.
- **Trust probes (live):** clean → VERIFIED_HIGH_QUALITY · 85; scam → BLOCK_SCAM_RISK · 20.
- **Teacher:** glm-5.3-flash @ effort low on Coding-Lite plan quota; OpenRouter backup ≈$0.06/1,000 calls; brake 1,000 calls/run; collection 02:00 UTC off-peak.
- **Student:** DistilBERT retrain cadence toward F1-macro 0.70 (gates: FPR ✓, confidence ✓) — teacher keeps serving until all gates pass.
- **Docs:** the consolidated RAG LLM system page (`docs/rag-llm-system.md`) is refreshed from the private repo weekly; detailed engineering log stays in the private implementation repo.
