# Shopify AI Assistant

**English** | [简体中文](README.md)

[![CI](https://github.com/Kingfangpeng/shopify-ai-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/Kingfangpeng/shopify-ai-assistant/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B.svg)](LICENSE)
![Python](https://img.shields.io/badge/Python-3.11--3.13-3776AB?logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-18-149ECA?logo=react&logoColor=white)
![Shopify](https://img.shields.io/badge/Shopify_Admin_GraphQL-2026--07-7AB55C?logo=shopify&logoColor=white)

A local-first, read-only, auditable AI operations agent for Shopify merchants. Instead of blindly passing business questions to an LLM, it resolves user intent first and queries verified data sources through controlled tools. Complex questions can escalate into a Planner → Executor → Replanner loop to produce evidence-backed operations reports.

> Built as a single-machine engineering showcase focused on agent orchestration, Shopify GraphQL integration, RAG lifecycle management, local authentication security, and explainable UI. It binds to localhost only by default and never substitutes mock data for real store metrics.

![Deep Analysis Agent Demo](docs/assets/deep-analysis.png)

## Highlights

- **Semantic-first tool routing**: The LLM outputs a plan constrained by a Pydantic schema, while the server enforces a read-only tool allowlist, call limits, and route types—never allowing arbitrary GraphQL synthesis or execution.
- **Multi-step agent loop**: Built with LangGraph (`Planner → Executor → Replanner`), displaying the initial plan, execution steps, replanning decisions, and final report with full persistence across page refreshes.
- **17 read-only Shopify tools**: Covers orders, period-over-period comparisons, products, inventory, customers, refunds, discounts, abandoned checkouts, order line items, plus ShopifyQL analytics for traffic, referrers, landing pages, devices, geography, search, and Web performance.
- **Accuracy-focused business layer**: Parses date ranges in the store's IANA timezone; standardizes currency, pagination, rate-limit handling, permission errors, and source attribution; formats single-metric answers deterministically so the LLM cannot alter numbers.
- **Local RAG & safe document lifecycle**: Validates UTF-8 encoding, file size, and extensions; deduplicates via SHA-256; preserves previous versions on failed re-indexing; runs vector search on Milvus with a 7-day recycle bin and restore flow. Uploaded documents are always treated as untrusted data and never injected into the system prompt.
- **Complete local security baseline**: Argon2id password hashing, opaque `HttpOnly` / `SameSite=Strict` cookies, server-side sessions, CSRF protection, `Origin`/`Host` validation, login rate limiting, security headers, and audit events.
- **Production-ready operator UI**: Per-turn model selector, SSE streaming, visible tool traces, data source badges, stop/retry controls, persisted conversations, and responsive desktop/mobile layouts.

## Core Walkthroughs

### 1. Plan, Execute, Inspect, and Replan

Complex merchant questions can explicitly enter **Deep Analysis** mode. The UI renders an auditable task summary rather than raw hidden chain-of-thought, and only read-only tools are registered throughout the workflow.

### 2. Single-Admin Local Authentication

Admin passwords are stored exclusively as Argon2id hashes. Browsers receive only opaque `HttpOnly` cookies, while the server stores hashed session tokens.

![Local Secure Login](docs/assets/login-security.png)

### 3. Safe Knowledge Base Lifecycle

Inspect actual text chunks after upload; deleted files move to a 7-day recycle bin and re-index on restore. API endpoints accept only server-managed document IDs—never arbitrary local file paths.

![Knowledge Base Lifecycle](docs/assets/knowledge-lifecycle.png)

### 4. Visible Connections, Scopes, and Residual Risks

The settings page returns non-sensitive status only, summarizing Shopify API version, granted scopes, LLM/Embedding configuration, SQLite, Milvus, and local security caveats without exposing tokens or API keys to the browser.

![Settings and Connection Status](docs/assets/settings-and-connections.png)

## Architecture

```mermaid
flowchart LR
    UI["React Operator Console"] -->|Cookie + CSRF / SSE| API["FastAPI API"]
    API --> AUTH["Auth & Audit"]
    AUTH --> DB[("SQLite")]
    API --> CHAT["Standard Chat Orchestration"]
    CHAT --> SEM["Semantic Planner"]
    SEM --> GUARD["Schema + Read-Only Allowlist"]
    GUARD --> SHOP["Shopify Service Layer"]
    SHOP --> ADMIN["Admin GraphQL / ShopifyQL"]
    CHAT --> RAG["RAG Service"]
    RAG --> VEC[("Milvus")]
    RAG --> EMB["Ollama Embedding"]
    API --> OPS["LangGraph Deep Analysis"]
    OPS --> PLAN["Planner"]
    PLAN --> EXEC["Executor"]
    EXEC --> REPLAN["Replanner"]
    REPLAN -->|Continue| EXEC
    REPLAN -->|Sufficient| REPORT["Final Report"]
    API --> DB
```

Key boundaries: the Shopify Client handles transport, pagination, and throttling only; Services handle business aggregation; Tools act solely as thin agent adapters. SQLite stores users, conversations, and document metadata; Milvus stores vectors only; the upload directory stores raw source files.

## Shopify Capabilities

| Category | Read-Only Capabilities | Data Interface |
| --- | --- | --- |
| Operations | Order summary, two-period comparison, order list | Admin GraphQL |
| Products | Product performance, inventory & low-stock alerts | Admin GraphQL |
| Customers | New vs. returning customers, repeat purchase rate, country breakdown | Admin GraphQL |
| Post-Sales & Marketing | Refunds, discounts, abandoned checkouts | Admin GraphQL |
| Store Analytics | Traffic overview, time series, referrers, landing pages, devices, geography, search, Web performance | ShopifyQL |

The Shopify Admin API version is pinned to `2026-07` instead of floating `latest`. Minimum required scopes are `read_orders`, `read_products`, `read_inventory`, `read_customers`, `read_discounts`, and `read_reports` (plus `read_all_orders` for orders older than 60 days). ShopifyQL Analytics requires the store and app to have reporting and protected customer data access.

## Tech Stack

- **Backend**: Python, FastAPI, LangChain, LangGraph, Pydantic, httpx
- **Storage**: SQLAlchemy, Alembic, SQLite, Milvus, MinIO
- **Models**: OpenAI-compatible APIs, local Ollama chat models, and Ollama embeddings
- **Frontend**: React, Vite, React Router, React Markdown, self-hosted IBM Plex fonts
- **Quality & Security**: pytest, Vitest, Playwright, pip-audit, npm audit, Gitleaks, GitHub Actions

## Local Setup

### Prerequisites

- Python 3.11–3.13
- Node.js 22+
- Docker Desktop (required for Milvus knowledge base)
- Ollama (required when using local LLM or local embeddings)

### Windows

```powershell
Copy-Item .env.example .env
py -m pip install --user uv
py -m uv sync --group dev
Set-Location frontend
npm ci
Set-Location ..
docker compose -f vector-database.yml up -d
.\.venv\Scripts\alembic.exe upgrade head
.\.venv\Scripts\python.exe -m app.cli create-admin --username admin
.\start-windows.bat
```

Open `http://127.0.0.1:9901`. On Linux/macOS, run `./start.sh`. The application binds strictly to `127.0.0.1` by default—do not expose it directly to the public internet.

### Local-First Setup with Ollama

Edit `.env` in the repository root:

```dotenv
LLM_API_BASE=http://127.0.0.1:11434/v1
LLM_API_KEY=ollama-local
LLM_MODEL=qwen3.5:9b
RAG_MODEL=qwen3.5:9b
OLLAMA_BASE_URL=http://127.0.0.1:11434
OLLAMA_EMBEDDING_MODEL=nomic-embed-text:latest
EMBEDDING_DIMENSIONS=768
```

Save and restart the app. The chat console reads available models from your OpenAI-compatible endpoint so you can switch models per turn while keeping API keys strictly server-side.

### Connecting Shopify

Create a read-only Custom App in Shopify Admin and fill in `.env`:

```dotenv
SHOPIFY_STORE_DOMAIN=your-store.myshopify.com
SHOPIFY_ACCESS_TOKEN=replace-with-read-only-token
SHOPIFY_API_VERSION=2026-07
SHOPIFY_DEMO_MODE=false
```

Without real credentials, tools explicitly report a disconnected state. Synthetic demo data (`source=demo`) is returned only when `SHOPIFY_DEMO_MODE=true` is set explicitly.

## Conversation Modes

- **Standard Q&A**: The model parses intent into a structured route; after server validation, it invokes 0–4 read-only tools. Ideal for quick operational checks like "How many orders came in today?", "Which products sold best?", or "Where are visitors coming from?"
- **Deep Analysis**: Explicitly enters the multi-step LangGraph loop for complex merchant diagnostics (e.g., "Analyze the last 7 days of performance across orders, products, and refunds and suggest actions"). Defaults to at most 8 steps, 3 replans, and a 300-second total budget.

Stopping Deep Analysis, switching sessions, or leaving the page cancels the active stream and records the interrupted state; background continuation and checkpoint resume are out of scope in the current version.

## Testing & Security Checks

```powershell
.\.venv\Scripts\pytest.exe tests\backend -q
.\.venv\Scripts\pip-audit.exe
Set-Location frontend
npm test
npm run build
npm run test:e2e
npm audit --audit-level=moderate
```

CI also scans full Git history for leaked secrets. Automated tests run against isolated services and synthetic fixtures without contacting live Shopify stores, Milvus, or external LLM providers.

An optional live-model compatibility smoke test incurs real API usage while still relying on synthetic store data:

```powershell
.\.venv\Scripts\python.exe -X utf8 scripts/smoke_ops_model.py --model deepseek-v4-flash
```

## Project Structure

```text
app/
  agent/                    Semantic routing & Planner/Executor/Replanner
  api/                      HTTP/SSE routes, auth & error mapping
  auth/                     Password hashing, sessions, CSRF, rate limiting
  db/                       SQLite models, migrations & repositories
  integrations/shopify/     GraphQL client, queries & aggregation services
  services/                 Chat, knowledge base & agent orchestration
  tools/                    Read-only LangChain tool adapters
frontend/src/               React operator console
tests/                      Backend, frontend & E2E tests
```

Additional documentation (in Chinese): architecture trade-offs in [PLAN.md](PLAN.md), Deep Analysis design in [docs/plans/2026-09-04-deep-analysis-design.md](docs/plans/2026-09-04-deep-analysis-design.md), DeepSeek Flash semantic routing evaluation in [docs/FLASH_EVALUATION.md](docs/FLASH_EVALUATION.md), and project summary notes in [docs/resume-project.md](docs/resume-project.md).

## Scope & Limitations

- Designed for a single machine, single admin, and single Shopify store—not multi-tenant SaaS.
- All Shopify tools are strictly read-only; the app never creates orders, mutates inventory, or manages ad campaigns.
- Facebook and Google Ads integrations are not connected and remain disabled by default.
- Milvus runs without built-in authentication, though ports bind strictly to `127.0.0.1` (other local processes may still access it).
- SQLite databases, uploaded files, and vectors are not encrypted at the application layer and rely on OS account isolation plus full-disk encryption (e.g., BitLocker / FileVault).

## License

This project is licensed under the [MIT License](LICENSE).
