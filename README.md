# How I built an AI that detects scam, ghost & fake jobs — the full design

> A public build log + design doc for **UK AI Job Hunter**: a self-improving
> job-search platform that started as a simple job board and grew a complete
> AI layer — labeling, deduplication, evidence-cited trust scoring, and a
> teacher→student learning loop. This repo shares how it was designed, what
> was built, how long it took, and the lessons learned — no source code,
> data, or credentials included.

**Live product:** [jobs.ai-daily.uk](https://jobs.ai-daily.uk)

## The story

It started about a month ago with a simple goal: a job-search board for UK
listings. Then the real problem showed up — job boards are full of scams,
ghost postings, and the same role reposted by five different agencies. So the
board grew an AI layer, one step at a time:

1. **A simple job board first** — collect listings, deduplicate, serve. The
   basics had to work before any AI touched anything.
2. **AI models added to label scam jobs** — deterministic rules first, then a
   local DistilBERT, then a large teacher model with retrieval-augmented
   evidence.
3. **Deduplication became evidence** — the same job reposted across multiple
   agencies is one of the strongest ghost-job signals, so duplicates stopped
   being thrown away and became retrievable history the AI reasons from.
4. **Teacher→student distillation** — the discovery that gives the system
   long-term value: a teacher model labels and scores today; a small student
   model learns from those labels nightly until it can do the teacher's job.
5. **The whole RAG solution, learned by building** — there was no prior design
   for how the retrieval-augmented pipeline should look. It was built step by
   step, with a complete `PROGRESS.md` engineering log written after every
   single change (now thousands of lines long — the authoritative record of
   every fix, incident, and decision).

**Focus: UK jobs only.** Is this listing a scam? A ghost job? The same role
reposted by multiple agencies? And not just a score — every verdict carries
the evidence behind it, citable line by line.

## What the system does today (all verified live)

- **Collects UK listings** from commercial job-board APIs, a web scraper, and
  public ATS feeds (sources deliberately unnamed) — every 2 days, ~260–360 new
  deduplicated listings per run, **10,390 in the pool**.
- **Screens every listing** through deterministic rule layers: ghost patterns,
  spam scoring, resume-harvesting patterns, empty descriptions.
- **Scores every listing** with a RAG trust scorer: retrieval first, then one
  strict-JSON teacher call → **5 risk flags + 0–100 score + evidence
  citations**.
- **Trains a student model** (DistilBERT, 276 skill labels) nightly on the
  labeled corpus — **185k gated rows, 148k train split**, leakage-safe grouped
  splits. The v1 student: **F1 0.888 vs 0.575 baseline**; v2 trains on the
  full corpus nightly until it beats teacher agreement on held-out data.
- **Serves** trust badges on every job card, a sector catalog with live
  deltas, CV→jobs matching, and an **MCP server** so external AI agents can
  search and score directly.
## Why RAG — retrieval before judgment

A language model judging a job by its text alone has **no memory** — the same
scam can fool it every time, and every verdict is an unauditable guess.
Retrieval gives the teacher a memory: what the corpus already knows about that
company, that listing, and its duplicates — turned into evidence the verdict
must cite.

```mermaid
flowchart TB
    JOB["📄 A new job posting arrives"]

    JOB -->|"❌ Path A — judge the text alone"| N1["🧠 LLM sees one job,<br/>no history, no memory"]
    N1 --> N2["👻 Reused scam template<br/>slips through again"]
    N2 --> N3["⚠️ Unverifiable verdict —<br/>'looks legit to me'"]

    JOB -->|"✅ Path B — retrieve first, then judge"| FTS
    JOB --> VEC

    subgraph RETRIEVE["🔍 RAG retrieval — the corpus becomes the LLM's memory"]
        FTS["🗂 FTS5 / BM25 history<br/>same-company rows, last 180 days<br/>title-prefix ladder 4→3→2→1"]
        VEC["🧲 Vector duplicate search<br/>embedding cosine<br/>catches reworded copies"]
        FACTS["👻 Corpus facts surface<br/>'reposted 3× in 14 days'<br/>'same text, new URL'"]
    end

    FTS --> CTX["📚 RAG context block<br/>(max 10 chunks)"]
    VEC --> CTX
    FACTS --> CTX
    CTX -->|"one strict-JSON call"| LLM["🧠 Teacher LLM<br/>5 risk flags + 0–100 score<br/>+ 1–3 evidence citations"]
    LLM --> OUT["🎯 An auditable verdict:<br/>'is_ghost_or_stale — duplicate of<br/>same employer, cosine 0.92,<br/>3 postings in 14 days'"]

    classDef job fill:#fff8e1,stroke:#f9a825,stroke-width:2px,color:#000
    classDef bad fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    classDef retrieval fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    classDef brain fill:#f3e5fc,stroke:#7b1fa2,stroke-width:2px,color:#4a148c
    classDef verdict fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#e65100
    class JOB job
    class N1,N2,N3 bad
    class FTS,VEC,FACTS,CTX retrieval
    class LLM brain
    class OUT verdict
```

**Three reasons the retrieval layer earns its place:**

1. **Memory** — a scam pattern seen once is retrievable forever; the corpus
   remembers what no prompt can.
2. **Evidence** — every flag must cite a retrieved fact, so a verdict can be
   audited instead of trusted.
3. **Speed and simplicity** — retrieval is SQLite + a local embedding; the
   teacher call only summarizes evidence the cheap layers already found.

Full deep-dive: [`docs/scam-detection.md`](docs/scam-detection.md)
## How the AI learns — teacher → student

- **Tier 1 (student-side, free)** — a local DistilBERT labels everything;
  only the low-confidence slice continues.
- **Tier 2 (teacher)** — Z.ai GLM-5.3-flash (primary, existing plan
  subscription) with an OpenRouter backup, quota-guarded: one structured
  JSON call per job, reasoning over the RAG evidence block.
- **Tier 3 (the goal)** — the student retrains nightly on teacher-verified
  labels and replaces the teacher only when it beats teacher agreement on
  held-out data.
- **Quality gate**: 20 golden cases (scam / clean / must-abstain / past
  incidents) block any change that degrades verdicts; every production
  misjudgment becomes a new regression case.
- **Status**: v1 trained (**F1 0.888 vs 0.575 baseline**); v2 trains nightly
  on the 185k-row corpus with the canonical vocabulary; promotion when gates
  clear — then labeling becomes free forever.

## How the data is handled (clean → label → train → score)

| Stage | What happens |
|---|---|
| Collect | Multi-source APIs + public ATS feeds + scraper → bi-daily run, ~260–360 new deduplicated UK rows |
| Clean | exact + embedding dedup (cosine) · UK-location filter · ghost/spam/harvest risk screen · **PII scrub** (emails/phones → placeholders before storage) |
| Label | rule tags free → teacher verifies with RAG evidence → append-only, schema-versioned shards on private storage |
| Train | nightly compaction → content-hash dedup → grouped splits (148k train / 18k val / 18k test, no leakage) → DistilBERT fine-tune, checkpoint-resumed |
| Score | **F1-macro** is the headline metric — the harmonic mean of precision and recall across all labels: "of all the tags the model claims and all the tags that truly exist, how often is it right on both counts" |
| Serve | verdicts become trust badges; every score is appended as the next training example |

## Reliability & ops (learned from real incidents)

- **Freshness watchdog** — if the served data goes stale, the pipeline
  re-runs itself; the Space restarts after every collection so the index is
  current (killed the "2-day stale frontend" class of bug).
- **A trailing-whitespace key** once silently routed every teacher call to
  the backup model — found via runtime logs, fixed, and covered by a
  **15-check automated verification suite** (zero fallback warnings since).
- **CI triggers only on files the deploy ships** — Actions minutes down ~60%;
  weekly dependency + image audits.
- **PII scrubbed before storage; fail-closed private-repo uploads** — privacy
  is a code gate, not a policy paragraph.

## Start here

| Read | If you want to know… |
|---|---|
| [`docs/core-summary.md`](docs/core-summary.md) | ⭐ **One-page summary of the whole AI system** — RAG, teacher→student, data handling, MCP |
| [`docs/scam-detection.md`](docs/scam-detection.md) | ⭐ **How the scam/fake-job detection actually works** — 4 layers, RAG retrieval design, strict-JSON verdicts |
| [`docs/teacher-student-loop.md`](docs/teacher-student-loop.md) | How the AI keeps getting smarter every night — the tiered teacher→student cascade |
| [`models/model-card-c1-jobtag.md`](models/model-card-c1-jobtag.md) | The tag classifier: F1 0.888 vs 0.575 baseline, 276 labels |
| [`models/model-card-trust-scorer.md`](models/model-card-trust-scorer.md) | The trust scorer: 5 flags, 0–100 score, evidence citations |
| [`docs/01-system-diagram.md`](docs/01-system-diagram.md) · [`02-data-flow.md`](docs/02-data-flow.md) · [`03-solution-architecture.md`](docs/03-solution-architecture.md) | The full system, layer by layer |
| [`docs/progress-log.md`](docs/progress-log.md) | The milestone log, newest last |
| [`docs/roadmap.md`](docs/roadmap.md) | What's shipped, what's next |

<!-- LIVE-STATUS:START -->
| Jobs data | Value |
|---|---|
| 🗄 Jobs in the full database | **11,330** (UK-deduplicated) |
| 🆕 New jobs collected (latest day) | **245** |
| 🏷 Sectors tracked | 13 |
| 🕒 Data last refreshed | 2026-12-04 |
| ♻️ Collection pipeline | healthy — last batch 12.1 h ago |

| 🧠 AI training corpus | 185,287 gated rows (148,470 train) · 18.5× the 10k minimum |
| 🛡 Scam screening | every listing passes rule + duplicate screening; RAG trust scoring live, labels accumulating toward student distillation |


**UK job market — live by sector**

| Sector | Jobs | 3-day | 7-day | Median £ | Top employers |
|---|---:|---:|---:|---:|---|
| Tech & IT | 76 | ▼ -325 (-81%) | ▲ +74 (+3700%) | £55,000 | Wayve, Speechmatics, UCL |
| Finance & Accounting | 3 | ▼ -491 (-99%) | ▲ +2 (+200%) | — | Theknotworldwide, Accountsiq, Trainline |
| Sales & Marketing | 2 | ▼ -515 (-100%) | ▲ +1 (+100%) | — | Amazon.com, Neara |
| Warehouse & Logistics | 1 | ▼ -333 (-100%) | ▲ +1 (+100%) | — | National Grid |
| Retail & Customer Service | 1 | ▼ -86 (-99%) | ▲ +1 (+100%) | £25,420 | Brave Path Clothing |
| Industrial & Manufacturing | 1 | ▼ -371 (-100%) | ＝ +0 (+0%) | — | Dexory |
| Admin & HR | 0 | ▼ -350 (-100%) | ＝ +0 (+0%) | — | — |
| Construction & Trades | 0 | ▼ -239 (-100%) | ＝ +0 (+0%) | — | — |
| Education | 0 | ▼ -411 (-100%) | ＝ +0 (+0%) | — | — |
| Engineering (non-IT) | 0 | ▼ -127 (-100%) | ＝ +0 (+0%) | — | — |
| Hospitality & Catering | 0 | ▼ -419 (-100%) | ＝ +0 (+0%) | — | — |
| Healthcare | 0 | ▼ -73 (-100%) | ＝ +0 (+0%) | — | — |
| Other | 161 | ▼ -5,310 (-97%) | ▲ +147 (+1050%) | £60,000 | Wayve, Linux Recruit, JPMorganChase |
| **All sectors** | **245** | — | — | — | — |
| *Snapshot* | *2026-12-04 15:48 UTC — auto-updates daily ~07:00 UTC* |
<!-- LIVE-STATUS:END -->


> Job counts come from the production catalog API of
> [jobs.ai-daily.uk](https://jobs.ai-daily.uk), fetched by a scheduled GitHub
> Action in this repo (no credentials). Training-corpus figures update with
> each compaction milestone.

## Related

- Implementation repo: `uklukie/uk-ai-job-hunter-dev` (private)

## License

Documentation and diagrams: [CC BY 4.0](LICENSE) — share and adapt with
attribution. No source code, data, or credentials are included in this repo.
