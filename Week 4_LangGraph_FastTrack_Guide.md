# 🧠 LangGraph Fast-Track Reference Guide

> **Everything you need to know — to the point, no fluff.**  
> Covers all 5 days (4 labs + final project) of the LangGraph module.

---

## 📑 Table of Contents

| # | Topic | Lab |
|---|-------|-----|
| 1 | [What is LangGraph & Why Use It](#1-what-is-langgraph--why-use-it) | Day 1 |
| 2 | [The 5-Step Recipe](#2-the-5-step-recipe-core-pattern) | Day 1 |
| 3 | [State, Annotated & Reducers](#3-state-annotated--reducers) | Day 1-2 |
| 4 | [Tool Calling & Conditional Edges](#4-tool-calling--conditional-edges) | Day 2 |
| 5 | [Memory: Super-Steps & Checkpointing](#5-memory-super-steps-checkpointing--sqlite) | Day 2 |
| 6 | [Async & Playwright Browser Tools](#6-async-langgraph--playwright-browser-tools) | Day 3 |
| 7 | [Structured Outputs (Pydantic)](#7-structured-outputs-pydantic) | Day 4 |
| 8 | [Multi-Agent: Worker + Evaluator](#8-multi-agent-worker--evaluator-pattern) | Day 4 |
| 9 | [The Sidekick Project](#9-the-sidekick-project--full-architecture) | Day 5 |
| 10 | [Cheat Sheet & Key Patterns](#10-cheat-sheet--key-patterns) | — |

---

## 1. What is LangGraph & Why Use It

**LangGraph** = A framework for building **stateful, multi-step agent workflows** as directed graphs.

### Key Insight

- LangGraph is about **Python functions as nodes** connected by **edges** — it does NOT require LLMs.
- It gives you **fine-grained control** over agent flow vs. higher-level frameworks (CrewAI, AutoGen).
- Built on top of LangChain but can be used independently.

### When to use LangGraph over alternatives

| Feature | LangGraph | CrewAI | OpenAI Agents |
|---------|-----------|--------|---------------|
| Control over flow | Full (edges, routing) | Role-based | API-driven |
| State management | Built-in (reducers, checkpoints) | Implicit | Manual |
| Tool integration | LangChain ecosystem | LangChain | Function calling |
| Multi-agent | Graph-native | Crew/Task | Handoffs |
| Persistence | Checkpointer (Memory/SQLite) | Limited | Thread-based |

---

## 2. The 5-Step Recipe (Core Pattern)

Every LangGraph program follows this exact pattern:

```
Step 1: Define State       → What data flows through the graph
Step 2: Create StateGraph  → Initialize builder with State class
Step 3: Add Nodes          → Python functions that transform state
Step 4: Add Edges          → Connections between nodes (+ conditional)
Step 5: Compile            → Freeze the graph, ready to invoke
```

```mermaid
graph TD
    A["1. Define State"] --> B["2. StateGraph(State)"]
    B --> C["3. add_node()"]
    C --> D["4. add_edge() / add_conditional_edges()"]
    D --> E["5. compile()"]
    E --> F["invoke() or ainvoke()"]
    
    style A fill:#2d6a4f,color:#fff
    style B fill:#40916c,color:#fff
    style C fill:#52b788,color:#fff
    style D fill:#74c69d,color:#fff
    style E fill:#95d5b2,color:#000
    style F fill:#b7e4c7,color:#000
```

### Minimal Example (5 steps in one shot)

```python
from typing import Annotated
from typing_extensions import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv(override=True)

# Step 1: Define State
class State(TypedDict):
    messages: Annotated[list, add_messages]

# Step 2: Create graph builder
graph_builder = StateGraph(State)

# Step 3: Add node (any Python function!)
llm = ChatOpenAI(model="gpt-4o-mini")

def chatbot(state: State):
    return {"messages": [llm.invoke(state["messages"])]}

graph_builder.add_node("chatbot", chatbot)

# Step 4: Add edges
graph_builder.add_edge(START, "chatbot")
graph_builder.add_edge("chatbot", END)

# Step 5: Compile
graph = graph_builder.compile()

# Run it
result = graph.invoke({"messages": [{"role": "user", "content": "Hello!"}]})
print(result["messages"][-1].content)
```

---

## 3. State, Annotated & Reducers

### State = The data that flows through the graph

Two common ways to define it:

```python
# Option A: TypedDict (most common)
class State(TypedDict):
    messages: Annotated[list, add_messages]

# Option B: Pydantic BaseModel
class State(BaseModel):
    messages: Annotated[list, add_messages]
```

### What is `Annotated`?

Python's `Annotated` lets you attach extra metadata to type hints:

```python
# Normal type hint:
messages: list

# With Annotated — tells LangGraph HOW to update this field:
messages: Annotated[list, add_messages]
#                    ^^^^  ^^^^^^^^^^^^
#                    type   reducer function
```

### What is a Reducer?

A **reducer** is a function that tells LangGraph how to merge new values with old values.

| Scenario | Behavior |
|----------|----------|
| `Annotated[list, add_messages]` | **Appends** new messages to the list |
| Plain field (no `Annotated`) | **Overwrites** the value entirely |

```python
class State(TypedDict):
    messages: Annotated[list, add_messages]  # ✅ APPENDS (has reducer)
    success_criteria: str                     # 🔄 OVERWRITES (no reducer)
    feedback: Optional[str]                   # 🔄 OVERWRITES (no reducer)
```

> **Key rule:**  
> Fields with `Annotated[..., reducer]` → accumulate.  
> Fields without `Annotated` → get replaced entirely.

---

## 4. Tool Calling & Conditional Edges

### How tools work in LangGraph

1. **Wrap tools** using LangChain's `Tool` class or community toolkits
2. **Bind tools** to the LLM: `llm.bind_tools(tools)`
3. **Add a ToolNode** to the graph: `ToolNode(tools=tools)`
4. **Route conditionally**: if LLM response has `tool_calls` → go to ToolNode, else → END

```mermaid
graph TD
    START((START)) --> chatbot[chatbot node]
    chatbot -->|tool_calls?| CD{Conditional Edge}
    CD -->|yes - tools_condition| tools[ToolNode]
    CD -->|no - END| END((END))
    tools --> chatbot
    
    style START fill:#1b4332,color:#fff
    style chatbot fill:#2d6a4f,color:#fff
    style CD fill:#f77f00,color:#fff
    style tools fill:#52b788,color:#fff
    style END fill:#d62828,color:#fff
```

### Two ways to add conditional edges

```python
# Way 1: Use LangGraph's built-in tools_condition
from langgraph.prebuilt import tools_condition
graph_builder.add_conditional_edges("chatbot", tools_condition, "tools")

# Way 2: Write your own router function
def my_router(state: State) -> str:
    last = state["messages"][-1]
    if hasattr(last, "tool_calls") and last.tool_calls:
        return "tools"
    return "next_node"

graph_builder.add_conditional_edges(
    "chatbot", my_router,
    {"tools": "tools", "next_node": "evaluator"}
)
```

### Edge types at a glance

| Method | Behavior |
|--------|----------|
| `add_edge(A, B)` | **Always** go from A to B |
| `add_conditional_edges(A, func, map)` | **Router function decides** where to go |

### Tool Calling Example

```python
from langgraph.prebuilt import ToolNode, tools_condition
from langchain.agents import Tool
from langchain_community.utilities import GoogleSerperAPIWrapper

# Create a tool
serper = GoogleSerperAPIWrapper()
tool_search = Tool(
    name="search",
    func=serper.run,
    description="Useful for online web search"
)
tools = [tool_search]

# Bind tools to LLM
llm = ChatOpenAI(model="gpt-4o-mini")
llm_with_tools = llm.bind_tools(tools)

# Build graph
class State(TypedDict):
    messages: Annotated[list, add_messages]

builder = StateGraph(State)

def chatbot(state: State):
    return {"messages": [llm_with_tools.invoke(state["messages"])]}

builder.add_node("chatbot", chatbot)
builder.add_node("tools", ToolNode(tools=tools))

builder.add_conditional_edges("chatbot", tools_condition, "tools")
builder.add_edge("tools", "chatbot")
builder.add_edge(START, "chatbot")

graph = builder.compile()
```

---

## 5. Memory: Super-Steps, Checkpointing & SQLite

### The Critical Concept: Super-Steps

> A **super-step** = one full invocation of `graph.invoke()` — one pass through the graph.

- **Within** a super-step → the reducer (`add_messages`) handles state merging automatically
- **Between** super-steps → state is **lost** unless you use a **checkpointer**

```mermaid
sequenceDiagram
    participant U as User
    participant G as Graph
    participant C as Checkpointer

    U->>G: Super-Step 1 (invoke)
    G->>G: Reducer merges messages
    G->>C: Save checkpoint (thread_id)
    G-->>U: Response

    U->>G: Super-Step 2 (invoke)
    G->>C: Load previous state
    C-->>G: Restored messages
    G->>G: Reducer merges new messages
    G->>C: Save checkpoint
    G-->>U: Response with full memory
```

### Checkpointer Options

| Checkpointer | Persistence | Use Case |
|--------------|-------------|----------|
| `MemorySaver()` | In-memory (lost on restart) | Development / testing |
| `SqliteSaver(conn)` | Disk (survives restart) | Production |

### Thread IDs

- Each conversation gets a unique `thread_id`
- Config: `{"configurable": {"thread_id": "some-unique-id"}}`
- Same `thread_id` = same conversation memory

### Memory Examples

```python
from langgraph.checkpoint.memory import MemorySaver

# Option 1: In-Memory
memory = MemorySaver()
graph = builder.compile(checkpointer=memory)

config = {"configurable": {"thread_id": "user-123"}}
result = graph.invoke({"messages": [{"role": "user", "content": "Hi"}]}, config=config)

# Option 2: SQLite (persistent)
import sqlite3
from langgraph.checkpoint.sqlite import SqliteSaver

conn = sqlite3.connect("memory.db", check_same_thread=False)
sql_memory = SqliteSaver(conn)
graph = builder.compile(checkpointer=sql_memory)

# Inspect state
graph.get_state(config)                # current state
list(graph.get_state_history(config))  # full history
```

### Time Travel (Branching)

```python
config = {"configurable": {"thread_id": "1", "checkpoint_id": "..."}}
graph.invoke(None, config=config)  # branch from that point
```

---

## 6. Async LangGraph & Playwright Browser Tools

### Sync vs Async

| Operation | Sync | Async |
|-----------|------|-------|
| Run tool | `tool.run(inputs)` | `await tool.arun(inputs)` |
| Invoke graph | `graph.invoke(state)` | `await graph.ainvoke(state)` |

### Why async?

- Browser tools (Playwright) are **async-only**
- Gradio supports async handlers
- Better performance for I/O-bound operations

### `nest_asyncio`

Python allows only one event loop. In notebooks, one is already running.  
`nest_asyncio.apply()` patches this to allow nested loops.

```python
import nest_asyncio
nest_asyncio.apply()
```

### Playwright Browser Toolkit

LangChain community provides a ready-made Playwright toolkit:

```python
from langchain_community.agent_toolkits import PlayWrightBrowserToolkit
from langchain_community.tools.playwright.utils import create_async_playwright_browser

browser = create_async_playwright_browser(headless=False)  # opens visible browser
toolkit = PlayWrightBrowserToolkit.from_browser(async_browser=browser)
tools = toolkit.get_tools()
```

**Tools you get:**

| Tool | Purpose |
|------|---------|
| `navigate_browser` | Go to a URL |
| `extract_text` | Get page text content |
| `extract_hyperlinks` | Get all links |
| `get_elements` | Query DOM elements |
| `current_page` | Get current URL |
| `click_element` | Click an element |

---

## 7. Structured Outputs (Pydantic)

### Problem
LLMs return free-form text. You want structured, typed data.

### Solution: Pydantic + `.with_structured_output()`

```python
from pydantic import BaseModel, Field

# Define the schema
class EvaluatorOutput(BaseModel):
    feedback: str = Field(description="Feedback on the response")
    success_criteria_met: bool = Field(description="Whether criteria met")
    user_input_needed: bool = Field(description="Whether user input is needed")

# Bind to LLM
evaluator_llm = ChatOpenAI(model="gpt-4o-mini")
evaluator_llm_with_output = evaluator_llm.with_structured_output(EvaluatorOutput)

# Now invoke returns an EvaluatorOutput object, not a string!
result = evaluator_llm_with_output.invoke(messages)
print(result.feedback)              # str
print(result.success_criteria_met)  # bool
print(result.user_input_needed)     # bool
```

### How it works under the hood

```
Pydantic Schema → JSON Schema → sent to OpenAI as response format
                                        ↓
                            OpenAI generates matching JSON
                                        ↓
                            LangChain parses → Pydantic object
```

### `bind_tools` vs `with_structured_output`

| Method | Purpose | Returns |
|--------|---------|---------|
| `llm.bind_tools(tools)` | LLM can **call tools** (function calling) | `AIMessage` with `tool_calls` |
| `llm.with_structured_output(Schema)` | LLM **returns structured data** | Pydantic object |

---

## 8. Multi-Agent: Worker + Evaluator Pattern

> This is the **core design pattern** of the Sidekick project.

### The Idea: Feedback Loops

Instead of one LLM doing everything, split into two roles:

| Role | LLM Config | Purpose |
|------|-----------|---------|
| **Worker** | `llm.bind_tools(tools)` | Does the work, uses tools, generates answers |
| **Evaluator** | `llm.with_structured_output(Schema)` | Judges if work meets success criteria |

```mermaid
graph TD
    START((START)) --> worker["Worker Node — gpt-4o-mini + tools"]
    worker -->|has tool_calls?| WR{Worker Router}
    WR -->|yes| tools["ToolNode — Playwright, Search, Files, etc."]
    WR -->|no| evaluator["Evaluator Node — Structured Output"]
    tools --> worker
    evaluator -->|"criteria met OR user input needed"| END((END))
    evaluator -->|"criteria NOT met"| worker
    
    style START fill:#1b4332,color:#fff
    style worker fill:#2d6a4f,color:#fff
    style WR fill:#f77f00,color:#fff
    style tools fill:#52b788,color:#fff
    style evaluator fill:#0077b6,color:#fff
    style END fill:#d62828,color:#fff
```

### How the Worker node works

1. Gets a system message with success criteria
2. If previous feedback exists, it's injected into the prompt
3. Can use tools (browser, search, files, etc.)
4. Returns either a **final answer** OR a **question** for the user

### How the Evaluator node works

1. Reviews the entire conversation + worker's last response
2. Checks against success criteria
3. Returns structured output: `{feedback, success_criteria_met, user_input_needed}`
4. If not met → worker gets feedback and tries again

### Routing Logic

```python
def route_based_on_evaluation(state: State) -> str:
    if state["success_criteria_met"] or state["user_input_needed"]:
        return "END"
    else:
        return "worker"  # loop back with feedback
```

### State for multi-agent

```python
class State(TypedDict):
    messages: Annotated[List[Any], add_messages]  # conversation    (reducer)
    success_criteria: str                          # what "done" is  (overwrite)
    feedback_on_work: Optional[str]                # evaluator notes (overwrite)
    success_criteria_met: bool                     # are we done?    (overwrite)
    user_input_needed: bool                        # need input?     (overwrite)
```

---

## 9. The Sidekick Project — Full Architecture

The final project wraps everything into a production-ready Gradio app.

### File Structure

```
4_langgraph/
├── app.py              ← Gradio UI entry point
├── sidekick.py         ← Sidekick class (graph + all logic)
├── sidekick_tools.py   ← Tool definitions
└── sandbox/            ← File tools write here
```

### `sidekick_tools.py` — All Available Tools

| Tool | Source | Purpose |
|------|--------|---------|
| Playwright browser (6 tools) | `PlayWrightBrowserToolkit` | Navigate, click, extract text from web |
| Google Search | `GoogleSerperAPIWrapper` | Online search |
| Wikipedia | `WikipediaQueryRun` | Encyclopedia lookup |
| Python REPL | `PythonREPLTool` | Run Python code |
| File Management | `FileManagementToolkit` | Read/write/list files in sandbox |
| Push Notification | Custom `Tool` | Send notifications via Pushover |

### `sidekick.py` — The Sidekick Class

```python
class Sidekick:
    async def setup()                        # Initialize tools, LLMs, build graph
    def worker(state)                        # Worker node (LLM + tools)
    def worker_router(state)                 # Route: tools or evaluator?
    def evaluator(state)                     # Evaluator node (structured output)
    def route_based_on_evaluation(state)     # Route: done or retry?
    async def build_graph()                  # Assemble the full graph
    async def run_superstep()                # Execute one super-step
    def cleanup()                            # Close browser
```

### `app.py` — Gradio UI Layout

```
┌──────────────────────────────────┐
│  Sidekick Personal Co-Worker     │
├──────────────────────────────────┤
│  [Chat History]                  │
│  User: ...                       │
│  Assistant: ...                  │
│  Evaluator Feedback: ...         │
├──────────────────────────────────┤
│  [Your request]                  │
│  [Success criteria]              │
├──────────────────────────────────┤
│  [Reset]          [Go!]         │
└──────────────────────────────────┘
```

### End-to-End Data Flow

```
1. User enters request + success criteria in Gradio
           ↓
2. app.py calls sidekick.run_superstep(message, criteria, history)
           ↓
3. Graph runs:  START → worker → [tools ↔ worker loop] → evaluator → [worker loop or END]
           ↓
4. Returns: user message + worker's reply + evaluator's feedback
           ↓
5. User can continue (checkpointer preserves state via thread_id)
```

---

## 10. Cheat Sheet & Key Patterns

### Imports You'll Always Need

```python
from typing import Annotated, List, Any, Optional, Dict
from typing_extensions import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages
from langgraph.checkpoint.memory import MemorySaver
from langgraph.prebuilt import ToolNode
from langchain_openai import ChatOpenAI
from langchain_core.messages import AIMessage, HumanMessage, SystemMessage
from pydantic import BaseModel, Field
from dotenv import load_dotenv
```

### Edge Types

```python
# Fixed edge: A always goes to B
graph_builder.add_edge("A", "B")

# Conditional edge: router function decides
graph_builder.add_conditional_edges("A", router_func, {"opt1": "B", "opt2": "C"})

# Special edges
graph_builder.add_edge(START, "first_node")   # entry point
graph_builder.add_edge("last_node", END)       # exit point
```

### Node Pattern

```python
# Every node: State in → partial State update out
def my_node(state: State) -> dict:
    # do work...
    return {"messages": [new_message], "some_field": new_value}
```

### Tool Binding

```python
llm_with_tools  = llm.bind_tools(tools)                    # function calling
llm_with_schema = llm.with_structured_output(MyModel)       # structured output
```

### Async Gradio Handler

```python
async def chat(user_input: str, history):
    result = await graph.ainvoke(
        {"messages": [{"role": "user", "content": user_input}]},
        config=config
    )
    return result["messages"][-1].content
```

### Concept Map — Everything Connected

```mermaid
graph LR
    State -->|"Annotated + Reducer"| Messages
    State -->|"plain fields"| Metadata
    StateGraph -->|add_node| Nodes
    StateGraph -->|add_edge| Edges
    Nodes -->|"Python functions"| Worker
    Nodes -->|ToolNode| Tools
    Nodes -->|"Python functions"| Evaluator
    Edges -->|conditional| Router
    Worker -->|bind_tools| LLM
    Evaluator -->|with_structured_output| LLM
    StateGraph -->|"compile + checkpointer"| Graph
    Graph -->|"invoke / ainvoke"| SuperStep
    SuperStep -->|thread_id| Memory
    
    style State fill:#2d6a4f,color:#fff
    style Messages fill:#40916c,color:#fff
    style Metadata fill:#40916c,color:#fff
    style StateGraph fill:#1b4332,color:#fff
    style Nodes fill:#52b788,color:#fff
    style Edges fill:#74c69d,color:#000
    style Worker fill:#0077b6,color:#fff
    style Tools fill:#52b788,color:#fff
    style Evaluator fill:#0077b6,color:#fff
    style Router fill:#f77f00,color:#fff
    style LLM fill:#d62828,color:#fff
    style Graph fill:#95d5b2,color:#000
    style SuperStep fill:#b7e4c7,color:#000
    style Memory fill:#f77f00,color:#fff
```

---

## 📋 Quick Reference: Lab → Topic Mapping

| Day | Lab | Topics Covered |
|-----|-----|----------------|
| **Day 1** (Videos 68–70) | `1_lab1.ipynb` | LangGraph intro, 5-step recipe, State, Annotated, Reducers, Nodes, Edges, basic chatbot |
| **Day 2** (Videos 71–75) | `2_lab2.ipynb` | LangSmith setup, Tool wrapping, `bind_tools`, `ToolNode`, conditional edges, `tools_condition`, Memory (`MemorySaver`), SQLite checkpointing, super-steps |
| **Day 3** (Videos 76–79) | `3_lab3.ipynb` | Async (`ainvoke`, `arun`), `nest_asyncio`, Playwright browser toolkit, combining multiple tool types |
| **Day 4** (Videos 80–82) | `4_lab4.ipynb` | Structured outputs (Pydantic + `with_structured_output`), multi-agent pattern, Worker/Evaluator feedback loop, Gradio UI |
| **Day 5** (Videos 83–90) | `sidekick.py` + `app.py` + `sidekick_tools.py` | Full Sidekick project: class-based architecture, all tools combined, production Gradio app, cleanup |

---

*Generated as a fast-track reference for the LangGraph module.*
