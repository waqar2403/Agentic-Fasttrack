# 🔌 MCP (Model Context Protocol) Fast-Track Reference Guide

> **Everything you need to know — to the point, no fluff.**  
> Covers all 5 days (5 labs + capstone project) of the MCP module — the epic finale.

---

## 📑 Table of Contents

| # | Topic | Lab |
|---|-------|-----|
| 1 | [What is MCP & Why It Matters](#1-what-is-mcp--why-it-matters) | Day 1 |
| 2 | [MCP Architecture: Hosts, Clients & Servers](#2-mcp-architecture-hosts-clients--servers) | Day 1 |
| 3 | [Using MCP Servers with OpenAI Agents SDK](#3-using-mcp-servers-with-openai-agents-sdk) | Day 1 |
| 4 | [Building Your Own MCP Server](#4-building-your-own-mcp-server) | Day 2 |
| 5 | [Building Your Own MCP Client](#5-building-your-own-mcp-client) | Day 2 |
| 6 | [Three Types of MCP Servers](#6-three-types-of-mcp-servers) | Day 3 |
| 7 | [Memory, Brave Search & Polygon Market Data](#7-memory-brave-search--polygon-market-data) | Day 3 |
| 8 | [The Autonomous Traders — Capstone Architecture](#8-the-autonomous-traders--capstone-architecture) | Day 4 |
| 9 | [The Trading Floor — Running 4 Agents in a Loop](#9-the-trading-floor--running-4-agents-in-a-loop) | Day 5 |
| 10 | [Cheat Sheet & Key Patterns](#10-cheat-sheet--key-patterns) | — |

---

## 1. What is MCP & Why It Matters

**MCP (Model Context Protocol)** = An open protocol by Anthropic that standardizes how AI agents connect to **tools, resources, and prompt templates**.

> Think of it as the **"USB-C of Agentic AI"** — one universal plug for all tools.

### Why MCP?

```mermaid
graph LR
    subgraph "Without MCP"
        A1["Agent 1"] -->|"custom code"| T1["Tool A"]
        A1 -->|"custom code"| T2["Tool B"]
        A2["Agent 2"] -->|"different code"| T1
        A2 -->|"different code"| T3["Tool C"]
    end

    style A1 fill:#d62828,color:#fff
    style A2 fill:#d62828,color:#fff
    style T1 fill:#666,color:#fff
    style T2 fill:#666,color:#fff
    style T3 fill:#666,color:#fff
```

```mermaid
graph LR
    subgraph "With MCP"
        A1["Agent 1"] -->|"MCP"| S["MCP Servers"]
        A2["Agent 2"] -->|"MCP"| S
        S --> T1["Tool A"]
        S --> T2["Tool B"]
        S --> T3["Tool C"]
    end

    style A1 fill:#0078d4,color:#fff
    style A2 fill:#0078d4,color:#fff
    style S fill:#52b788,color:#fff
    style T1 fill:#2d6a4f,color:#fff
    style T2 fill:#2d6a4f,color:#fff
    style T3 fill:#2d6a4f,color:#fff
```

### MCP provides three capabilities

| Capability | What it does | Example |
|-----------|-------------|---------|
| **Tools** | Functions the agent can call | `buy_shares()`, `search()`, `navigate_browser()` |
| **Resources** | Read-only data the agent can access | `accounts://accounts_server/Ed` → account report |
| **Prompt Templates** | Pre-defined prompt structures | (Less commonly used) |

---

## 2. MCP Architecture: Hosts, Clients & Servers

### The Three Players

```mermaid
graph TD
    HOST["🏠 Host<br/>(Your Application)"]:::host
    CLIENT["📱 MCP Client<br/>(Protocol Handler)"]:::client
    SERVER["⚙️ MCP Server<br/>(Tool Provider)"]:::server

    HOST -->|"contains"| CLIENT
    CLIENT <-->|"MCP Protocol<br/>(JSON-RPC over stdio)"| SERVER
    SERVER -->|"exposes"| TOOLS["🔧 Tools"]:::tools
    SERVER -->|"exposes"| RES["📄 Resources"]:::res

    classDef host fill:#0078d4,color:#fff
    classDef client fill:#f77f00,color:#fff
    classDef server fill:#2d6a4f,color:#fff
    classDef tools fill:#52b788,color:#fff
    classDef res fill:#74c69d,color:#000
```

| Component | Role | In this course |
|-----------|------|----------------|
| **Host** | The application that needs AI tools | Your notebook, Gradio app, `trading_floor.py` |
| **Client** | Speaks MCP protocol, connects to servers | `MCPServerStdio` (OpenAI SDK), or raw `mcp.ClientSession` |
| **Server** | Exposes tools & resources via MCP | `accounts_server.py`, `market_server.py`, `mcp-server-fetch`, etc. |

### Transport: How Client talks to Server

| Transport | How it works | When to use |
|-----------|-------------|-------------|
| **stdio** | Client spawns server as a subprocess, communicates via stdin/stdout | Most common — local servers |
| **SSE / HTTP** | Client connects to server over network | Remote/hosted servers (rare currently) |

---

## 3. Using MCP Servers with OpenAI Agents SDK

### The Pattern: 3 steps

```mermaid
graph TD
    PARAMS["1. Define server params<br/>(command + args)"]:::step1
    CONNECT["2. Connect via MCPServerStdio<br/>(async context manager)"]:::step2
    AGENT["3. Pass to Agent<br/>mcp_servers=[server]"]:::step3

    PARAMS --> CONNECT --> AGENT

    classDef step1 fill:#2d6a4f,color:#fff
    classDef step2 fill:#40916c,color:#fff
    classDef step3 fill:#52b788,color:#fff
```

### Step 1: Define params (command to spawn the server)

```python
# Python-based MCP server (via uv)
fetch_params = {"command": "uvx", "args": ["mcp-server-fetch"]}

# Node-based MCP server (via npx)
playwright_params = {"command": "npx", "args": ["@playwright/mcp@latest"]}

# Your own MCP server
accounts_params = {"command": "uv", "args": ["run", "accounts_server.py"]}

# With environment variables
brave_params = {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-brave-search"],
    "env": {"BRAVE_API_KEY": os.getenv("BRAVE_API_KEY")}
}
```

### Step 2 & 3: Connect and use with Agent

```python
from agents import Agent, Runner, trace
from agents.mcp import MCPServerStdio

async with MCPServerStdio(params=fetch_params, client_session_timeout_seconds=60) as server:
    # Inspect available tools
    tools = await server.list_tools()

    # Create agent with MCP server(s)
    agent = Agent(
        name="my_agent",
        instructions="You browse the web to accomplish tasks.",
        model="gpt-4.1-mini",
        mcp_servers=[server]    # ← pass MCP servers here
    )
    with trace("my_task"):
        result = await Runner.run(agent, "Summarize CNN.com headlines")
        print(result.final_output)
```

### Using multiple MCP servers together

```python
async with MCPServerStdio(params=files_params) as file_server:
    async with MCPServerStdio(params=playwright_params) as browser_server:
        agent = Agent(
            name="investigator",
            instructions="Browse the web and write files.",
            model="gpt-4.1-mini",
            mcp_servers=[file_server, browser_server]  # multiple servers!
        )
        result = await Runner.run(agent, "Find a recipe and save to recipe.md")
```

---

## 4. Building Your Own MCP Server

### Using FastMCP — the simplest approach

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("my_server")

# Expose a TOOL
@mcp.tool()
async def get_balance(name: str) -> float:
    """Get the cash balance of the given account name.
    Args:
        name: The name of the account holder
    """
    return Account.get(name).balance

# Expose a RESOURCE (read-only data)
@mcp.resource("accounts://accounts_server/{name}")
async def read_account_resource(name: str) -> str:
    return Account.get(name).report()

# Run with stdio transport
if __name__ == "__main__":
    mcp.run(transport='stdio')
```

### The accounts_server.py exposes these tools & resources:

```mermaid
graph TD
    subgraph "accounts_server.py — MCP Server"
        direction TB
        T1["🔧 get_balance(name)"]:::tool
        T2["🔧 get_holdings(name)"]:::tool
        T3["🔧 buy_shares(name, symbol, qty, rationale)"]:::tool
        T4["🔧 sell_shares(name, symbol, qty, rationale)"]:::tool
        T5["🔧 change_strategy(name, strategy)"]:::tool
        R1["📄 accounts://accounts_server/{name}"]:::res
        R2["📄 accounts://strategy/{name}"]:::res
    end

    classDef tool fill:#0078d4,color:#fff
    classDef res fill:#52b788,color:#fff
```

### Key points about MCP servers

- Decorated with `@mcp.tool()` → becomes a callable tool
- Decorated with `@mcp.resource("uri://...")` → becomes a readable resource
- Always include docstrings with `Args:` — these become tool descriptions for the LLM
- `mcp.run(transport='stdio')` → server communicates via stdin/stdout

---

## 5. Building Your Own MCP Client

### Why build a client?

The OpenAI Agents SDK handles MCP for you via `MCPServerStdio`. But if you want **direct control** — calling tools manually, reading resources, or using tools outside the Agents SDK — you build your own client.

```python
import mcp
from mcp.client.stdio import stdio_client
from mcp import StdioServerParameters

params = StdioServerParameters(command="uv", args=["run", "accounts_server.py"])

# List available tools
async with stdio_client(params) as streams:
    async with mcp.ClientSession(*streams) as session:
        await session.initialize()
        tools = await session.list_tools()

# Call a tool directly
async with stdio_client(params) as streams:
    async with mcp.ClientSession(*streams) as session:
        await session.initialize()
        result = await session.call_tool("get_balance", {"name": "Ed"})

# Read a resource
async with stdio_client(params) as streams:
    async with mcp.ClientSession(*streams) as session:
        await session.initialize()
        result = await session.read_resource("accounts://accounts_server/Ed")
        print(result.contents[0].text)
```

### Converting MCP tools to OpenAI FunctionTools

```python
from agents import FunctionTool

async def get_accounts_tools_openai():
    openai_tools = []
    for tool in await list_accounts_tools():
        schema = {**tool.inputSchema, "additionalProperties": False}
        openai_tool = FunctionTool(
            name=tool.name,
            description=tool.description,
            params_json_schema=schema,
            on_invoke_tool=lambda ctx, args, tn=tool.name: call_accounts_tool(tn, json.loads(args))
        )
        openai_tools.append(openai_tool)
    return openai_tools

# Now use with any Agent:
agent = Agent(name="manager", instructions="...", model="gpt-4.1-mini", tools=openai_tools)
```

```mermaid
graph LR
    MCP_S["MCP Server"]:::server -->|"list_tools()"| CLIENT["MCP Client"]:::client
    CLIENT -->|"convert schema"| FT["FunctionTool[]"]:::ft
    FT -->|"tools=[...]"| AGENT["OpenAI Agent"]:::agent

    classDef server fill:#2d6a4f,color:#fff
    classDef client fill:#f77f00,color:#fff
    classDef ft fill:#0078d4,color:#fff
    classDef agent fill:#52b788,color:#fff
```

---

## 6. Three Types of MCP Servers

```mermaid
graph TD
    subgraph "Type 1: Fully Local"
        L_S["MCP Server"]:::local
        L_T["Local Tools<br/>(files, DB, code)"]:::local_t
        L_S --> L_T
    end

    subgraph "Type 2: Local Server, Remote API"
        R_S["MCP Server"]:::hybrid
        R_A["External API<br/>(Brave, Polygon, etc.)"]:::api
        R_S --> R_A
    end

    subgraph "Type 3: Fully Remote (Rare)"
        C_S["Remote MCP Server<br/>(CloudFlare, etc.)"]:::remote
    end

    classDef local fill:#2d6a4f,color:#fff
    classDef local_t fill:#52b788,color:#fff
    classDef hybrid fill:#0078d4,color:#fff
    classDef api fill:#f77f00,color:#fff
    classDef remote fill:#9b59b6,color:#fff
```

| Type | Description | Examples |
|------|-------------|---------|
| **Type 1: Fully local** | Server runs locally, tools access local data | `accounts_server.py`, `server-filesystem`, `mcp-memory-libsql` |
| **Type 2: Local + API** | Server runs locally, calls external web APIs | Brave Search, Polygon.io, `mcp-server-fetch` |
| **Type 3: Fully remote** | Server hosted remotely (uncommon currently) | CloudFlare Workers, some Anthropic integrations |

### MCP Server Marketplaces

- [mcp.so](https://mcp.so)
- [glama.ai/mcp](https://glama.ai/mcp)
- [smithery.ai](https://smithery.ai)

---

## 7. Memory, Brave Search & Polygon Market Data

### Knowledge-Graph Memory (persistent across conversations)

```python
params = {
    "command": "npx",
    "args": ["-y", "mcp-memory-libsql"],
    "env": {"LIBSQL_URL": "file:./memory/ed.db"}
}
```

- Stores entities, observations, and relationships
- Persistent via SQLite (survives restarts)
- Each trader gets their own memory DB file
- Agents can store and recall research findings

### Brave Search (web search via API)

```python
params = {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-brave-search"],
    "env": {"BRAVE_API_KEY": os.getenv("BRAVE_API_KEY")}
}
```

### Polygon.io Market Data

```python
# Free plan: custom server with caching (end-of-day data)
market_mcp = {"command": "uv", "args": ["run", "market_server.py"]}

# Paid plan: full Polygon MCP server (15-min delay or realtime)
market_mcp = {
    "command": "uvx",
    "args": ["--from", "git+https://github.com/polygon-io/mcp_polygon@v0.1.0", "mcp_polygon"],
    "env": {"POLYGON_API_KEY": polygon_api_key}
}
```

### All MCP Servers Used in the Capstone

| Server | Type | Tools | Purpose |
|--------|------|-------|---------|
| `accounts_server.py` | Custom (Type 1) | `get_balance`, `get_holdings`, `buy_shares`, `sell_shares`, `change_strategy` | Portfolio management |
| `push_server.py` | Custom (Type 2) | `push` | Push notifications |
| `market_server.py` | Custom (Type 2) | `lookup_share_price` | Stock prices (free plan) |
| `mcp-server-fetch` | Community (Type 2) | `fetch` | Headless web page fetching |
| `server-brave-search` | Community (Type 2) | `brave_search` | Web search |
| `mcp-memory-libsql` | Community (Type 1) | Entity CRUD, relations | Persistent knowledge graph |
| `mcp_polygon` | Official (Type 2) | 20+ tools | Full market data (paid) |

---

## 8. The Autonomous Traders — Capstone Architecture

### The Big Picture

4 autonomous AI traders + 1 researcher, powered by 44 MCP server instances with tools & resources, running in a continuous loop.

```mermaid
graph TD
    TF["🏢 Trading Floor<br/>(trading_floor.py)"]:::floor

    TF -->|"asyncio.gather"| W["Warren<br/>Value Investor"]:::warren
    TF -->|"asyncio.gather"| G["George<br/>Macro Trader"]:::george
    TF -->|"asyncio.gather"| R["Ray<br/>Systematic"]:::ray
    TF -->|"asyncio.gather"| C["Cathie<br/>Crypto/Innovation"]:::cathie

    W --> MCP_W["MCP Servers<br/>Accounts + Push + Market"]:::mcp
    G --> MCP_G["MCP Servers<br/>Accounts + Push + Market"]:::mcp
    R --> MCP_R["MCP Servers<br/>Accounts + Push + Market"]:::mcp
    C --> MCP_C["MCP Servers<br/>Accounts + Push + Market"]:::mcp

    W --> RES["🔍 Researcher Agent<br/>(as_tool)"]:::researcher
    G --> RES
    R --> RES
    C --> RES

    RES --> MCP_RES["MCP Servers<br/>Fetch + Brave + Memory"]:::mcp_res

    classDef floor fill:#d62828,color:#fff
    classDef warren fill:#1b4332,color:#fff
    classDef george fill:#0077b6,color:#fff
    classDef ray fill:#f77f00,color:#fff
    classDef cathie fill:#9b59b6,color:#fff
    classDef mcp fill:#52b788,color:#fff
    classDef researcher fill:#0078d4,color:#fff
    classDef mcp_res fill:#74c69d,color:#000
```

### The Four Traders

| Trader | Inspired By | Strategy | Model (multi-model mode) |
|--------|-------------|----------|--------------------------|
| **Warren** | Warren Buffett | Value investing, long-term, fundamental analysis | GPT 4.1 Mini |
| **George** | George Soros | Aggressive macro, contrarian, geopolitical events | DeepSeek V3 |
| **Ray** | Ray Dalio | Systematic, risk parity, diversified across assets | Gemini 2.5 Flash |
| **Cathie** | Cathie Wood | Disruptive innovation, crypto ETFs, high volatility | Grok 3 Mini |

### The Researcher — Agent as Tool

```python
# The researcher is turned into a tool using .as_tool()
researcher = Agent(name="Researcher", instructions=..., mcp_servers=mcp_servers)
researcher_tool = researcher.as_tool(
    tool_name="Researcher",
    tool_description="Researches online for news and opportunities."
)

# Trader uses researcher as just another tool
trader = Agent(
    name="Warren",
    instructions=trader_instructions("Warren"),
    tools=[researcher_tool],       # researcher as a tool!
    mcp_servers=trader_mcp_servers  # + trader's own MCP servers
)
```

```mermaid
graph LR
    TRADER["Trader Agent"]:::trader -->|"calls tool"| RES_TOOL["Researcher<br/>(agent.as_tool)"]:::res
    RES_TOOL -->|"uses"| BRAVE["Brave Search"]:::mcp
    RES_TOOL -->|"uses"| FETCH["Fetch"]:::mcp
    RES_TOOL -->|"uses"| MEM["Memory"]:::mcp
    TRADER -->|"uses directly"| ACC["Accounts"]:::mcp2
    TRADER -->|"uses directly"| PUSH["Push"]:::mcp2
    TRADER -->|"uses directly"| MKT["Market Data"]:::mcp2

    classDef trader fill:#0078d4,color:#fff
    classDef res fill:#f77f00,color:#fff
    classDef mcp fill:#52b788,color:#fff
    classDef mcp2 fill:#2d6a4f,color:#fff
```

---

## 9. The Trading Floor — Running 4 Agents in a Loop

### File Structure

```
6_mcp/
├── app.py              ← Gradio UI (portfolio viewer)
├── trading_floor.py    ← Main loop (runs traders every N minutes)
├── traders.py          ← Trader class (agent + MCP wiring)
├── templates.py        ← System prompts & user messages
├── mcp_params.py       ← MCP server configurations
├── accounts_server.py  ← MCP Server: account management
├── accounts_client.py  ← MCP Client: reads resources
├── accounts.py         ← Account business logic + SQLite
├── market_server.py    ← MCP Server: stock prices
├── market.py           ← Polygon API wrapper with caching
├── push_server.py      ← MCP Server: push notifications
├── tracers.py          ← Custom OpenAI trace processor
├── reset.py            ← Initialize 4 traders with strategies
├── database.py         ← SQLite database setup
└── memory/             ← Knowledge graph DBs per trader
```

### The Core Loop (trading_floor.py)

```python
async def run_every_n_minutes():
    traders = create_traders()   # Warren, George, Ray, Cathie
    while True:
        if RUN_EVEN_WHEN_MARKET_IS_CLOSED or is_market_open():
            await asyncio.gather(*[trader.run() for trader in traders])
        await asyncio.sleep(RUN_EVERY_N_MINUTES * 60)
```

### What happens each cycle

```mermaid
sequenceDiagram
    participant TF as Trading Floor
    participant T as Trader (x4)
    participant R as Researcher
    participant MCP as MCP Servers

    TF->>T: run() (all 4 in parallel)
    T->>MCP: Read account & strategy (resource)
    T->>R: "Research latest news on my holdings"
    R->>MCP: Brave Search + Fetch + Memory
    MCP-->>R: Search results, web pages, stored knowledge
    R-->>T: Research findings
    T->>MCP: Check stock prices
    MCP-->>T: Price data
    T->>T: Make trading decision
    T->>MCP: buy_shares() / sell_shares()
    T->>MCP: push("Summary of trades")
    T-->>TF: 2-3 sentence portfolio appraisal
    Note over TF: Sleep N minutes, then repeat
```

### Alternating behavior

Each trader alternates between two modes:

| Cycle | Mode | Focus |
|-------|------|-------|
| Odd | **Trade** | Look for NEW opportunities, execute trades |
| Even | **Rebalance** | Review existing portfolio, adjust positions |

### Configuration (.env)

```env
RUN_EVERY_N_MINUTES=60              # How often to run (default: 60)
RUN_EVEN_WHEN_MARKET_IS_CLOSED=False # Run outside market hours?
USE_MANY_MODELS=False               # Use DeepSeek, Gemini, Grok too?
POLYGON_PLAN=free                   # free | paid | realtime
```

### Running the system

```bash
# Terminal 1: Start the Gradio UI
cd 6_mcp
uv run app.py

# Terminal 2: Start the trading loop
cd 6_mcp
uv run trading_floor.py
```

---

## 10. Cheat Sheet & Key Patterns

### Essential Imports

```python
# OpenAI Agents SDK + MCP
from agents import Agent, Runner, trace, Tool, FunctionTool
from agents.mcp import MCPServerStdio

# Building MCP Servers
from mcp.server.fastmcp import FastMCP

# Building MCP Clients
import mcp
from mcp.client.stdio import stdio_client
from mcp import StdioServerParameters
```

### MCP Server Pattern (FastMCP)

```python
mcp = FastMCP("my_server")

@mcp.tool()
async def my_tool(arg: str) -> str:
    """Description for the LLM. Args: arg: description"""
    return do_something(arg)

@mcp.resource("myapp://data/{id}")
async def my_resource(id: str) -> str:
    return get_data(id)

if __name__ == "__main__":
    mcp.run(transport='stdio')
```

### MCP Server Params Pattern

```python
# Python server
{"command": "uv", "args": ["run", "my_server.py"]}

# Python package (from PyPI)
{"command": "uvx", "args": ["mcp-server-fetch"]}

# Node server
{"command": "npx", "args": ["-y", "@org/server-name"]}

# With env vars
{"command": "npx", "args": [...], "env": {"API_KEY": "..."}}
```

### Agent with MCP Servers

```python
async with MCPServerStdio(params=params) as server:
    agent = Agent(name="x", instructions="...", model="gpt-4.1-mini", mcp_servers=[server])
    result = await Runner.run(agent, "do something")
```

### Agent as Tool (nested agents)

```python
researcher = Agent(name="Researcher", instructions="...", mcp_servers=[...])
researcher_tool = researcher.as_tool(tool_name="Researcher", tool_description="...")
trader = Agent(name="Trader", tools=[researcher_tool], mcp_servers=[...])
```

### AsyncExitStack (clean multi-server setup)

```python
from contextlib import AsyncExitStack

async with AsyncExitStack() as stack:
    servers = [
        await stack.enter_async_context(MCPServerStdio(p))
        for p in param_list
    ]
    # all servers connected, use them here
```

### Full Concept Map

```mermaid
graph LR
    subgraph "MCP Protocol"
        SERVER["MCP Server<br/>(FastMCP)"]:::server
        CLIENT["MCP Client<br/>(stdio_client)"]:::client
        TOOLS["Tools<br/>(@mcp.tool)"]:::tools
        RESOURCES["Resources<br/>(@mcp.resource)"]:::res
    end

    subgraph "OpenAI Agents SDK"
        AGENT["Agent"]:::agent
        RUNNER["Runner.run()"]:::runner
        TRACE["trace()"]:::trace
        ASTOOL["agent.as_tool()"]:::astool
    end

    subgraph "Transports"
        STDIO["stdio<br/>(subprocess)"]:::transport
        SSE["SSE/HTTP<br/>(network)"]:::transport
    end

    SERVER --> TOOLS
    SERVER --> RESOURCES
    CLIENT <--> SERVER
    STDIO --> CLIENT
    SSE --> CLIENT
    AGENT -->|"mcp_servers=[...]"| CLIENT
    RUNNER --> AGENT
    TRACE --> RUNNER
    AGENT --> ASTOOL
    ASTOOL -->|"nested agent"| AGENT

    classDef server fill:#2d6a4f,color:#fff
    classDef client fill:#f77f00,color:#fff
    classDef tools fill:#0078d4,color:#fff
    classDef res fill:#52b788,color:#fff
    classDef agent fill:#d62828,color:#fff
    classDef runner fill:#1b4332,color:#fff
    classDef trace fill:#74c69d,color:#000
    classDef astool fill:#9b59b6,color:#fff
    classDef transport fill:#95d5b2,color:#000
```

---

## 📋 Quick Reference: Lab → Topic Mapping

| Day | Lab | Topics Covered |
|-----|-----|----------------|
| **Day 1** (Videos 108–113) | `1_lab1.ipynb` | MCP intro ("USB-C of AI"), Hosts/Clients/Servers, `MCPServerStdio`, using Fetch/Playwright/Filesystem MCP servers with OpenAI Agents SDK, multiple servers in one agent, MCP marketplaces, security |
| **Day 2** (Videos 114–117) | `2_lab2.ipynb` | Building custom MCP server (`FastMCP`, `@mcp.tool`, `@mcp.resource`), `accounts_server.py`, building custom MCP client (`stdio_client`, `ClientSession`), converting MCP tools → OpenAI `FunctionTool` |
| **Day 3** (Videos 118–121) | `3_lab3.ipynb` | Three types of MCP servers (local, local+API, remote), Knowledge-graph memory (`mcp-memory-libsql`), Brave Search, Polygon.io market data (free + paid), `market_server.py` |
| **Day 4** (Videos 122–125) | `4_lab4.ipynb` | Autonomous Traders capstone, Researcher agent (`agent.as_tool()`), Trader agent with 6+ MCP servers, `AsyncExitStack`, MCP resources for account/strategy, `traders.py`, `mcp_params.py`, `templates.py` |
| **Day 5** (Videos 126–130) | `5_lab5.ipynb` | 4 traders (Warren/George/Ray/Cathie), `trading_floor.py` loop, `reset.py` strategies, custom tracers, Gradio UI (`app.py`), multi-model support, `asyncio.gather`, framework comparison, 10 lessons for building agents |

---

*Generated as a fast-track reference for the MCP (Model Context Protocol) module — the course finale.*
