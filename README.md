# UK AI Job Hunter — How We Built an AI Job Platform (Plain-English Guide)

> A non-technical overview of the system: how it makes RAG, why we need RAG, and how it
> was built end-to-end with AI coding agents across two AI model platforms.

## System architecture

```mermaid
flowchart LR
    subgraph COLLECT["📥 Daily Collection"]
        API["Public Job APIs"]
        SCR["Web Scrapers"]
    end

    subgraph CORE["🧠 AI Core"]
        DEDUP["Dedup &<br/>Risk Engine"]
        RAG["RAG Pipeline<br/>Retriever + Embeddings"]
        TEACHER["LLM Teacher<br/>(Z.ai GLM)"]
        STUDENT["Student Models<br/>(DistilBERT · Ghost Predictor<br/>0.98 precision)"]
        GATE{"🛡 Golden Gate<br/>20/20 test cases"}
    end

    subgraph SERVE["🚀 Serving Layer"]
        API2["Production API<br/>jobs.ai-daily.uk"]
        MCP["MCP Server<br/>5 AI tools"]
    end

    subgraph USERS["👥 Users"]
        WEB["Website &<br/>AI Chat"]
        EXT["Chrome Extension<br/>(JobGuard)<br/>Safe / Risky / High-risk"]
    end

    LOOP["🔁 Learning Loop:<br/>traffic → labeled examples →<br/>student retraining → gate → promote"]

    API --> DEDUP
    SCR --> DEDUP
    DEDUP --> RAG
    RAG --> TEACHER
    TEACHER -->|weak labels| STUDENT
    STUDENT --> GATE
    GATE -->|pass: promote| API2
    API2 --> MCP
    API2 --> WEB
    API2 --> EXT
    WEB -.-> LOOP
    EXT -.-> LOOP
    LOOP -.-> STUDENT
```

## Live on the Chrome Web Store

![JobGuard on the Chrome Web Store](docs/screenshots/jobguard-webstore.png)

**[JobGuard — UK job scam & ghost checker](https://chromewebstore.google.com/detail/jobguard-%E2%80%94-uk-job-scam-gh/mjbjflljmloegenkoejhelalkjplflnn)**

## Product tour — every feature, live

| Feature | What you see |
|---|---|
| **Home — live market** | ![Home](docs/screenshots/feature-landing.png) |
| **Market — live UK jobs map** | ![Market map](docs/screenshots/feature-market.png) |
| **Ask — grounded RAG chat** | ![Ask](docs/screenshots/feature-ask.png) |
| **MCP server & API** | ![MCP](docs/screenshots/feature-mcp.png) |
| **JobGuard extension** | ![Extension](docs/screenshots/feature-extension.png) |
| **How it works — pipeline** | ![How it works](docs/screenshots/feature-how-it-works.png) |
| **Transparency — what we flagged** | ![Transparency](docs/screenshots/feature-transparency.png) |

## How the system works & what each part gives you

| Component | What it is (plain English) | Benefit |
|---|---|---|
| **Daily collection pipeline** | Every day, job listings are pulled automatically from public job APIs and web scrapers | Always-fresh UK job data, no manual work — multiple runs/day, fully automated |
| **Dedup & risk engine** | Removes duplicate listings and checks each for scam / "ghost job" signs | You only see real, unique jobs — scam protection built in |
| **RAG (Retrieval-Augmented Generation)** | Before answering, the AI first *retrieves* matching jobs from our own database, then answers grounded in those listings with links | Answers cite real jobs instead of making things up — trustworthy results |
| **Golden gate** | ~20 fixed real-world test cases (known scams, genuine jobs, edge cases); a change ships only at 20/20 | Quality is proven before release, never guessed — no bad model reaches users |
| **Student models** | Small, cheap local models (DistilBERT tagger; ghost predictor at 0.98 precision) trained on the big "teacher" model's examples | Routine work costs ~nothing; expensive AI only used for hard cases |
| **Token estimation** | We measured the project's AI "context" footprint (~215k tokens) and budget each session's model choice around it | AI coding sessions never run out of memory mid-task; efficient, predictable costs |
| **Smart summary (PROGRESS.md)** | One living document: what's done, what's next, what broke — read by every AI session first | Continuous weeks-long development across sessions, like a perfect team handover |
| **MCP server** | 5 tools exposed via Model Context Protocol | Any AI assistant (Claude, etc.) can search jobs, score risk, fetch stats directly |
| **Trial API keys** | Self-serve registration with daily quotas | Partners can try the platform instantly, no sales call |

## How it was built with AI coding

| Method | What I did | Benefit |
|---|---|---|
| **AI coding agents** | Directed AI coding tools (Cline / Roo Code / Claude Code) to write, test and deploy the code | Built far faster than hand-coding, at near-zero developer cost |
| **Two AI platforms** | **OpenRouter** (free models for daily agent runs) + **Z.ai GLM** (teacher model for job-risk judgment) | Best model for each job; running costs kept close to $0 |
| **Structured docs** | CORE.md, PROGRESS.md, phase plans guide every AI session | Any AI model can resume work instantly — no knowledge lost between sessions |

## 🧩 AI models powering the JobGuard Chrome extension

| Model | Role in the extension | Benefit |
|---|---|---|
| **Ghost predictor** (student model, TF-IDF + logistic regression, 0.98 precision) | Scores each listing for "ghost job" / dead-posting probability | Warns you before you apply to a listing that's likely dead or fake |
| **Scam keyword & rule engine** (deterministic) | Instant checks for classic scam patterns (fees, contact-only listings, too-good claims) | Zero-latency red flags, works even before the model responds |
| **DistilBERT job-tagger** (student model) | Understands what kind of job each listing is | Better matching and context for the risk verdict |
| **Z.ai GLM teacher** (large LLM, escalation only) | Reviews only uncertain or high-risk cases flagged by the students | Big-model judgment where it matters — without slowing down or costing on every page |
| **Golden gate evaluation** | All model updates pass the 20/20 test suite before reaching the extension | Badge verdicts you can trust stay trustworthy |

## Business value

| Value | Why it matters |
|---|---|
| **Faster job discovery** | Warm searches answer in seconds from our own index |
| **Scam protection** | Ghost-job predictor (0.98 precision) + extension badges protect job-seekers |
| **Near-zero running costs** | Student models + free-model tiers keep compute bills minimal |
| **Self-improving system** | Daily traffic feeds the learning loop — the platform gets smarter every week |
| **Multiple revenue surfaces** | Website, MCP API access, trial keys, and a Chrome Web Store product |

## Use it

| Surface | URL | Auth |
|---|---|---|
| Web app | https://jobs.ai-daily.uk | none |
| Ask the market (chat) | https://jobs.ai-daily.uk/#/ask | none — 20 questions/day |
| MCP server (5 tools) | `https://api01.ai-daily.uk/mcp` | read tools open |
| REST: tag a job | `POST /api/v1/product/tag-job` | `X-API-Key` |
| REST: trust score | `POST /api/v1/product/score` | `X-API-Key` |
| Chrome extension | [Chrome Web Store](https://chromewebstore.google.com/detail/jobguard-%E2%80%94-uk-job-scam-gh/mjbjflljmloegenkoejhelalkjplflnn) | none |

## Docs

- [`docs/core-summary.md`](docs/core-summary.md) — the whole system, one page
- [`docs/rag-llm-system.md`](docs/rag-llm-system.md) — RAG pipeline, teacher cascade, measured performance
- [`docs/progress-log.md`](docs/progress-log.md) — weekly live-metric reviews

## Contact

jobs@ai-daily.uk
