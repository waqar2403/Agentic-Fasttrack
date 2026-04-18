# 🧩 OpenAI Agents SDK Fast-Track Reference Guide

> **Everything you need to know — to the point, no fluff.**  
> Covers all 5 days (4 labs + Deep Research capstone) of the OpenAI Agents SDK module.

---

## 📑 Table of Contents

| # | Topic | Lab |
|---|-------|-----|
| 1 | [What is OpenAI Agents SDK & Core Philosophy](#1-what-is-openai-agents-sdk--core-philosophy) | Day 1 |
| 2 | [Agent, Runner, Trace — The Three Primitives](#2-agent-runner-trace--the-three-primitives) | Day 1 |
| 3 | [Tools: @function_tool & Agent-as-Tool](#3-tools-function_tool--agent-as-tool) | Day 2 |
| 4 | [Handoffs vs Tools — Agent Collaboration](#4-handoffs-vs-tools--agent-collaboration) | Day 2 |
| 5 | [Parallel Execution with asyncio](#5-parallel-execution-with-asyncio) | Day 2 |
| 6 | [Multi-Model Integration (Gemini, DeepSeek, Groq)](#6-multi-model-integration-gemini-deepseek-groq) | Day 3 |
| 7 | [Structured Outputs (Pydantic)](#7-structured-outputs-pydantic) | Day 3 |
| 8 | [Input Guardrails — Safety & Validation](#8-input-guardrails--safety--validation) | Day 3 |
| 9 | [WebSearchTool & Hosted Tools](#9-websearchtool--hosted-tools) | Day 4 |
| 10 | [The Deep Research Pipeline — Capstone](#10-the-deep-research-pipeline--capstone) | Day 4–5 |
| 11 | [Cheat Sheet & Key Patterns](#11-cheat-sheet--key-patterns) | — |

---

## 1. What is OpenAI Agents SDK & Core Philosophy

**OpenAI Agents SDK** = A lightweight Python framework for building AI agent systems with tools, handoffs, and tracing.

### Core Philosophy

> **Ridiculously simple.** Three primitives: `Agent`, `Runner`, `trace`.  
> Everything else — tools, handoffs, guardrails — is built on top.

### How it compares

| Feature | OpenAI Agents SDK | CrewAI | LangGraph | AutoGen |
|---------|-------------------|--------|-----------|---------|
| Lines to "Hello World" | 3 | ~20 | ~15 | ~10 |
| Config approach | Pure Python | YAML + Python | Pure Python | Pure Python |
| Tracing | Built-in (OpenAI platform) | Via LangSmith | Via LangSmith | Manual |
| Agent collaboration | Handoffs + Tools | Tasks + Context | Graph edges | Teams / Core |
| Multi-model | ✅ via `OpenAIChatCompletionsModel` | ✅ via YAML | ✅ via LangChain | ✅ via model clients |
| Guardrails | ✅ `@input_guardrail` | ✗ | ✗ | ✗ |

```mermaid
graph LR
    A["Agent<br/>(name + instructions + model)"]:::agent
    R["Runner.run(agent, message)"]:::runner
    T["trace('name')"]:::trace
    A --> R --> RESULT["result.final_output"]:::result
    T -.->|"wraps"| R

    classDef agent fill:#0078d4,color:#fff
    classDef runner fill:#2d6a4f,color:#fff
    classDef trace fill:#f77f00,color:#fff
    classDef result fill:#52b788,color:#fff
```

---

## 2. Agent, Runner, Trace — The Three Primitives

### Agent — define who the agent is

```python
from agents import Agent

agent = Agent(
    name="Jokester",               # Display name
    instructions="You are a joke teller",  # System prompt
    model="gpt-4o-mini"            # Which LLM to use
)
```

### Runner — run the agent

```python
from agents import Runner

result = await Runner.run(agent, "Tell a joke about AI Agents")
print(result.final_output)   # The agent's response
```

### trace — monitor execution on OpenAI platform

```python
from agents import trace

with trace("Telling a joke"):
    result = await Runner.run(agent, "Tell a joke")

# View at: https://platform.openai.com/traces
```

### Streaming

```python
from openai.types.responses import ResponseTextDeltaEvent

result = Runner.run_streamed(agent, input="Write an email")
async for event in result.stream_events():
    if event.type == "raw_response_event" and isinstance(event.data, ResponseTextDeltaEvent):
        print(event.data.delta, end="", flush=True)
```

---

## 3. Tools: @function_tool & Agent-as-Tool

### `@function_tool` — turn any function into a tool

```python
from agents import function_tool

@function_tool
def send_email(subject: str, html_body: str) -> dict:
    """Send out an email with the given subject and HTML body"""
    # Your logic here
    return {"status": "success"}
```

> **That's it.** The decorator automatically generates the JSON schema (the boilerplate you used to write manually). The docstring becomes the tool description.

### `agent.as_tool()` — turn an agent into a tool

```python
sales_agent = Agent(name="Sales Agent", instructions="Write cold emails", model="gpt-4o-mini")

# Convert to a tool another agent can use
tool = sales_agent.as_tool(
    tool_name="sales_agent",
    tool_description="Write a cold sales email"
)
```

### Use tools in an agent

```python
manager = Agent(
    name="Manager",
    instructions="Use your tools to generate emails, then send the best one.",
    tools=[tool1, tool2, tool3, send_email],   # mix function tools + agent tools
    model="gpt-4o-mini"
)
```

```mermaid
graph TD
    MGR["👔 Manager Agent"]:::mgr
    MGR -->|"calls tool"| SA1["🤖 Sales Agent 1<br/>(as_tool)"]:::tool
    MGR -->|"calls tool"| SA2["🤖 Sales Agent 2<br/>(as_tool)"]:::tool
    MGR -->|"calls tool"| SA3["🤖 Sales Agent 3<br/>(as_tool)"]:::tool
    MGR -->|"calls tool"| EMAIL["📧 send_email<br/>(@function_tool)"]:::func

    classDef mgr fill:#d62828,color:#fff
    classDef tool fill:#0078d4,color:#fff
    classDef func fill:#2d6a4f,color:#fff
```

---

## 4. Handoffs vs Tools — Agent Collaboration

### Two ways agents can collaborate

| Method | Control flow | Use when |
|--------|-------------|----------|
| **Tools** (`as_tool`) | Control returns to caller | Manager needs results back to decide |
| **Handoffs** | Control passes to the other agent | Delegating entirely (fire-and-forget) |

```mermaid
graph TD
    subgraph "Agent as Tool"
        M1["Manager"]:::mgr -->|"call"| A1["Agent"]:::agent
        A1 -->|"return result"| M1
    end

    subgraph "Handoff"
        M2["Manager"]:::mgr -->|"handoff"| A2["Agent"]:::agent
        A2 -->|"takes over completely"| END["Done"]:::done
    end

    classDef mgr fill:#d62828,color:#fff
    classDef agent fill:#0078d4,color:#fff
    classDef done fill:#52b788,color:#fff
```

### Handoff example

```python
# Create the agent that will be handed off to
emailer_agent = Agent(
    name="Email Manager",
    instructions="Format and send the email.",
    tools=[subject_tool, html_tool, send_html_email],
    model="gpt-4o-mini",
    handoff_description="Convert an email to HTML and send it"  # ← description for handoff
)

# Manager uses tools + handoffs
sales_manager = Agent(
    name="Sales Manager",
    instructions="Generate emails with tools, then handoff the best one to Email Manager.",
    tools=[tool1, tool2, tool3],        # tools: control returns
    handoffs=[emailer_agent],           # handoffs: control passes
    model="gpt-4o-mini"
)
```

> **Key insight from the course:** Adding `handoffs` is "the 1 line that changed this from being an Agentic 'workflow' to an 'agent'" under Anthropic's definition — the agent autonomously decides when to hand off.

---

## 5. Parallel Execution with asyncio

### Run multiple agents in parallel

```python
import asyncio

message = "Write a cold sales email"

with trace("Parallel cold emails"):
    results = await asyncio.gather(
        Runner.run(sales_agent1, message),
        Runner.run(sales_agent2, message),
        Runner.run(sales_agent3, message),
    )

outputs = [result.final_output for result in results]
```

### Pattern: Generate → Pick → Send

```mermaid
graph TD
    MSG["Message"]:::input
    MSG --> SA1["Agent 1"]:::agent
    MSG --> SA2["Agent 2"]:::agent
    MSG --> SA3["Agent 3"]:::agent
    SA1 -->|"draft"| PICKER["Picker Agent<br/>'pick the best'"]:::picker
    SA2 -->|"draft"| PICKER
    SA3 -->|"draft"| PICKER
    PICKER -->|"best email"| SEND["Send"]:::send

    classDef input fill:#f77f00,color:#fff
    classDef agent fill:#0078d4,color:#fff
    classDef picker fill:#d62828,color:#fff
    classDef send fill:#52b788,color:#fff
```

```python
# Generate 3 drafts in parallel
results = await asyncio.gather(
    Runner.run(sales_agent1, message),
    Runner.run(sales_agent2, message),
    Runner.run(sales_agent3, message),
)
outputs = [r.final_output for r in results]

# Pick the best
emails = "Emails:\n\n" + "\n\nEmail:\n\n".join(outputs)
best = await Runner.run(picker_agent, emails)
```

---

## 6. Multi-Model Integration (Gemini, DeepSeek, Groq)

### Any OpenAI-compatible endpoint works

```python
from openai import AsyncOpenAI
from agents import OpenAIChatCompletionsModel

# Define endpoints
GEMINI_BASE_URL  = "https://generativelanguage.googleapis.com/v1beta/openai/"
DEEPSEEK_BASE_URL = "https://api.deepseek.com/v1"
GROQ_BASE_URL     = "https://api.groq.com/openai/v1"

# Create clients
deepseek_client = AsyncOpenAI(base_url=DEEPSEEK_BASE_URL, api_key=deepseek_api_key)
gemini_client   = AsyncOpenAI(base_url=GEMINI_BASE_URL, api_key=google_api_key)
groq_client     = AsyncOpenAI(base_url=GROQ_BASE_URL, api_key=groq_api_key)

# Create model objects
deepseek_model = OpenAIChatCompletionsModel(model="deepseek-chat", openai_client=deepseek_client)
gemini_model   = OpenAIChatCompletionsModel(model="gemini-2.0-flash", openai_client=gemini_client)
llama_model    = OpenAIChatCompletionsModel(model="llama-3.3-70b-versatile", openai_client=groq_client)

# Use in agents
agent1 = Agent(name="DeepSeek Agent", instructions="...", model=deepseek_model)
agent2 = Agent(name="Gemini Agent", instructions="...", model=gemini_model)
agent3 = Agent(name="Llama Agent", instructions="...", model=llama_model)
```

```mermaid
graph TD
    subgraph "Multi-Model Agents"
        A1["Agent 1<br/>DeepSeek"]:::ds
        A2["Agent 2<br/>Gemini"]:::gem
        A3["Agent 3<br/>Llama 3.3 (Groq)"]:::groq
    end

    subgraph "Endpoints"
        DS["api.deepseek.com"]:::ep
        GEM["generativelanguage.googleapis.com"]:::ep
        GRQ["api.groq.com"]:::ep
    end

    A1 --> DS
    A2 --> GEM
    A3 --> GRQ

    classDef ds fill:#0078d4,color:#fff
    classDef gem fill:#f77f00,color:#fff
    classDef groq fill:#2d6a4f,color:#fff
    classDef ep fill:#95d5b2,color:#000
```

### Pattern

```
AsyncOpenAI(base_url=..., api_key=...) → OpenAIChatCompletionsModel(model=..., openai_client=...) → Agent(model=...)
```

---

## 7. Structured Outputs (Pydantic)

### Use `output_type` on the Agent

```python
from pydantic import BaseModel, Field

class WebSearchItem(BaseModel):
    reason: str = Field(description="Why this search matters")
    query: str = Field(description="The search term")

class WebSearchPlan(BaseModel):
    searches: list[WebSearchItem] = Field(description="Searches to perform")

planner = Agent(
    name="Planner",
    instructions="Given a query, plan web searches.",
    model="gpt-4o-mini",
    output_type=WebSearchPlan    # ← structured output!
)

result = await Runner.run(planner, "AI Agent frameworks 2025")
plan = result.final_output       # This is a WebSearchPlan object!
plan.searches[0].query           # "AI agent frameworks comparison 2025"
```

### Nested structured outputs for reports

```python
class ReportData(BaseModel):
    short_summary: str = Field(description="2-3 sentence summary")
    markdown_report: str = Field(description="The full report in markdown")
    follow_up_questions: list[str] = Field(description="Suggested further research")

writer = Agent(
    name="Writer",
    instructions="Write a detailed research report.",
    model="gpt-4o-mini",
    output_type=ReportData
)
```

### Structured output comparison across frameworks

| Framework | How to define | Where to set |
|-----------|---------------|-------------|
| **OpenAI Agents SDK** | `output_type=MyModel` | On the **Agent** |
| **LangGraph** | `llm.with_structured_output(MyModel)` | On the **LLM** |
| **CrewAI** | `output_pydantic=MyModel` | On the **Task** |
| **AutoGen** | `output_content_type=MyModel` | On the **Agent** |

---

## 8. Input Guardrails — Safety & Validation

### What are guardrails?

A check that runs **before** the agent processes input. If the guardrail triggers, the agent is blocked.

```mermaid
graph LR
    INPUT["User Message"]:::input --> GUARD["🛡️ Guardrail<br/>(checks input)"]:::guard
    GUARD -->|"OK"| AGENT["🤖 Agent"]:::agent
    GUARD -->|"BLOCKED"| REJECT["❌ Rejected"]:::reject

    classDef input fill:#f77f00,color:#fff
    classDef guard fill:#d62828,color:#fff
    classDef agent fill:#0078d4,color:#fff
    classDef reject fill:#666,color:#fff
```

### Implementation

```python
from agents import input_guardrail, GuardrailFunctionOutput
from pydantic import BaseModel

# Step 1: Define a structured output for the check
class NameCheckOutput(BaseModel):
    is_name_in_message: bool
    name: str

# Step 2: Create a guardrail agent
guardrail_agent = Agent(
    name="Name check",
    instructions="Check if the user includes someone's personal name.",
    output_type=NameCheckOutput,
    model="gpt-4o-mini"
)

# Step 3: Define the guardrail function
@input_guardrail
async def guardrail_against_name(ctx, agent, message):
    result = await Runner.run(guardrail_agent, message, context=ctx.context)
    return GuardrailFunctionOutput(
        output_info={"found_name": result.final_output},
        tripwire_triggered=result.final_output.is_name_in_message  # True = BLOCK
    )

# Step 4: Attach to an agent
safe_agent = Agent(
    name="Safe Manager",
    instructions="...",
    tools=[...],
    model="gpt-4o-mini",
    input_guardrails=[guardrail_against_name]   # ← guardrail attached!
)
```

### How it works

1. User sends message
2. `guardrail_against_name` runs the `guardrail_agent` to check for names
3. If `tripwire_triggered=True` → agent is blocked, raises exception
4. If `tripwire_triggered=False` → agent proceeds normally

---

## 9. WebSearchTool & Hosted Tools

### OpenAI provides hosted tools

| Tool | Purpose | Cost |
|------|---------|------|
| `WebSearchTool` | Search the web | ~$0.025 per call |
| `FileSearchTool` | Search OpenAI Vector Stores | Varies |
| `ComputerTool` | Automate computer use | Varies |

### Using WebSearchTool

```python
from agents import Agent, WebSearchTool
from agents.model_settings import ModelSettings

search_agent = Agent(
    name="Search agent",
    instructions="Search the web and produce concise summaries.",
    tools=[WebSearchTool(search_context_size="low")],   # "low" = cheaper
    model="gpt-4o-mini",
    model_settings=ModelSettings(tool_choice="required")  # force tool use
)

result = await Runner.run(search_agent, "Latest AI frameworks 2025")
```

### `ModelSettings` — fine-tune behavior

```python
from agents.model_settings import ModelSettings

Agent(
    ...,
    model_settings=ModelSettings(
        tool_choice="required"   # Agent MUST use a tool (won't just answer)
    )
)
```

---

## 10. The Deep Research Pipeline — Capstone

### What it does

A multi-agent pipeline that plans searches, executes them in parallel, writes a detailed report, and emails it.

```mermaid
graph TD
    QUERY["🔎 User Query"]:::input --> PLANNER["📋 Planner Agent<br/>output_type=WebSearchPlan<br/>(gpt-4o-mini)"]:::planner
    PLANNER -->|"N search items"| S1["🔍 Search Agent 1"]:::search
    PLANNER -->|"N search items"| S2["🔍 Search Agent 2"]:::search
    PLANNER -->|"N search items"| SN["🔍 Search Agent N"]:::search
    S1 -->|"summary"| WRITER["✍️ Writer Agent<br/>output_type=ReportData<br/>(gpt-4o-mini)"]:::writer
    S2 -->|"summary"| WRITER
    SN -->|"summary"| WRITER
    WRITER -->|"markdown report"| EMAIL["📧 Email Agent<br/>+ send_email tool"]:::email
    WRITER --> UI["🖥️ Gradio UI"]:::ui

    classDef input fill:#f77f00,color:#fff
    classDef planner fill:#d62828,color:#fff
    classDef search fill:#0078d4,color:#fff
    classDef writer fill:#2d6a4f,color:#fff
    classDef email fill:#52b788,color:#fff
    classDef ui fill:#9b59b6,color:#fff
```

### The 4 Agents

| Agent | Role | Key Feature |
|-------|------|-------------|
| **Planner** | Decides what to search | `output_type=WebSearchPlan` (structured) |
| **Search** | Executes web searches | `WebSearchTool` + `tool_choice="required"` |
| **Writer** | Writes the report | `output_type=ReportData` (structured) |
| **Email** | Formats & sends report | `@function_tool` for SendGrid |

### The Pipeline Flow

```python
# 1. Plan
search_plan = await Runner.run(planner_agent, f"Query: {query}")

# 2. Search (parallel!)
tasks = [asyncio.create_task(search(item)) for item in search_plan.searches]
search_results = await asyncio.gather(*tasks)

# 3. Write
report = await Runner.run(writer_agent, f"Query: {query}\nResults: {search_results}")

# 4. Email
await Runner.run(email_agent, report.markdown_report)
```

### File Structure (Production Refactor)

```
deep_research/
├── deep_research.py       ← Gradio UI entry point
├── research_manager.py    ← Orchestrator (yields status updates)
├── planner_agent.py       ← Planner agent + Pydantic schemas
├── search_agent.py        ← Search agent + WebSearchTool
├── writer_agent.py        ← Writer agent + ReportData schema
└── email_agent.py         ← Email agent + @function_tool
```

### ResearchManager — the orchestrator

```python
class ResearchManager:
    async def run(self, query: str):
        trace_id = gen_trace_id()
        with trace("Research trace", trace_id=trace_id):
            yield f"View trace: ...{trace_id}"
            search_plan = await self.plan_searches(query)
            yield "Searches planned..."
            search_results = await self.perform_searches(search_plan)
            yield "Searches complete..."
            report = await self.write_report(query, search_results)
            yield "Report written..."
            await self.send_email(report)
            yield "Email sent"
            yield report.markdown_report
```

> Uses Python's `async yield` to stream status updates to the Gradio UI in real-time.

### Running the Deep Research app

```bash
cd 2_openai/deep_research
uv run deep_research.py
```

---

## 11. Cheat Sheet & Key Patterns

### Essential Imports

```python
# Core
from agents import Agent, Runner, trace, function_tool

# Structured outputs & guardrails
from pydantic import BaseModel, Field
from agents import input_guardrail, GuardrailFunctionOutput

# Multi-model
from openai import AsyncOpenAI
from agents import OpenAIChatCompletionsModel

# Hosted tools
from agents import WebSearchTool
from agents.model_settings import ModelSettings

# Async
import asyncio
```

### Agent Creation Patterns

```python
# Basic agent
Agent(name="X", instructions="...", model="gpt-4o-mini")

# With tools
Agent(name="X", instructions="...", tools=[my_tool], model="gpt-4o-mini")

# With handoffs
Agent(name="X", instructions="...", handoffs=[other_agent], model="gpt-4o-mini")

# With structured output
Agent(name="X", instructions="...", output_type=MyModel, model="gpt-4o-mini")

# With guardrails
Agent(name="X", instructions="...", input_guardrails=[my_guardrail], model="gpt-4o-mini")

# With external model
Agent(name="X", instructions="...", model=OpenAIChatCompletionsModel(model="...", openai_client=...))
```

### Tool Patterns

```python
# Function tool
@function_tool
def my_tool(arg: str) -> str:
    """Description for the LLM"""
    return "result"

# Agent as tool
tool = agent.as_tool(tool_name="name", tool_description="what it does")
```

### Running Patterns

```python
# Single run
result = await Runner.run(agent, "message")

# With trace
with trace("name"):
    result = await Runner.run(agent, "message")

# Streaming
result = Runner.run_streamed(agent, input="message")

# Parallel
results = await asyncio.gather(
    Runner.run(agent1, msg), Runner.run(agent2, msg), Runner.run(agent3, msg)
)
```

### Full Concept Map

```mermaid
graph LR
    subgraph "Core Primitives"
        AGENT["Agent<br/>name + instructions"]:::agent
        RUNNER["Runner.run()"]:::runner
        TRACE["trace()"]:::trace
    end

    subgraph "Collaboration"
        TOOL_F["@function_tool"]:::tool
        TOOL_A["agent.as_tool()"]:::tool
        HANDOFF["handoffs=[agent]"]:::handoff
    end

    subgraph "Advanced"
        STRUCT["output_type<br/>(Pydantic)"]:::struct
        GUARD["input_guardrails"]:::guard
        MULTI["OpenAIChatCompletionsModel<br/>(multi-model)"]:::multi
        WEB["WebSearchTool"]:::web
    end

    AGENT --> RUNNER
    TRACE --> RUNNER
    TOOL_F --> AGENT
    TOOL_A --> AGENT
    HANDOFF --> AGENT
    STRUCT --> AGENT
    GUARD --> AGENT
    MULTI --> AGENT
    WEB --> AGENT

    classDef agent fill:#0078d4,color:#fff
    classDef runner fill:#2d6a4f,color:#fff
    classDef trace fill:#f77f00,color:#fff
    classDef tool fill:#52b788,color:#fff
    classDef handoff fill:#d62828,color:#fff
    classDef struct fill:#9b59b6,color:#fff
    classDef guard fill:#1b4332,color:#fff
    classDef multi fill:#74c69d,color:#000
    classDef web fill:#95d5b2,color:#000
```

---

## 📋 Quick Reference: Day → Topic Mapping

| Day | Lab | Topics Covered |
|-----|-----|----------------|
| **Day 1** | `1_lab1.ipynb` | Async Python, `Agent`, `Runner.run()`, `trace()`, OpenAI Traces platform, minimal agent creation |
| **Day 2** | `2_lab2.ipynb` | `@function_tool`, SendGrid email, `agent.as_tool()`, `asyncio.gather` (parallel), agent-as-picker pattern, `handoffs` vs tools, Sales Manager orchestration, streaming with `run_streamed` |
| **Day 3** | `3_lab3.ipynb` | Multi-model (`OpenAIChatCompletionsModel`, DeepSeek/Gemini/Groq endpoints), structured outputs (`output_type` + Pydantic), input guardrails (`@input_guardrail`, `GuardrailFunctionOutput`, `tripwire_triggered`) |
| **Day 4** | `4_lab4.ipynb` | `WebSearchTool` (hosted), `ModelSettings(tool_choice="required")`, Deep Research pipeline (Planner → Search → Writer → Email), structured schemas (`WebSearchPlan`, `ReportData`), parallel search with `asyncio.create_task` |
| **Day 5** | `deep_research/` | Production refactor into modules, `ResearchManager` orchestrator, async generators (`yield`), Gradio UI (`deep_research.py`), `gen_trace_id()`, deployment to HuggingFace Spaces |

### The Sales Outreach Project (Labs 1–3) — Building Blocks

```
Lab 1: Agent → Runner → Trace (basics)
Lab 2: + @function_tool + as_tool + asyncio.gather + handoffs
Lab 3: + multi-model + structured output + guardrails
```

### The Deep Research Project (Labs 4–5) — Capstone

```
Lab 4: Planner → parallel Search → Writer → Email (in notebook)
Lab 5: Refactored into modules + Gradio UI + deployment
```

---

*Generated as a fast-track reference for the OpenAI Agents SDK module.*
