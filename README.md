### IntelliTrade: Multi-Agent Trading Floor (MCP-powered)

[![Python](https://img.shields.io/badge/Python-3.12+-blue.svg)](https://www.python.org/)
[![MCP](https://img.shields.io/badge/MCP-enabled-6f42c1.svg)](https://modelcontextprotocol.io/)
[![SQLite](https://img.shields.io/badge/DB-SQLite-green.svg)](https://www.sqlite.org/)
[![uv](https://img.shields.io/badge/Runner-uv-000.svg)](https://github.com/astral-sh/uv)

IntelliTrade is a teaching and experimentation project that simulates a small trading floor of autonomous AI traders. Each trader is an agent that periodically researches markets, makes decisions, and executes trades against an on-disk account ledger. Agents access capabilities through Model Context Protocol (MCP) tools and services, including:

- Accounts service for portfolio state and trade execution
- Market data service (Polygon-based or a local fallback)
- Push notifications for trade summaries
- Research services (web fetch, search, and per-trader memory)

Under the hood, agents coordinate multiple MCP servers over stdio, log traces and events, and store durable state in SQLite.

— If this helps you, please ⭐ the repo!

### Table of Contents
- Overview
  - Key Features
  - Why This Architecture
  - Project Structure
  - Deep Architecture Docs
- Getting Started
  - Requirements
  - Environment Variables
  - Install
  - Quick Start Matrix
  - Initialize the Traders
  - Run the Trading Floor
- Internals
  - How Pricing Works
  - Data Storage
  - Architecture Diagrams
  - Logs and Observability
  - Running Individual Servers (Optional)
  - Development Notes and Extension Points
  - Reliability and Failure Modes
  - Security and Privacy
  - Performance Considerations
- Troubleshooting
- License

### Key Features
- Multiple trader personas with distinct strategies
- Researcher tool as a delegated agent for web research
- MCP servers for accounts, market data, notifications, and research
- SQLite-backed accounts, logs, and market cache
- Polygon.io integration with realtime or EOD fallback
- Periodic scheduling with environment configuration


### Why This Architecture
- Isolation via MCP: capabilities are provided as composable, process-isolated MCP servers for clear interfaces and crash containment.
- Deterministic core with pluggable edges: core trading loop remains testable while data providers and research tools swap in/out.
- Resilience by fallback: if Polygon is unavailable, a local market MCP maintains continuity with EOD/random pricing.
- Traceability: all agent activity is traced and written to an audit log for post-hoc analysis.


### Project Structure
- `intellitrade/trading_floor.py`: Scheduler that runs all traders on a cadence
- `intellitrade/traders.py`: Trader agent orchestration and research tool wiring
- `intellitrade/accounts.py`: Account model, trades, reporting, and logging
- `intellitrade/accounts_server.py`: MCP tools and resources exposing account operations
- `intellitrade/accounts_client.py`: Client shim to call the accounts MCP server/tools
- `intellitrade/market.py`: Polygon API and fallback pricing utilities with caching
- `intellitrade/market_server.py`: Local MCP market server (fallback when Polygon tools aren’t used)
- `intellitrade/push_server.py`: MCP tool for Pushover notifications
- `intellitrade/mcp_params.py`: MCP server launch parameters for traders and researchers
- `intellitrade/templates.py`: Prompt templates and task messages
- `intellitrade/tracers.py`: Trace processor that logs spans/traces to SQLite
- `intellitrade/database.py`: SQLite persistence for accounts, logs, and market cache
- `intellitrade/reset.py`: Initializes four trader personas and their strategies
- `intellitrade/memory/*.db`: Per-trader memory databases for the researcher MCP server
- `intellitrade/accounts.db`: Main SQLite DB for accounts, logs, market cache


### Deep Architecture Docs
For a deeper dive with additional diagrams and internals, see:
- `docs/ARCHITECTURE.md`


### Requirements
- Python 3.12+
- [`uv`](https://github.com/astral-sh/uv) for running Python apps and managing deps
- [`node` and `npx`] for certain MCP servers (Brave Search and memory server)

Python dependencies are declared in `pyproject.toml` and pinned in `uv.lock`.


### Environment Variables
- Core:
  - `POLYGON_API_KEY`: Polygon.io API key (optional; enables Polygon-backed pricing)
  - `POLYGON_PLAN`: one of `paid` or `realtime` to unlock richer Polygon tools
  - `PUSHOVER_USER`, `PUSHOVER_TOKEN`: credentials for push notifications (optional)
  - `RUN_EVERY_N_MINUTES`: scheduler cadence (default: `60`)
  - `RUN_EVEN_WHEN_MARKET_IS_CLOSED`: `true` to run regardless of market hours
  - `USE_MANY_MODELS`: `true` to assign different LLM backends to each trader
- LLM/OpenRouter-style keys (optional; use those you intend to test):
  - `OPENROUTER_API_KEY`, `DEEPSEEK_API_KEY`, `GROK_API_KEY`, `GOOGLE_API_KEY`
- Research/search:
  - `BRAVE_API_KEY`: for the Brave Search MCP server (optional; recommended)

Create a `.env` in the repo root to configure these:

```bash
POLYGON_API_KEY=...
POLYGON_PLAN=paid
PUSHOVER_USER=...
PUSHOVER_TOKEN=...
RUN_EVERY_N_MINUTES=30
RUN_EVEN_WHEN_MARKET_IS_CLOSED=false
USE_MANY_MODELS=false
BRAVE_API_KEY=...
OPENROUTER_API_KEY=...
```


### Install

```bash
# Ensure uv is installed, see uv docs if needed
uv sync
```

This will resolve and prepare the environment based on `pyproject.toml` and `uv.lock`.


### Quick Start Matrix
- Realtime Polygon: set `POLYGON_API_KEY` and `POLYGON_PLAN=realtime` → uses Polygon MCP tools
- Paid Polygon (delayed): set `POLYGON_API_KEY` and `POLYGON_PLAN=paid` → uses delayed snapshot tools
- No Polygon: omit `POLYGON_API_KEY` → uses local `market_server.py` MCP with EOD/random fallback


### Initialize the Traders

```bash
uv run intellitrade/reset.py
```

This creates or resets four traders with strategies:
- Warren (value, long-term)
- George (macro, contrarian)
- Ray (systematic, risk parity)
- Cathie (disruptive innovation, crypto ETFs focus)


### Run the Trading Floor

```bash
uv run intellitrade/trading_floor.py
```

What happens:
- A scheduler loops every `RUN_EVERY_N_MINUTES`
- When the market is open (or if override is set), all traders run concurrently
- Each trader:
  - Reads their account and strategy via the Accounts MCP server
  - Delegates research to a Researcher agent connected to multiple research MCP servers
  - Queries market data via either Polygon MCP tools or the local market server
  - Executes trades using the Accounts MCP server
  - Sends a brief push notification (if configured)
  - Logs traces and actions to SQLite


### How Pricing Works
- If `POLYGON_API_KEY` is set:
  - With `POLYGON_PLAN=realtime`: realtime snapshot tools are used
  - With `POLYGON_PLAN=paid`: delayed snapshot tools are used
- Otherwise:
  - A local MCP server (`intellitrade/market_server.py`) provides an EOD or random fallback (with on-disk cache)


### Data Storage
- `intellitrade/accounts.db` (SQLite):
  - `accounts`: JSON account state by trader name
  - `logs`: trace and event logs by trader name
  - `market`: EOD market cache keyed by date
- `intellitrade/memory/<Trader>.db`: per-trader memory for research tools


### Architecture Diagrams

Component view:

```mermaid
flowchart LR
  subgraph Agents
    T1[Trader: Warren]
    T2[Trader: George]
    T3[Trader: Ray]
    T4[Trader: Cathie]
    R[Researcher Agent]
  end

  subgraph MCP Servers
    A[Accounts MCP\n(accounts_server.py)]
    M{{Market MCP\n(Polygon or market_server.py)}}
    P[Push MCP\n(push_server.py)]
    F[Fetch MCP\n(mcp-server-fetch)]
    B[Brave Search MCP]
    MM[Memory MCP\n(mcp-memory-libsql)]
  end

  subgraph Persistence
    DB[(SQLite\naccounts.db)]
    MEM[(Per-Trader Memory\nmemory/*.db)]
  end

  T1 -- read/write --> A
  T2 -- read/write --> A
  T3 -- read/write --> A
  T4 -- read/write --> A

  T1 -- price/info --> M
  T2 -- price/info --> M
  T3 -- price/info --> M
  T4 -- price/info --> M

  T1 -- notify --> P
  T2 -- notify --> P
  T3 -- notify --> P
  T4 -- notify --> P

  T1 <--delegates--> R
  T2 <--delegates--> R
  T3 <--delegates--> R
  T4 <--delegates--> R

  R -- fetch --> F
  R -- search --> B
  R -- recall/store --> MM

  A <-- accounts,logs,market cache --> DB
  MM <-- per-trader --> MEM
```

Sequence of a trading turn:

```mermaid
sequenceDiagram
  participant Scheduler as trading_floor.py
  participant Trader as Trader Agent
  participant Researcher as Researcher Agent
  participant Accounts as Accounts MCP
  participant Market as Market MCP
  participant Push as Push MCP
  participant DB as SQLite (accounts.db)

  Scheduler->>Trader: run()
  Trader->>Accounts: read_account(name)
  Accounts->>DB: SELECT accounts, logs
  Accounts-->>Trader: account JSON + metadata

  Trader->>Researcher: research_tool(request)
  Researcher->>Market: query price/info (via MCP or Polygon)
  Researcher-->>Trader: findings summary

  Trader->>Accounts: buy_shares/sell_shares(name,symbol,qty,rationale)
  Accounts->>Market: get_share_price(symbol)
  Market-->>Accounts: price
  Accounts->>DB: UPDATE accounts; INSERT logs
  Accounts-->>Trader: trade confirmation + report JSON

  Trader->>Push: push("summary of trades and outlook")
  Push-->>Trader: ok
  Trader-->>Scheduler: completed
```


### Logs and Observability
- Traces and spans are persisted via `tracers.LogTracer` to the `logs` table
- You can explore `intellitrade/accounts.db` using any SQLite tool to inspect:
  - Recent actions per trader (`logs`)
  - Account state (`accounts`)
  - Cached EOD prices (`market`)

Operational tips:
- Trace IDs are derived from trader names via `tracers.make_trace_id` for easy correlation.
- The system logs trace start/end and span-level events with optional error strings for postmortems.


### Running Individual Servers (Optional)
Normally the trader launches MCP servers on demand. You can also run them manually:

```bash
# Accounts MCP server
uv run intellitrade/accounts_server.py

# Local Market MCP server (fallback when not using Polygon MCP tools)
uv run intellitrade/market_server.py

# Push MCP server
uv run intellitrade/push_server.py
```


### Development Notes and Extension Points
- MCP server params are centralized in `intellitrade/mcp_params.py`
- Pricing logic and fallback paths are in `intellitrade/market.py`
- Account operations (buy/sell/report/strategy) are in `intellitrade/accounts.py`
- Traders toggle between “trade” and “rebalance” runs on each cycle
- The researcher agent is exposed to the trader as a single tool
- Add a new data provider: extend `mcp_params.py` with a new MCP entry and integrate its tools in `traders.py` or the researcher agent.
- Add a new trader: update `intellitrade/trading_floor.py` and seed strategy in `intellitrade/reset.py`.
- Add new notifications: implement an MCP tool similar to `push_server.py`.


### Reliability and Failure Modes
- MCP process isolation contains failures within individual tools; trader runs can proceed even if some tools fail.
- Market pricing has layered fallbacks: realtime → delayed → EOD cache → random.
- Account operations are transactional at the SQLite level; per-trader runs minimize write contention.
- Research servers may rate-limit; prompts instruct fallback to alternate fetch tools.


### Security and Privacy
- API keys are read from `.env` and not persisted in databases.
- SQLite stores account states, logs, and market cache. Research memory DBs are per-trader and local.
- MCP transport here is local stdio; if remote execution is introduced, use secure channels and authentication.


### Performance Considerations
- Traders run concurrently each cycle; heavy IO is isolated in external MCP processes.
- Market EOD results are cached by date to reduce API calls (LRU + SQLite cache).
- Tune `RUN_EVERY_N_MINUTES` for iteration speed vs. load; consolidate MCP startup where possible for long-lived sessions.


### Troubleshooting
- Missing Polygon key: the system falls back to EOD/random pricing; set `POLYGON_API_KEY` to improve fidelity
- Missing Brave key: research still works via fetch, but search quality improves with `BRAVE_API_KEY`
- No pushes: ensure `PUSHOVER_USER` and `PUSHOVER_TOKEN` are set, or disable notifications in your flows
- MCP startup issues: ensure `uv`, `node`, and `npx` are installed and in PATH


### License
This repository is for educational and experimental use. See project owners for licensing terms if not otherwise specified.


