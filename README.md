Learning Labs — Python, QA Automation, Applied & Agentic AI

A structured, 4-step engineering practice repository containing manual Python logic drills, automated API/E2E test suites, and applied AI prototypes across Python, QA Automation, Agentic AI, and Hybrid RAG.
Engineering Discipline: All Step 1 foundations (logic-drills/, 01-cli-tracker/ through 05-api-qa-tests/, and the CLI Capstone) are built 100% manually without AI code generation. AI coding tools are introduced from Step 2 onward strictly with line-by-line git diff audits logged in CONTEXT.md.

Repository & Portfolio Map


1. learning-labs/ (This Repository — Practice Drills & Micro-Projects)

• dev-log.md — Daily build progress, root cause analysis (RCA), and debugging log.
• concepts-notes.md — Concise technical cheat-sheets (Manual QA/SDLC, HTTP, SQL indexing, Guardrails, Hybrid RAG, Ragas/DeepEval).
• CONTEXT.md — AI tool usage boundaries and line-by-line git diff audit records.
• logic-drills/ — 50 manual Python logic programs covering string/JSON parsing, data structures, OOP, pathlib, csv, regex, and httpx (100% No-AI Code).
• Step 1 Micro-Projects & CLI Capstone (Python, CLI, HTTPX & Pytest):
	• 01-cli-tracker/ — Micro #1: UPI & Hostel Split-Expense Tracker.
	• 02-oop-manager/ — Micro #2: Lab Attendance & Marks Manager.
	• 03-file-cleaner/ — Micro #3: Server Error-Log Extractor & Cleaner.
	• 04-api-fetcher/ — Micro #4: Website Downtime & Latency Watchdog.
	• 05-api-qa-tests/ — Micro #5: Public REST API Contract QA Test Suite.
	• api-health-cli/ — Step 1 Capstone: Modular API Health & QA Monitor CLI (15+ passing pytest tests).
• Step 2 Practice Builds (FastAPI, PostgreSQL, Playwright, n8n & CI):
	• 06-qa-logger-api/ — FastAPI + Pydantic v2 + indexed PostgreSQL QA Run Logger API.
	• 07-playwright-e2e/ — Headless browser E2E checkout test suite using Page Object Model (POM).
	• 08-n8n-alert-bridge/ — Automated webhook failure alert router with retry logic.

2. checkout-release-guard/ (Separate Flagship Repository — Core Project A)

• Automated E-Commerce / SaaS Release & Checkout Guard: Live HTTPS FastAPI + PostgreSQL QA dashboard (/docs) paired with Playwright E2E browser checks, GitHub Actions CI badge, n8n failure alerts, and SECURITY.md.

3. compliance-policy-agent/ (Separate Flagship Repository — Core Project B)

• Autonomous Compliance & Policy Operations Agent: Production document QA & policy workflow powered by Hybrid RAG (PostgreSQL + pgvector HNSW + BM25 + reranking), bounded LangGraph / PydanticAI agent loops, MCP tool server, Input/Output Guardrails, Prompt Caching, Redis caching, Langfuse tracing, automated Ragas / DeepEval golden-dataset metrics (EVALS.md), SECURITY.md, and ARCHITECTURE.md.