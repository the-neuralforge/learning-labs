# Learning Labs — Python, QA Automation, Machine Learning, AI & Cloud Engineering

A structured, 6-stage engineering repository containing hands-on practice drills, automated test suites, and milestone capstone projects across Python, QA/API Automation, Machine Learning, Generative & Agentic AI, and AWS Cloud.

---

## Repository & Portfolio Map

### 1. `learning-labs/` (This Repository — Stages 1–6 Practice & Capstones)
* **`dev-log.md`** — Daily build progress and debugging log.
* **`concepts-notes.md`** — Concise technical reference notes (QA, HTTP, SQL, ML, AI, AWS).
* **`stage1-python-basics/`** — Python 3, OOP, File I/O, CLI tooling, `httpx`, and `pytest` drills (`Micro-Projects #1–#5` + `Stage 1 Capstone`).
* **`stage2-fastapi-playwright/`** — FastAPI, PostgreSQL/SQL, Playwright browser automation, n8n webhooks, and GitHub Actions CI drills (`Micro-Drills #1–#4` → feeds into **Core Project A**).
* **`stage3-ml-tabular-lab/`** — NumPy, Pandas, feature engineering, leak-free `scikit-learn` pipelines, and XGBoost drills (`Micro-Drills #1–#3` + `Stage 3 Capstone`).
* **`stage4-agentic-mcp-lab/`** — LLM SDKs, Pydantic v2 structured outputs, LangGraph / PydanticAI agents, guardrails, and MCP server drills (`Micro-Drills #1–#3` + `Stage 4 Capstone`).
* **`stage5-hybrid-rag-lab/`** — Document chunking, embeddings, PostgreSQL (`pgvector`) + BM25 hybrid retrieval, reranking, and `EVALS.md` drills (`Micro-Drills #1–#3` + `Stage 5 Capstone`).
* **`stage6-aws-docker-lab/`** — Docker Compose, AWS EC2, RDS, S3, Lambda serverless triggers, IAM security, and FinOps cost-tracking drills (`Micro-Drills #1–#3` → feeds into **Core Project B**).

---

### 2. `checkout-release-guard/` (Separate Flagship Repository — Core Project A)
* **Automated E-Commerce / SaaS Release & Checkout Guard:** Live FastAPI + PostgreSQL dashboard with Playwright end-to-end checkout tests, GitHub Actions CI, automated webhook failure alerts, Swagger docs, and `SECURITY.md`.

### 3. `compliance-policy-agent/` (Separate Flagship Repository — Core Project B)
* **Autonomous Compliance & Policy Operations Agent on AWS:** Production serverless document pipeline (`AWS S3 + Lambda + RDS pgvector`) paired with a LangGraph/PydanticAI agent, MCP tool server, hybrid retrieval with inline citations, guardrails, `EVALS.md`, and an AWS FinOps cost report.

