# Learning Labs — QA Automation, Applied & Agentic AI Engineering

![Python 3.12+](https://shields.io)
![FastAPI](https://shields.io)
![Playwright](https://shields.io)
![Agentic AI](https://shields.io)
![AI Evals](https://shields.io)

**Production-focused engineering workspace for building, testing, evaluating, and shipping reliable software and Agentic AI systems.**

> **Engineering Standard & Code Authenticity:** Every foundational module (`logic-drills/`, `01-cli-tracker/` through `05-api-qa-tests/`, and `api-health-cli/`) is authored **100% manually without AI code generation** to build deep debugging and systems intuition. AI coding assistants are introduced from Step 2 onward strictly under **line-by-line `git diff` audits** documented in `CONTEXT.md`.

---

## Why Hire From This Portfolio (30-Second Recruiter Summary)

| Engineering Pillar | Concrete Production Proof in This Portfolio |
| :--- | :--- |
| **Zero-Flake QA & API Automation** | Automated `pytest` contract suites (`monkeypatch` failure mocks, `parametrize`), headless `Playwright` E2E suites (Page Object Model), `GitHub Actions` CI pipelines, and `n8n` instant failure alerting. |
| **Reliable Agentic AI & Hybrid RAG** | Bounded `LangGraph` / `PydanticAI` state machines with max-step caps, `MCP` tool servers, `PostgreSQL + pgvector` (HNSW + BM25 + cross-encoder reranking), and clickable inline citations. |
| **Empirical AI Evals & Cost Control** | Automated golden-dataset quality gates (`Ragas` / `DeepEval` faithfulness & relevance scores in `EVALS.md`), `Langfuse` token/latency tracing, Prompt & `Redis` caching, and dynamic model routing. |
| **Production Governance & Security** | Input/Output prompt-injection and PII guardrails, human-in-the-loop approval gates, root cause analysis (RCA) logs (`dev-log.md`), `SECURITY.md`, and `ARCHITECTURE.md`. |

---

## Flagship Production Repositories *(Start Here)*

For live deployments, architecture trade-offs, and verified evaluation benchmarks, inspect the two flagship repositories linked to this workspace:

| Repository | System Built | Core Stack & Verification Artifacts |
| :--- | :--- | :--- |
| **[`checkout-release-guard`](https://github.com)** *(Core Project A)* | **Automated E-Commerce / SaaS Release & Checkout Guard** — Prevents silent revenue loss from broken checkouts and webhooks. | Live HTTPS `FastAPI` + indexed `PostgreSQL` QA dashboard (`/docs`), `Playwright` E2E browser guard, `GitHub Actions` CI badge, `n8n` failure alerts, `CONTEXT.md`, and `SECURITY.md`. |
| **[`compliance-policy-agent`](https://github.com)** *(Core Project B)* | **Autonomous Compliance & Policy Operations Agent** — High-precision SOP retrieval with automated hallucination & security gates. | Hybrid RAG (`PostgreSQL + pgvector`), bounded `LangGraph` / `PydanticAI` + `MCP` agent, Guardrails, `Redis` & Prompt Caching, `Langfuse` traces, `EVALS.md` (`Ragas`/`DeepEval`), `SECURITY.md`, and `ARCHITECTURE.md`. |

---

## Repository Map (`learning-labs/`)

### Governance & Engineering Documentation
* **`dev-log.md`** — Daily build milestones, root cause analysis (RCA) summaries, and traceback debugging logs.
* **`concepts-notes.md`** — Concise technical references covering SDLC/STLC, HTTP contracts, SQL query optimization, AI guardrails, Hybrid RAG, and evaluation metrics.
* **`CONTEXT.md`** — AI usage boundaries and line-by-line `git diff` verification records.

### Step 1 — Python Core, CLI Tooling, HTTPX & Pytest *(100% Manual No-AI Code)*
* **`logic-drills/`** — 50 manual Python logic programs covering UPI/string parsing, native `json`/`csv` data pipelines, OOP, `@dataclass`, `pathlib`, regex PII redaction, and `asyncio`/`httpx`.
* **`01-cli-tracker/`** — *Micro #1:* UPI & Hostel Split-Expense Auditor (duplicate transaction detection and net-balance settlement).
* **`02-oop-manager/`** — *Micro #2:* College Lab Attendance & Defaulter Tracker (OOP state modeling and safe `with` File I/O).
* **`03-file-cleaner/`** — *Micro #3:* Server Error-Log Extractor & Cleaner (`Path.rglob()`, structured CSV/JSON reports, and audit logs).
* **`04-api-fetcher/`** — *Micro #4:* Website Downtime & Latency Watchdog (async `httpx` latency measurement and timeout handling).
* **`05-api-qa-tests/`** — *Micro #5:* Public REST API Contract QA Suite (status code assertions, JSON schema validation, and `monkeypatch` failure mocks).
* **`api-health-cli/`** — **Step 1 Capstone:** Modular API Health & QA Monitor CLI (`uv` + `argparse` + `httpx` + 15+ passing `pytest` tests).

### Step 2 — Backend APIs, PostgreSQL, Playwright, Webhooks & CI
* **`06-qa-logger-api/`** — *Build #2A:* `FastAPI` + `Pydantic v2` + indexed `PostgreSQL` QA Run Logger API with JWT/API-key authentication and rate limiting.
* **`07-playwright-e2e/`** — *Build #2B:* Headless `Playwright` E2E browser checkout suite using Page Object Model (POM) and failure trace capture.
* **`08-n8n-alert-bridge/`** — *Build #2C:* Event-driven `n8n` webhook failure alert router with structured JSON payload handling and retry logic.

### Steps 3 & 4 — Agentic AI, Hybrid RAG, Evals & Container Deployment
* **`step3-agentic-rag-lab/`** — Bounded `LangGraph` / `PydanticAI` tool-calling loops, `MCP` servers, `pgvector` Hybrid RAG, Prompt Caching, `Langfuse` tracing, and `Ragas` / `DeepEval` benchmarks.
* **`step4-deploy-caching-lab/`** — Multi-container `Docker Compose` setups, `Redis` response caching, HTTPS/SSL reverse-proxy configurations, and API token-budget alerts.

### Steps 5 & 6 — Production LLMOps & Enterprise AI Architecture
* **`steps5-6-llmops-arch-lab/`** — Automated CI/CD `Ragas` / `DeepEval` quality gates, `Redis` semantic caching, dynamic model routing, RBAC and PII redaction pipelines, and selective `LoRA` / `QLoRA` domain adaptation.

---

## Quick Local Verification (`uv`)

```bash
git clone https://github.com/the-neuralforge/learning-labs.git
cd learning-labs
uv sync
uv run pytest
```
