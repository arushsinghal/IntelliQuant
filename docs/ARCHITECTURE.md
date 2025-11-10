### IntelliTrade Architecture

This document provides a deep dive into the IntelliTrade architecture: its system context, components, deployment topology, lifecycles, and data model. It complements the high-level overview in `README.md`.


### System Context

```mermaid
flowchart TB
  subgraph UserEnv[Local Dev / Lab Environment]
    App[Trading Floor\n(trading_floor.py)]
    Traders[Trader Agents x4\n(traders.Trader)]
    Researcher[Researcher Agent]
    subgraph MCP[MCP Servers (stdio)]
      Accounts[Accounts Server\naccounts_server.py]
      Market[Market Server\nmarket_server.py or Polygon MCP]
      Push[Push Server\npush_server.py]
      Fetch[mcp-server-fetch]
      Brave[@modelcontextprotocol/\nserver-brave-search]
      Memory[mcp-memory-libsql]
    end
    DB[(SQLite accounts.db)]
    Mem[(Per-Trader Memory DBs\nmemory/*.db)]
  end

  Traders <--delegates--> Researcher
  Traders -- tools --> MCP
  Researcher -- tools --> MCP
  Accounts <-- state/logs/cache --> DB
  Memory <-- per-trader --> Mem
```


### Component Model

```mermaid
flowchart LR
  subgraph Orchestration
    Scheduler[trading_floor.py\nscheduler]
    T[traders.py\nTrader]
  end

  subgraph Services
    ACCT[accounts_server.py\nMCP: accounts, holdings,\ntrade ops, resources]
    MKT[market_server.py\nMCP: price lookup\n(fallback)]
    PUSH[push_server.py\nMCP: notification]
  end

  subgraph DataProviders[Data Providers]
    Polygon[(Polygon MCP / REST)]
  end

  subgraph Research
    RES[Researcher Agent]
    FETCH[mcp-server-fetch]
    BRAVE[Brave Search MCP]
    MEM[mcp-memory-libsql]
  end

  subgraph Persistence
    SQL[(SQLite\naccounts, logs, market)]
    MEMDB[(Per-trader libsql\nmemory/*.db)]
  end

  Scheduler --> T
  T --> ACCT
  T --> MKT
  T --> PUSH
  T <-- tool --> RES

  MKT --> Polygon
  RES --> FETCH
  RES --> BRAVE
  RES --> MEM

  ACCT <-- read/write --> SQL
  MEM <---> MEMDB
```


### Deployment Topology (Local)

```mermaid
flowchart TB
  subgraph Process: Python Main
    Main[trading_floor.py]
    subgraph Subprocesses (stdio)
      P1[accounts_server.py]
      P2[push_server.py]
      P3[market_server.py\n(optional if using Polygon MCP)]
      N1[npx server-brave-search]
      N2[npx mcp-memory-libsql]
      U1[uvx mcp-server-fetch]
      U2[uvx polygon MCP\n(optional)]
    end
  end

  Main -- spawn stdio --> P1
  Main -- spawn stdio --> P2
  Main -- spawn stdio --> P3
  Main -- spawn stdio --> N1
  Main -- spawn stdio --> N2
  Main -- spawn stdio --> U1
  Main -- spawn stdio --> U2
```

- MCP servers communicate via stdio pipes managed by the agent runtime; there is no open port surface by default.
- When Polygon MCP is used, the local market server is not required.


### Lifecycles

1) Trading Turn Execution

```mermaid
sequenceDiagram
  participant Scheduler as trading_floor.py
  participant Trader as Trader
  participant Researcher as Researcher
  participant Accounts as Accounts MCP
  participant Market as Market MCP
  participant Push as Push MCP
  participant DB as SQLite

  Scheduler->>Trader: run()
  Trader->>Accounts: read_account(name)
  Accounts->>DB: SELECT account, logs
  Accounts-->>Trader: account JSON
  Trader->>Researcher: research_tool(request)
  Researcher->>Market: price/info lookups
  Researcher-->>Trader: findings summary
  Trader->>Accounts: buy_shares/sell_shares(...)
  Accounts->>Market: get_share_price(symbol)
  Market-->>Accounts: price
  Accounts->>DB: UPDATE account; INSERT logs
  Accounts-->>Trader: confirmation + report JSON
  Trader->>Push: push(summary)
  Push-->>Trader: ok
```

2) MCP Session Lifecycle (Accounts/Market/Push)

```mermaid
sequenceDiagram
  participant Agent as Trader/Researcher
  participant MCP as MCP Server (stdio)

  Agent->>MCP: initialize()
  MCP-->>Agent: capabilities, tools, resources
  loop N tool invocations
    Agent->>MCP: call_tool(name, args)
    MCP-->>Agent: result / error
  end
  opt resource reads
    Agent->>MCP: read_resource(uri)
    MCP-->>Agent: content
  end
  Agent-->>MCP: shutdown (process exit)
```


### Data Model (SQLite)

```mermaid
classDiagram
  class Account {
    +string name
    +float balance
    +string strategy
    +Map~string,int~ holdings
    +Transaction[] transactions
    +List~(datetime,value)~ portfolio_value_time_series
    +buy_shares()
    +sell_shares()
    +report()
  }
  class Transaction {
    +string symbol
    +int quantity
    +float price
    +string timestamp
    +string rationale
    +total(): float
  }
  class Logs {
    +int id
    +string name
    +datetime datetime
    +string type
    +string message
  }
  class MarketCache {
    +date date
    +json data
  }
  Account "1" --> "many" Transaction : contains
  Logs <.. Account : audit
  MarketCache <.. Account : pricing cache
```

- Table `accounts(name primary key, account json)`
- Table `logs(id, name, datetime, type, message)`
- Table `market(date primary key, data json)`


### Key Design Choices
- MCP boundaries provide failure isolation and a crisp contract for capability access.
- Pricing logic cascades: realtime → delayed → EOD cache → random, prioritizing service continuity.
- Per-trader memory stores context for the Researcher agent to build longitudinal knowledge.
- Trace logging aligns with turns and spans for explainability and audits.


### Operational Guidance
- Prefer long-lived MCP sessions for heavy research workloads to reduce startup overhead.
- Tune `RUN_EVERY_N_MINUTES` to balance iteration speed vs. API rate limits.
- When switching to Polygon MCP, verify keys and `POLYGON_PLAN` to ensure correct toolset exposure.


