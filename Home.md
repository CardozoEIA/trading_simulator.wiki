<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Market Navigator AI — Wiki</h1>
<p>Market Navigator AI is an educational web platform where students backtest trading strategies on historical S&amp;P 500 data and learn <strong>why</strong> each simulated decision happened, guided by a system of AI agents. It never connects to a broker, executes real orders or moves real money.</p>

  |  
-- | --
Team | Team 6 — Market Navigator AI
Members | Santiago Cardozo · Lucas Henao · Luciano Jaramillo
Institution | Universidad EIA — Systems Engineering, 7th semester
Live app | Frontend: https://tradingsimulator-delta.vercel.app/ · API: https://trading-simulator-papr.onrender.com/ (Swagger)
Repository | https://github.com/CardozoEIA/trading_simulator
Product backlog | GitHub Projects: https://github.com/users/CardozoEIA/projects/1/views/2


<blockquote>
<p>This wiki documents stable technical and conceptual information. The backlog itself lives in GitHub Projects. When the architecture or conventions change, update this page.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># Market Navigator AI — Wiki

Market Navigator AI is an educational web platform where students backtest trading strategies on historical S&P 500 data and learn **why** each simulated decision happened, guided by a system of AI agents. It never connects to a broker, executes real orders or moves real money.

| | |
|---|---|
| **Team** | Team 6 — Market Navigator AI |
| **Members** | Santiago Cardozo · Lucas Henao · Luciano Jaramillo |
| **Institution** | Universidad EIA — Systems Engineering, 7th semester |
| **Live app** | Frontend: <https://tradingsimulator-delta.vercel.app/> · API: <https://trading-simulator-papr.onrender.com/> ([[Swagger](https://trading-simulator-papr.onrender.com/docs)](https://trading-simulator-papr.onrender.com/docs)) |
| **Repository** | <https://github.com/CardozoEIA/trading_simulator> |
| **Product backlog** | GitHub Projects: <https://github.com/users/CardozoEIA/projects/1/views/2> |

## Table of Contents

- [[Problem](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#problem)](#problem)
- [[Product Vision](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#product-vision)](#product-vision)
- [[Product Goal](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#product-goal)](#product-goal)
- [[Sprint Goals](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#sprint-goals)](#sprint-goals)
- [[Last Sprint (Sprint 7)](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#last-sprint-sprint-7)](#last-sprint-sprint-7)
- [[Architecture](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#architecture)](#architecture)
- [[How the Agents Work](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#how-the-agents-work)](#how-the-agents-work)
- [[Technology Stack](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#technology-stack)](#technology-stack)
- [[Repository Structure](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#repository-structure)](#repository-structure)
- [[Local Setup](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#local-setup)](#local-setup)
- [[Environment Variables](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#environment-variables)](#environment-variables)
- [[Data Model](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#data-model)](#data-model)
- [[Trading Strategies](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#trading-strategies)](#trading-strategies)
- [[Quality and Evaluation](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#quality-and-evaluation)](#quality-and-evaluation)
- [[Known Limitations](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#known-limitations)](#known-limitations)
- [[Future Work](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#future-work)](#future-work)
- [[Development Conventions](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#development-conventions)](#development-conventions)
- [[Git and Branching Workflow](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#git-and-branching-workflow)](#git-and-branching-workflow)
- [[Definition of Done](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#definition-of-done)](#definition-of-done)
- [[Domain Glossary](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#domain-glossary)](#domain-glossary)
- [[Links and Required Material](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#links-and-required-material)](#links-and-required-material)

---

## Problem

Students who want to learn trading have two poor options:

- **Practice with real money**, and risk losing it while they are still learning.
- **Use a generic backtesting tool**, which shows results (a final return, a list of trades) but does not explain **why** each buy or sell happened, how risk limits affected the run, or whether the strategy was actually better than doing nothing.

The result is that students see numbers without understanding the reasoning behind them.

**Market Navigator AI** gives students a risk-free environment to test systematic strategies on real historical data, together with AI agents that explain every decision using only the data of the student's own simulation.

---

## Product Vision

A student configures a simulation; the system processes historical market data chronologically without executing real transactions; and the agents help the student understand what happened.

The simulation flow is:

1. Select the asset (S&P 500) and the historical period.
2. Configure the initial capital and one or more strategies — with the form or by **describing the simulation in plain language**.
3. Configure the risk limits (stop-loss, maximum position size, maximum drawdown) and confirm.
4. The engine applies the strategies day by day, the risk manager evaluates every decision, and accepted decisions become virtual trades in a simulated portfolio. The run stops automatically if the maximum drawdown is reached.
5. Review the results: equity curve with every trade, performance metrics, comparison with buy & hold and the **highlights** the agent surfaces automatically.
6. Talk to the agents: explain a specific decision, compare two runs, try a **what-if** with a different risk limit, generate a **report**, or ask questions about the student's own documents.

### Decision Context

Every decision is stored with the context that was available at that moment: price, technical indicators, strategy signals and the risk rule that accepted or rejected it. Explanations are built only from that recorded context, never from information outside the simulation.

---

## Product Goal

Deliver a fully working end-to-end trading simulation platform — from configuration through execution to AI agents that explain the resulting decisions — so that students can run and understand systematic S&P 500 trading strategies on historical data without any real trades or capital at risk.

---

## Sprint Goals

| Sprint | Goal | User stories |
|---|---|---|
| 1 | Produce the initial product backlog for Market Navigator AI, breaking the course project down into epics and user stories with acceptance criteria, priorities and estimates to guide the following sprints. | Backlog |
| 2 | Enable students to create an account, sign in securely, and configure the asset and historical period for their first simulation — establishing the authentication foundation and the entry point of the simulation workflow. | US-01, US-02, US-03 |
| 3 | Enable students to fully configure a simulation — capital, strategy, and risk limits — review it in a single confirmation step, and launch it while tracking its execution status in real time. | US-04, US-05, US-06, US-07 |
| 4 | Enable the platform to process historical market data, run a trading strategy deterministically against it, convert its decisions into simulated trades while enforcing the configured risk limits, and make every decision and trade fully traceable for later review. | US-08, US-09, US-10, US-11, US-12 |
| 5 | Enable the simulation engine to enforce risk limits end-to-end, surface a first results view on top of the executed simulation, and lay the technical-signal groundwork the AI agent needs, while beginning work on the agent itself. | US-13, US-14, US-19, US-20 |
| 6 | Turn the results of a simulation into a complete, explorable analysis: show how the capital evolved, standard performance metrics and a buy & hold benchmark, let students revisit any past simulation, and evolve the AI agent from one-shot explanations into a conversational, persistent and proactive assistant that highlights what matters in each run. | US-15, US-16, US-17, US-18, US-22, US-25, US-26 |
| 7 | Make the AI agent a trustworthy tutor that can also act on the student's behalf: ground its answers in a knowledge base built from the student's own documents, show the sources behind its answers, compare the student's own simulations, produce a shareable report of a run, and let the student explore what-if scenarios or set up a new simulation in natural language, always confirming before anything runs — and deliver the whole platform containerized and deployed to the cloud. | US-21, US-23, US-24, US-27 to US-36 |

---

## Last Sprint (Sprint 7)

| ID | User story | Status |
|---|---|---|
| US-21 | As a student, I want to create and save my own strategies from a base strategy and validated parameters so that I can test my own ideas | Done |
| US-23 | As a student, I want each day labelled with its market regime (trending, range-bound, high volatility) so that I can see the context of every decision | Done |
| US-24 | As a student, I want several strategies blended with weights that depend on the market regime so that I can see how each one contributed to a decision | Done |
| US-27 | As a student, I want to ask the agent to compare two of my past simulations so that I can understand which configuration performed better and why | Done |
| US-28 | As a student, I want to ask the agent to re-evaluate a simulation with a changed parameter so that I can explore alternatives conversationally | Done |
| US-29 | As a student, I want to set up a simulation by describing it in natural language so that I can configure it without filling every field by hand | Done |
| US-30 | As a student, I want to ask the agent questions about my knowledge base, answered only from the documents it contains, so that I get grounded answers and never invented ones | Done |
| US-31 | As a student, I want to see which data the agent used for each explanation so that I can trust it is not inventing anything | Done |
| US-32 | As a student, I want the agent to generate a shareable summary report of a simulation so that I can review or submit it | Done |
| US-33 | As a student, I want to upload documents (PDF, DOCX, TXT, Markdown, CSV) so that the agent can answer questions about my own material | Done |
| US-34 | As a student, I want to see and delete my uploaded documents so that I control what the agent knows | Done |
| US-35 | As a team, we want the backend and the frontend containerized and deployed to the cloud so that anyone can use the application through public URLs | Done |
| US-36 | As a team, we want the repository and the delivery material complete so that the work can be evaluated | Done |

Also delivered in this sprint, outside the stories: deleting one or several simulations from the history, a reorganized results page, an on-topic guard for every agent (questions unrelated to trading or the student's simulations get a fixed reply), optional Langfuse tracing, the agent and architecture diagrams generated from the code, and a self-verification step with a stored trace for every explanation (US-31).

---

## Architecture

![[Market Navigator AI system architecture](https://raw.githubusercontent.com/CardozoEIA/trading_simulator/main/docs/architecture.png)](https://raw.githubusercontent.com/CardozoEIA/trading_simulator/main/docs/architecture.png)

```mermaid
flowchart LR
    U[Student / browser] -->|HTTPS| FE[Angular 20 SPA<br/>Vercel]
    FE -->|REST + JWT · SSE| API[FastAPI backend + LangGraph agents<br/>Render · Docker]
    API -->|validate JWT| SA[(Supabase Auth)]
    API -->|SQL / RPC · LangGraph checkpoints| DB[(Supabase Postgres<br/>+ pgvector)]
    API -->|chat + embeddings<br/>Cloudflare Tunnel| OL[Ollama on a team machine<br/>qwen2.5:7b · nomic-embed-text]
    YF[Yahoo Finance · yfinance<br/>one-time ingestion] -->|historical_data| DB
    API -.->|optional traces| LF[Langfuse<br/>self-hosted]
```

### Layers

- **Frontend — Angular 20 on Vercel.** User interface only: authentication, simulation setup, risk configuration, status and results (equity chart with lightweight-charts, metrics, benchmark, highlights), history and comparison, agent chat with streaming, reports, and the knowledge base. It talks to the backend through REST with a JWT and never accesses the database directly.
- **Backend — FastAPI (Python) in Docker on Render.** Three parts:
  - **API modules** (`app/modules/`): one package per feature, `routes → service`. Every protected route requires a valid JWT and every query is scoped to the authenticated user.
  - **Simulation engine** (`app/services/`): historical data, indicators, strategies (built-in and custom) with a threshold engine, a walk-forward market regime classifier, a regime-weighted ensemble, risk manager, virtual portfolio, equity curve and buy & hold benchmark. Deterministic and reproducible.
  - **AI agents** (`app/agents/`): 8 LangGraph graphs (see [[How the Agents Work](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#how-the-agents-work)](#how-the-agents-work)).
- **Data — Supabase.** Supabase Auth for accounts and JWT; PostgreSQL for configurations, simulations, decisions, trades, signals, equity curves, insights, custom strategies, market regimes, agent traces and the agents' memory; **pgvector** for the document embeddings used by the knowledge agent. Row-level security isolates each user's data.
- **Local AI model — Ollama on a team machine.** `qwen2.5:7b` (reasoning, tool calling, JSON routing, writing) and `nomic-embed-text` (embeddings). It is reached from Render through a **Cloudflare Tunnel**, so there is no paid AI API and the data does not go to a third-party model provider.
- **Market data — Yahoo Finance (yfinance).** A one-time ingestion script loads S&P 500 history into `historical_data`; simulations never call an external API at run time.
- **Observability — Langfuse (optional, self-hosted).** Traces of every agent run: nodes executed, model calls and tool calls with inputs and outputs.

Rule of dependencies in the backend: `routes → service → agents / vectorstore / services → Supabase`. Routes never touch the database directly. More detail: [`[docs/architecture.md](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/architecture.md)`](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/architecture.md).

---

## How the Agents Work

![[How the agents work](https://raw.githubusercontent.com/CardozoEIA/trading_simulator/main/docs/agents/graphs/overview.png)](https://raw.githubusercontent.com/CardozoEIA/trading_simulator/main/docs/agents/graphs/overview.png)

The agentic part of the platform is a set of **8 LangGraph graphs** that share one local model. Each one is started by a specific action of the student (or by an event), and some reuse others.

```mermaid
flowchart TB
    T1(["Explain button"]) --> EXP
    T2(["Simulation finishes"]) --> INS
    T3(["Chat question"]) --> SUP
    T4(["Compare in History"]) --> CMP
    T5(["Generate report"]) --> REP
    T6(["Describe a simulation"]) --> SET
    T7(["Knowledge question"]) --> KNO

    EXP["<b>explain</b><br/>agent ⇄ tools (ReAct)"]
    INS["<b>insights</b><br/>gather_facts → explain → verify"]
    SUP{"<b>chat supervisor</b><br/>router → JSON route"}
    CMP["<b>compare</b><br/>fetch_a ∥ fetch_b → diff<br/>→ explain → verify"]
    REP["<b>report</b><br/>gather_facts → write → verify"]
    SET["<b>setup</b><br/>extract → validate<br/>→ ask_missing | propose"]
    KNO["<b>knowledge (RAG)</b><br/>validate_intent → retrieve → grade<br/>→ generate | refuse → save_history"]

    SUP -->|a specific day| EXP
    SUP -->|overview| SUM["insights_agent<br/>highlights summary"]
    SUP -->|vs buy &amp; hold| ANS["answer"]
    SUP -->|what is X?| CON["conceptual_agent<br/>glossary + memory"]
    SUP -->|compare runs| CMP
    SUP -->|try another risk limit| PROP["propose_change<br/>proposal + plan"]
    SUP -->|"off-topic · unclear"| FIX["off_topic · clarify<br/>fixed reply"]

    PROP --> H1{{"Student presses<br/>Run what-if"}}
    H1 --> WI["<b>what-if</b><br/>load → copy → run<br/>→ compare | fallback"]
    WI -->|original vs copy| CMP
    SET --> H2{{"Student presses<br/>Use these values"}}
    H2 --> FORM["Normal setup steps<br/>config → risk → confirm"]
```

| Agent | Story | What it does | Agentic pattern | Main tools / data |
|---|---|---|---|---|
| **explain** | US-20 | Explains the decision of one day. The model chooses which tools to call until it has what it needs. | Tool calling / ReAct | `get_price`, `get_decision`, `get_indicators`, `get_risk_config`, `get_market_regime`, `get_ensemble_breakdown` |
| **chat** | US-22, US-25 | A supervisor classifies each question and routes it to a specialist node; remembers the conversation across sessions. | Router / supervisor, persistent memory, retrieval-augmented memory | `summarize_simulation`, `buy_and_hold_comparison`, glossary, explain and compare graphs |
| **insights** | US-26 | When a simulation finishes, highlights what matters (best and worst trade, largest drop, buy & hold, early stop) and explains each point in a pop-up. | Event-triggered agent + verification | `get_run_overview`, `find_highlights` |
| **compare** | US-27 | Compares two of the student's simulations: fetches both in parallel, code computes the differences, the model explains the likely drivers. | Multi-tool orchestration over the student's own data | `list_simulations`, `simulation_slice` |
| **what-if** | US-28 | Proposes a plan for "what if the stop-loss were 3%?"; after confirmation, runs a copy with the new value and compares it with the original. | Planning + human-in-the-loop | copy of the configuration, `start_simulation`, compare graph |
| **setup** | US-29 | Turns a plain-language description into a valid configuration; asks back for anything missing. | Structured output + human-in-the-loop | configuration and risk validation |
| **report** | US-32 | Writes a shareable report of a simulation (setup, performance, key decisions, benchmark). | Generation with verification | `load_report_data` |
| **knowledge** | US-30, US-33 | Answers only from the student's uploaded documents and the trading glossary; refuses when the information is not there and cites its sources. | RAG + sufficiency evaluation | pgvector search, `nomic-embed-text` |

### Design principles

- **Code computes, the model only writes.** Numbers, dates, differences, highlights and selections are computed in Python; the model turns them into plain language. This keeps a small local model (7B) reliable.
- **Verification before answering.** A `verify` node rejects any number or date not present in the computed facts, comparisons stated the wrong way round and promises about future results; the model gets one retry, then the text is dropped.
- **Traceable answers (US-31).** The explain graph ends in a deterministic verification step: any sentence with a date or number that is not in the tool results is removed, and the student sees the tools called, the data returned and what was struck out. Every trace is stored in `agent_traces`.
- **Human in the loop.** No agent runs, saves or changes anything on its own: the what-if runs only after **Run what-if**, and a described setup only pre-fills the form the student then confirms. The original simulation is never modified.
- **Own data only.** Every tool checks that the simulation, configuration or document belongs to the authenticated student.
- **On topic only.** Questions unrelated to trading, the student's simulations or the platform, and prompt-injection attempts, get a fixed reply.
- **Graceful degradation.** If Ollama is down or slow, the endpoint returns a clear 503 and the rest of the page keeps working.

### Hallucination control in the knowledge agent

1. Minimum similarity threshold when retrieving.
2. Dedicated sufficiency node (`grade`) before any answer is generated.
3. Prompt restricted to the retrieved context.
4. Explicit refusal with a fixed text: *"No tengo suficiente información en mi base de conocimiento para responder esa pregunta."*
5. Sources (file, page, snippet) shown with every answer.

One diagram per agent, with its nodes, edges and the tools each node uses: [`[docs/agents.md](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/agents.md)`](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/agents.md). The node structure is exported from the code with `python -m scripts.export_agent_graphs` (from `backend/`).

---

## Technology Stack

| Area | Technology | Why |
|---|---|---|
| Frontend | Angular 20 + TypeScript | Team familiarity; routing, reactive forms, HTTP interceptors and guards built in. |
| Charts | lightweight-charts 4.2.3 | Built for financial charts: trade markers, zoom, tooltips. |
| Backend | Python + FastAPI | One language for API, data analysis and agents; Pydantic validation, automatic Swagger, SSE streaming. |
| Data processing | pandas + NumPy | Standard for time series and indicator calculations. |
| Database / Auth | Supabase (PostgreSQL, Auth, row-level security) | Relational data, authentication and per-user isolation in one managed free service. |
| Vector store | pgvector (Supabase) | Embeddings for RAG in the same database; no separate vector service. |
| Agents | LangGraph + LangChain | Agents as graphs: routing, retry loops, tool calling, persistent memory, human confirmation. |
| LLM runtime | Ollama · `qwen2.5:7b` · `nomic-embed-text` | Local model: no paid API, data stays with the team, required by the course. |
| Market data | Yahoo Finance via yfinance | Free S&P 500 history, ingested once. |
| Containers | Docker + Docker Compose | Same environment locally and in production. |
| Hosting | Vercel (frontend), Render (backend) | Free tiers, public HTTPS URLs, deploy from GitHub. |
| Tunnel | Cloudflare Tunnel | Exposes the local Ollama to the cloud backend without opening ports. |
| Tracing | Langfuse (optional, self-hosted) | Real traces of every agent run. |
| Tests | pytest (+ Angular tests) | Engine, API and agents; agents tested with a fake model. |
| Management | GitHub Projects, Issues, Pull Requests, Wiki | Backlog, sprint tracking and reviews. |

---

## Repository Structure

```text
trading_simulator/
├── backend/
│   ├── app/
│   │   ├── main.py            FastAPI app, CORS, routers, lifespan
│   │   ├── core/              settings, Supabase clients, auth dependency (get_current_user)
│   │   ├── modules/           one package per feature (routes → service → schema):
│   │   │                      auth, users, backtest, risk, simulations, decisions, signals,
│   │   │                      portfolio, results, insights, chat, compare, whatif, setup,
│   │   │                      report, agent, documents, knowledge, custom_strategies, regime
│   │   ├── agents/            LangGraph graphs: explain, chat, insights, compare, report,
│   │   │                      setup, whatif, knowledge + common (llm, scope, tracing)
│   │   ├── services/          pure computation: historical_data, market_data, indicators,
│   │   │                      strategy (+ ensemble, custom), regime, benchmark
│   │   └── vectorstore/       embeddings + pgvector repository
│   ├── migrations/            SQL migrations (001–007)
│   ├── scripts/               export_agent_graphs, evaluate_knowledge, calibrate_threshold, precalculate_regimes
│   ├── tests/                 pytest, mirrors app/
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/app/
│   │   ├── core/              api services, auth (guard, interceptor)
│   │   ├── features/          auth, dashboard, simulation (config, risk, confirm, status,
│   │   │                      results, history, compare, chat), knowledge
│   │   ├── models/            interfaces by domain
│   │   └── shared/            charts (equity chart), ui (alert, help hint, step indicator)
│   ├── Dockerfile             build + nginx
│   └── nginx.conf
├── docs/                      architecture, agents (+ diagrams), tracing, evaluation,
│                              knowledge glossary, screenshots, technical report, slides
├── docker-compose.yml
└── .env.example
```

---

## Local Setup

### Prerequisites

Python 3.12, Node 22 + npm, Angular CLI, Git, [[Ollama](https://ollama.com/)](https://ollama.com) and a Supabase project.

### 1. Models

```bash
ollama pull qwen2.5:7b
ollama pull nomic-embed-text
```

### 2. Database

In the Supabase SQL editor run the files in `backend/migrations/` in order (`001_` to `007_`). `003_` enables `pgvector` and creates `documents` and `document_chunks`; `005_` to `007_` add market regimes, custom strategies with the ensemble breakdown, and agent traces.

### 3. Backend

```bash
cd backend
python -m venv venv
# Windows: .\venv\Scripts\Activate.ps1   ·   Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
cp ../.env.example .env        # fill in the values
python -m scripts.precalculate_regimes   # one time: labels every historical day with its market regime
uvicorn app.main:app --reload
```

API and Swagger: <http://localhost:8000/docs>

### 4. Frontend

```bash
cd frontend
npm ci
ng serve
```

App: <http://localhost:4200/> (development uses `http://localhost:8000` as the API).

### Everything with Docker Compose

```bash
cp .env.example backend/.env   # fill in the values
docker compose up --build
docker compose exec ollama ollama pull qwen2.5:7b
docker compose exec ollama ollama pull nomic-embed-text
```

---

## Environment Variables

Copy `.env.example` to `backend/.env`. **Never** commit the real `.env`.

| Variable | Purpose |
|---|---|
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_KEY` | Public key (anon / publishable) |
| `SUPABASE_SECRET_KEY` | Secret key (service role). Backend only |
| `SUPABASE_DB_URL` | Direct Postgres connection (session pooler) used by the LangGraph checkpointer |
| `OLLAMA_HOST` | Ollama URL. Local: `http://localhost:11434`. Production: the tunnel URL |
| `CORS_ORIGINS` | Allowed origins, comma separated |
| `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_BASE_URL` | Optional tracing. Leave empty to disable |

The frontend has no environment variables: the API URL is in `frontend/src/environments/environment.ts` (production) and `environment.development.ts` (local).

### Security rules

- Never commit `.env` files with real credentials.
- The service-role key (`SUPABASE_SECRET_KEY`) stays on the backend; it is never exposed to Angular.
- Every endpoint except register and login requires a valid JWT.

---

## Data Model

<img width="3845" height="2268" alt="image" src="https://github.com/user-attachments/assets/83367d9d-f03b-4a8f-8113-b4a741ab9015" />

```text
User (Supabase Auth)
 ├── backtest_configurations ── risk_configurations
 │        └── simulations
 │              ├── simulation_decisions    (BUY / SELL / HOLD, reason, executed, rejection reason, ensemble breakdown)
 │              ├── simulation_trades       (virtual trades, cash and shares after each one)
 │              ├── simulation_signals      (indicators and market regime per day)
 │              ├── simulation_equity_curve (portfolio value per day)
 │              ├── simulation_insights     (agent highlights, US-26)
 │              ├── agent_traces            (tools called, data returned and verification result per explanation, US-31)
 │              └── chat_messages + LangGraph checkpoints (chat memory, US-25)
 ├── custom_strategies           (student-defined rules: base strategy + validated parameters, US-21)
 ├── documents ── document_chunks (768-d embeddings, pgvector)
 └── kb_messages (knowledge agent history)

historical_data (S&P 500 OHLCV, shared)
market_regimes (regime label per trading day, shared, US-23)
simulation_final_values (view: final value of each simulation, used by the history)
```

- **Configuration:** asset, period, initial capital, strategies (built-in ids and snapshots of custom ones); risk limits in a separate table.
- **Simulation:** status (`RUNNING`, `FINISHED`, `STOPPED_BY_RISK`), start/end time and stop reason.
- **Decisions** keep the context used to make them, so they can be explained later, including the per-strategy breakdown (score, weight and contribution) in `simulation_decisions.breakdown`.
- **Trades** are virtual; they never correspond to real broker orders.

> The definitive schema lives in the Supabase project and in `backend/migrations/`; this section is a conceptual overview.

---

## Trading Strategies

The simulator uses only the historical price of the S&P 500 to decide when to buy and sell — no news, company reports or economic data. Each strategy returns a direction (BUY / SELL / HOLD), a confidence score between −1 and +1 and its reasoning. With several strategies selected, the engine blends their scores and converts the result into a decision with a threshold, emitting BUY or SELL only when the score enters that zone (so it does not repeat a BUY it cannot execute).

### Implemented

| Strategy | Idea | Buys when | Sells when |
|---|---|---|---|
| **SMA crossover** (trend) | Compares a short and a long moving average of the closing price. | The short average rises above the long one. | The short average falls below the long one. |
| **RSI** (exaggeration meter) | 0–100 meter of how fast the price rose or fell recently. | RSI is very low (oversold, e.g. below 30). | RSI is very high (overbought, e.g. above 70). |
| **Bollinger Bands** | Bands around a moving average that widen with volatility. | The price touches the lower band. | The price touches the upper band. |
| **Momentum** | How much the price changed over a recent window. | Momentum turns positive. | Momentum turns negative. |

### Custom strategies (US-21)

A student can create a strategy by choosing a base type (SMA, RSI, Bollinger or Momentum) and adjusting its parameters within validated ranges (for example, the short average must be shorter than the long one). Custom strategies are saved per user, appear next to the built-in ones as `CUSTOM:<name>`, and a snapshot of their parameters is stored with each simulation so past runs stay reproducible.

### Market regime (US-23)

Each day is labelled TRENDING, RANGE_BOUND or HIGH_VOLATILITY using 20-day annualised volatility and the 30-day Kaufman efficiency ratio. The thresholds (80th percentile of volatility, 60th of trend) are learned **only from data before each checkpoint** (walk-forward, retrained every 63 days, first label after 282 days), so there is no look-ahead bias. Labels are versioned (`wf-regime-v1@<checkpoint>`). The regime is context only: strategies never receive it.

### Regime-weighted ensemble (US-24)

With two or more strategies, the engine blends their scores using a fixed, documented weight table per regime (trend-following strategies weigh more in TRENDING, mean-reversion ones in RANGE_BOUND, equal weights in HIGH_VOLATILITY or unknown), renormalised over the strategies selected. The blended score becomes BUY or SELL only past a configurable threshold (default 0.1). A single strategy runs alone, unchanged. Details: [`[docs/ensemble.md](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/ensemble.md)`](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/ensemble.md).

**Buy & hold** is not a selectable strategy: it is the **benchmark** every simulation is compared against (buy on the first day, hold to the end).

### Risk management (not a strategy)

The risk manager evaluates every decision before it becomes a trade: **stop-loss** (close a position that loses the chosen percentage), **maximum position size** (largest share of capital per trade) and **maximum drawdown** (stop the whole simulation when the loss from the peak reaches the limit). Every rejection is recorded with the rule that triggered it.

Other strategies analysed during the project (MACD, Donchian channel breakout, OBV, moving averages + volume, periodic contributions/DCA, ATR-based position sizing) are listed under [[Future Work](https://claude.ai/chat/a1a07acd-a975-4a7a-ab7b-e49cedc21909#future-work)](#future-work).

---

## Quality and Evaluation

- **Automated tests (pytest)** for the engine, the API modules and every agent; agents are tested with a scripted fake model, so tests never call Ollama or Supabase.
- **397 backend tests passing**, including the regime classifier, the ensemble, custom strategies and the verification of explanations.
- **Router accuracy** of the chat supervisor: 95% (21/22) on the test set.
- **Hallucination evaluation** of the knowledge agent (20 questions, thresholds not tuned to the results): 19/20 correct behaviour, **0/10 answers given when it should have refused**, 1/10 false refusal. Details: [`[docs/evaluation/hallucination_results.md](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/evaluation/hallucination_results.md)`](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/evaluation/hallucination_results.md).
- **Endpoint audit:** only register and login are public; protected endpoints return 401 without a token.

---

## Known Limitations

- The local model must be running on the team machine; if it is off, the agents answer with a clear "unavailable" message (the rest of the app keeps working).
- A 7B model is slower and makes more mistakes than large hosted models; the verification steps contain those mistakes.
- The Cloudflare tunnel is public while it is open.
- Render's free plan sleeps when idle; the first request can take about a minute.
- The knowledge agent's single similarity threshold misses some borderline questions (e.g. *walk-forward testing*); Spanish questions score slightly lower against English documents (query rewriting partly compensates).
- Regime labels are precalculated with `python -m scripts.precalculate_regimes`; days before the first checkpoint are labelled UNKNOWN. The regime thresholds and the weight table are documented heuristics, not tuned on results.

---

## Future Work

- **Calibration:** tune the regime thresholds, the weight table and the ensemble threshold with more data and out-of-sample tests.
- **More strategies:** MACD, Donchian channel breakout, OBV, moving averages + volume, DCA, ATR-based position sizing.
- **Production model hosting:** move the model off the team machine (GPU host or a hosted API); only the model layer changes, the graphs and tools stay the same.
- **More assets** beyond the S&P 500.

---

## Development Conventions

- **Backend:** routes handle HTTP only; business logic lives in the module's service or in `services/`; agents live in `agents/<name>/` with an injectable model so they can be tested. Errors use clear `detail` messages and proper status codes (404 not found / not owned, 409 conflict, 503 service unavailable).
- **Agents:** the code computes and the model writes; numbers and dates written by the model are verified; nothing is run or saved without the student's confirmation; every tool checks ownership.
- **Frontend:** components handle presentation; HTTP services live in `core/api`; reusable pieces in `shared`; features under `features/`. Forms validate before sending.
- **Tests** mirror the source tree under `backend/tests/`.

---

## Git and Branching Workflow

```bash
git checkout main
git pull origin main
git checkout -b feature/us-XX-short-description
git add .
git commit -m "feat(US-XX): describe the change"
git push -u origin feature/us-XX-short-description
```

Then open a Pull Request to `main`.

- Never commit directly to `main`; keep it deployable.
- One focused branch per user story (`feature/`, `fix/`, `docs/`).
- Clear, descriptive commit messages in English.
- Database changes go as a numbered file in `backend/migrations/` and are mentioned in the PR.

---

## Definition of Done

A user story is Done when:

- **Functionality:** all acceptance criteria are implemented and verified end-to-end against the real backend; edge cases and invalid inputs are handled explicitly.
- **Code quality:** follows the project conventions; no duplicated logic; no commented-out code, debug prints or temporary scaffolding.
- **Testing:** automated tests added where applicable and passing; the feature was tested manually in the running application.
- **Backend contract:** new or changed endpoints are documented and match what the frontend consumes; validation and errors follow the project conventions.
- **Frontend:** follows the design system; forms give inline validation feedback; usable on desktop and mobile; user-facing text in English.
- **Agents:** grounded in tool data, verified, ownership-checked, and degrade gracefully when the model is unavailable.
- **Version control:** committed with clear messages and merged through a reviewed Pull Request.
- **Security & data:** no secrets in the repository; protected endpoints require authentication.

---

## Domain Glossary

| Term | Meaning |
|---|---|
| **Backtest** | A simulation of a trading strategy on historical market data, without real money. |
| **Asset** | The market instrument used by the simulation (the S&P 500 in the MVP). |
| **Historical Period** | The start and end dates of the data processed by a simulation. |
| **Simulation** | The virtual execution of one or more strategies over historical data. |
| **Portfolio** | The virtual capital and positions of a simulation. |
| **Drawdown** | The decline in portfolio value from a previous peak to a later low. |
| **Stop-loss** | A rule that closes a position when it loses a chosen percentage. |
| **Position Size** | The share of capital allocated to a position. |
| **Risk Manager** | The component that checks every decision against the risk limits. |
| **BUY / SELL / HOLD** | Simulated decisions to buy, sell, or keep the current position. |
| **Sharpe Ratio** | Return relative to volatility (annualized, risk-free rate 0). |
| **Win Rate** | Share of completed trades that made a profit. |
| **Profit Factor** | Gross profit divided by gross loss. |
| **Buy & Hold** | Benchmark: buy on the first day and hold until the end. |
| **Equity Curve** | Value of the simulated portfolio over time. |
| **OHLCV** | Open, High, Low, Close and Volume. |
| **Technical Indicator** | A value calculated from market data (SMA, RSI, Bollinger Bands, Momentum). |
| **Signal** | A condition from indicators or strategy rules that contributes to a decision. |
| **Agent** | A LangGraph graph that combines a language model with tools and rules to complete a task. |
| **Tool** | A function an agent calls to read data (e.g. `get_decision`); it only reads the student's own data. |
| **RAG** | Retrieval-augmented generation: answering from retrieved documents instead of the model's memory. |
| **Human-in-the-loop** | The student confirms before an agent's proposal is run or saved. |
| **Highlight** | A notable point of a finished run, surfaced automatically by the insights agent. |
| **Market Regime** | The market context of a day: TRENDING, RANGE_BOUND or HIGH_VOLATILITY, learned walk-forward without look-ahead. |
| **Ensemble** | Blending of several strategies' scores with weights that depend on the market regime. |
| **Custom Strategy** | A strategy the student builds from a base type (SMA, RSI, Bollinger, Momentum) with validated parameters. |
| **Trace** | The record of the tools an agent called, the data they returned and what the verification step removed. |
| **What-if** | Re-running a simulation as a copy with one changed risk limit, then comparing it with the original. |

---

## Links and Required Material

| Material | Where |
|---|---|
| Repository | <https://github.com/CardozoEIA/trading_simulator> |
| Project documentation (this wiki) | <https://github.com/CardozoEIA/trading_simulator/wiki> |
| Technical documentation in the repo | [[README](https://github.com/CardozoEIA/trading_simulator#readme)](https://github.com/CardozoEIA/trading_simulator#readme) · [[Architecture](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/architecture.md)](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/architecture.md) · [[Agents](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/agents.md)](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/agents.md) · [[Tracing](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/tracing.md)](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/tracing.md) |
| Product backlog | GitHub Projects: <https://github.com/users/CardozoEIA/projects/1/views/2> (epics, user stories, priorities, estimates and sprints) |
| Live application | <https://tradingsimulator-delta.vercel.app/> |
| API and Swagger | <https://trading-simulator-papr.onrender.com/docs> (the first request may take ~1 minute while Render wakes up) |
| Technical report | [`[docs/informe-tecnico.pdf](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/informe-tecnico.pdf)`](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/informe-tecnico.pdf) |
| Presentation | [`[docs/presentacion.pdf](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/presentacion.pdf)`](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/presentacion.pdf) |
| Hallucination evaluation | [`[docs/evaluation/hallucination_results.md](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/evaluation/hallucination_results.md)`](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/evaluation/hallucination_results.md) |
| Screenshots | [`[docs/screenshots/](https://github.com/CardozoEIA/trading_simulator/tree/main/docs/screenshots)`](https://github.com/CardozoEIA/trading_simulator/tree/main/docs/screenshots) |
| Knowledge base sample document | [`[docs/knowledge/trading-glossary.md](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/knowledge/trading-glossary.md)`](https://github.com/CardozoEIA/trading_simulator/blob/main/docs/knowledge/trading-glossary.md) — upload it in **Knowledge** to try the agent |
| Supabase project | Access by invitation: ask a team member to add your account |
| Agent demo | The agents need the team machine with Ollama running and the tunnel open; ask the team before testing the live app |

## poster
[2026-10-30-market-navigator-poster-A1.pdf](https://github.com/user-attachments/files/34655460/2026-10-30-market-navigator-poster-A1.pdf)

> This wiki documents stable technical and conceptual information. The backlog itself lives in GitHub Projects. When the architecture or conventions change, update this page.

