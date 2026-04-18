# 🚢 CrewAI Fast-Track Reference Guide

> **Everything you need to know — to the point, no fluff.**  
> Covers all 5 days of the CrewAI module across 5 projects.

---

## 📑 Table of Contents

| # | Topic | Project / Day |
|---|-------|---------------|
| 1 | [What is CrewAI & Core Philosophy](#1-what-is-crewai--core-philosophy) | Day 1 |
| 2 | [The Three Core Concepts: Agent, Task, Crew](#2-the-three-core-concepts-agent-task-crew) | Day 1 |
| 3 | [Project Structure & YAML Config](#3-project-structure--yaml-config) | Day 1 |
| 4 | [The Debate Project — Sequential Process](#4-the-debate-project--sequential-process) | Day 1 |
| 5 | [Tools & Web Search (SerperDevTool)](#5-tools--web-search-serperdevtool) | Day 2 |
| 6 | [The Financial Researcher — Context Passing](#6-the-financial-researcher--context-passing) | Day 2 |
| 7 | [Structured Outputs (Pydantic) & Custom Tools](#7-structured-outputs-pydantic--custom-tools) | Day 3 |
| 8 | [The Stock Picker — Hierarchical Process & Memory](#8-the-stock-picker--hierarchical-process--memory) | Day 3–4 |
| 9 | [Code Execution & The Coder Agent](#9-code-execution--the-coder-agent) | Day 4 |
| 10 | [The Engineering Team — Multi-Agent Pipeline](#10-the-engineering-team--multi-agent-pipeline) | Day 5 |
| 11 | [Cheat Sheet & Key Patterns](#11-cheat-sheet--key-patterns) | — |

---

## 1. What is CrewAI & Core Philosophy

**CrewAI** = A Python framework for orchestrating **role-playing AI agents** that collaborate on complex tasks.

### Core Philosophy

> Think of it like building a **team of specialized employees**, each with a role, a goal, and a backstory — then assigning them tasks and letting them collaborate.

### How CrewAI compares

| Feature | CrewAI | LangGraph | AutoGen | OpenAI Agents |
|---------|--------|-----------|---------|---------------|
| Abstraction level | High (role-based) | Low (graph) | Medium (two layers) | Medium (SDK) |
| Configuration | YAML + decorators | Python code | Python code | Python code |
| Process types | Sequential, Hierarchical | Custom graph | Teams, Core | Handoffs |
| Multi-LLM | ✅ per agent via YAML | Via code | Via code | Via code |
| Memory | ✅ built-in (LTM, STM, Entity) | Checkpointer | Manual | Manual |
| Code execution | ✅ Docker sandboxed | Via tools | Via tools | Via tools |
| Structured output | ✅ `output_pydantic` | Via LangChain | `output_content_type` | Via Pydantic |

```mermaid
graph LR
    YAML["📄 YAML Config<br/>(agents + tasks)"] --> CREW["🚢 Crew"]
    AGENTS["🤖 Agents<br/>(roles, goals, tools)"] --> CREW
    TASKS["📋 Tasks<br/>(descriptions, outputs)"] --> CREW
    CREW -->|"kickoff(inputs)"| RESULT["📨 Result"]

    style YAML fill:#f77f00,color:#fff
    style AGENTS fill:#0078d4,color:#fff
    style TASKS fill:#2d6a4f,color:#fff
    style CREW fill:#d62828,color:#fff
    style RESULT fill:#52b788,color:#fff
```

---

## 2. The Three Core Concepts: Agent, Task, Crew

### Agent = A role-playing AI worker

```python
from crewai import Agent

agent = Agent(
    role="Senior Financial Researcher",      # Who they are
    goal="Research the company and its potential",  # What they aim for
    backstory="You're a seasoned researcher...",    # Personality/context
    llm="openai/gpt-4o-mini",                      # Which model to use
    tools=[SerperDevTool()],                        # What tools they have
    verbose=True                                     # Show agent thinking
)
```

### Task = A specific assignment

```python
from crewai import Task

task = Task(
    description="Research {company} and write a report.",   # What to do
    expected_output="A comprehensive report with analysis.", # Success criteria
    agent=researcher,                                        # Who does it
    output_file="output/report.md",                          # Where to save
    context=[previous_task],                                 # Input from prior tasks
    output_pydantic=MyModel                                  # Structured output (optional)
)
```

### Crew = The team that runs the tasks

```python
from crewai import Crew, Process

crew = Crew(
    agents=[agent1, agent2],              # The team members
    tasks=[task1, task2],                 # The work to do
    process=Process.sequential,           # How to run (sequential or hierarchical)
    verbose=True
)

result = crew.kickoff(inputs={"company": "Apple"})
print(result.raw)
```

```mermaid
graph TD
    subgraph "Crew"
        direction TB
        A1["🤖 Agent 1<br/>role + goal + tools"]:::agent
        A2["🤖 Agent 2<br/>role + goal + tools"]:::agent
        T1["📋 Task 1<br/>description + output"]:::task
        T2["📋 Task 2<br/>description + output"]:::task
    end

    T1 -->|"assigned to"| A1
    T2 -->|"assigned to"| A2
    T1 -->|"context →"| T2

    classDef agent fill:#0078d4,color:#fff
    classDef task fill:#2d6a4f,color:#fff
```

---

## 3. Project Structure & YAML Config

### Standard CrewAI project layout

```
my_project/
├── pyproject.toml              ← Dependencies & project config
├── knowledge/
│   └── user_preference.txt     ← Knowledge files for agents
├── output/                     ← Task output files
├── src/
│   └── my_project/
│       ├── __init__.py
│       ├── crew.py             ← Crew class (agents, tasks, crew)
│       ├── main.py             ← Entry point (inputs + kickoff)
│       ├── config/
│       │   ├── agents.yaml     ← Agent definitions
│       │   └── tasks.yaml      ← Task definitions
│       └── tools/
│           └── custom_tool.py  ← Custom tools
```

### YAML config for agents (agents.yaml)

```yaml
researcher:
  role: >
    Senior Financial Researcher for {company}
  goal: >
    Research the company and potential for {company}
  backstory: >
    You're a seasoned researcher with a talent for finding relevant info.
  llm: openai/gpt-4o-mini
```

### YAML config for tasks (tasks.yaml)

```yaml
research_task:
  description: >
    Conduct thorough research on {company}.
  expected_output: >
    A comprehensive research document covering all aspects.
  agent: researcher
  output_file: output/report.md
```

### The `{variable}` interpolation

Variables in curly braces (like `{company}`, `{motion}`) are replaced at runtime from the `inputs` dict:

```python
result = crew.kickoff(inputs={"company": "Apple", "motion": "AI should be regulated"})
```

### The `@CrewBase` decorator pattern

```python
from crewai import Agent, Crew, Process, Task
from crewai.project import CrewBase, agent, crew, task

@CrewBase
class MyProject():
    agents_config = 'config/agents.yaml'
    tasks_config = 'config/tasks.yaml'

    @agent
    def my_agent(self) -> Agent:
        return Agent(config=self.agents_config['my_agent'], verbose=True)

    @task
    def my_task(self) -> Task:
        return Task(config=self.tasks_config['my_task'])

    @crew
    def crew(self) -> Crew:
        return Crew(
            agents=self.agents,   # auto-collected by @agent decorator
            tasks=self.tasks,     # auto-collected by @task decorator
            process=Process.sequential,
            verbose=True
        )
```

---

## 4. The Debate Project — Sequential Process

### What it does

Two debaters argue for/against a motion, then a judge decides the winner.

```mermaid
graph LR
    M["Motion:<br/>'Strict laws for LLMs'"]:::input --> P["📋 Propose<br/>(debater → for)"]:::task
    P --> O["📋 Oppose<br/>(debater → against)"]:::task
    O --> D["📋 Decide<br/>(judge → verdict)"]:::task

    classDef input fill:#f77f00,color:#fff
    classDef task fill:#2d6a4f,color:#fff
```

### Key concepts demonstrated

| Concept | How it's used |
|---------|---------------|
| **Sequential process** | Tasks run one after another: propose → oppose → decide |
| **Multiple LLMs** | Debater uses `gpt-4o-mini`, Judge uses `claude-sonnet-4-6` |
| **Output files** | Each task writes to `output/propose.md`, `oppose.md`, `decide.md` |
| **Variable interpolation** | `{motion}` is replaced from `inputs` dict |

### agents.yaml (multi-LLM)

```yaml
debater:
  role: A compelling debater
  goal: Present a clear argument for or against: {motion}
  llm: openai/gpt-4o-mini

judge:
  role: Decide the winner based on arguments presented
  goal: Decide which side is more convincing
  llm: anthropic/claude-sonnet-4-6
```

### LLM format

CrewAI uses the `provider/model` format:
- `openai/gpt-4o-mini`
- `anthropic/claude-sonnet-4-6`
- `anthropic/claude-3-7-sonnet-latest`
- Just `gpt-4o-mini` (defaults to OpenAI)

---

## 5. Tools & Web Search (SerperDevTool)

### Built-in tools from crewai_tools

```python
from crewai_tools import SerperDevTool

agent = Agent(
    config=self.agents_config['researcher'],
    tools=[SerperDevTool()]     # ← Google search tool
)
```

> Requires `SERPER_API_KEY` in your `.env` file.

### Custom tools — the BaseTool pattern

```python
from crewai.tools import BaseTool
from pydantic import BaseModel, Field
from typing import Type

class PushNotification(BaseModel):
    """Input schema"""
    message: str = Field(..., description="The message to send")

class PushNotificationTool(BaseTool):
    name: str = "Send a Push Notification"
    description: str = "Send a push notification to the user."
    args_schema: Type[BaseModel] = PushNotification

    def _run(self, message: str) -> str:
        # Your logic here
        requests.post(url, data={"message": message, ...})
        return '{"notification": "ok"}'
```

```mermaid
graph TD
    subgraph "Tool Types"
        BUILTIN["Built-in Tools<br/>SerperDevTool, etc."]:::builtin
        CUSTOM["Custom BaseTool<br/>PushNotificationTool"]:::custom
    end

    BUILTIN -->|"tools=[...]"| AGENT["🤖 Agent"]:::agent
    CUSTOM -->|"tools=[...]"| AGENT

    classDef builtin fill:#52b788,color:#fff
    classDef custom fill:#f77f00,color:#fff
    classDef agent fill:#0078d4,color:#fff
```

### Key tool points

- Tools are assigned to **agents**, not tasks
- Agents decide **when and how** to use their tools
- Custom tools extend `BaseTool` and implement `_run()`
- Use `args_schema` (Pydantic) to define the input shape

---

## 6. The Financial Researcher — Context Passing

### What it does

A researcher gathers data on a company, then an analyst writes a polished report.

```mermaid
graph LR
    I["inputs:<br/>{company: 'Apple'}"]:::input --> R["📋 research_task<br/>(researcher + SerperDevTool)"]:::task1
    R -->|"context"| A["📋 analysis_task<br/>(analyst → report.md)"]:::task2

    classDef input fill:#f77f00,color:#fff
    classDef task1 fill:#0078d4,color:#fff
    classDef task2 fill:#2d6a4f,color:#fff
```

### The `context` mechanism — how tasks share data

```yaml
# tasks.yaml
analysis_task:
  description: Analyze findings and create a report on {company}.
  agent: analyst
  context:
    - research_task    # ← gets output from research_task as input!
  output_file: output/report.md
```

> **Context** passes the output of one task as input to another. This is how agents "collaborate" — Task 2 sees what Task 1 produced.

### Key concepts demonstrated

| Concept | How it's used |
|---------|---------------|
| **Context passing** | `analysis_task` receives `research_task` output |
| **SerperDevTool** | Researcher searches the web for company info |
| **Output files** | Report saved to `output/report.md` |
| **Agent specialization** | Researcher finds data, Analyst writes report |

---

## 7. Structured Outputs (Pydantic) & Custom Tools

### Structured outputs with `output_pydantic`

Instead of free-form text, get typed, validated data:

```python
from pydantic import BaseModel, Field
from typing import List

class TrendingCompany(BaseModel):
    name: str = Field(description="Company name")
    ticker: str = Field(description="Stock ticker symbol")
    reason: str = Field(description="Why this company is trending")

class TrendingCompanyList(BaseModel):
    companies: List[TrendingCompany]

# Use in a task:
@task
def find_trending(self) -> Task:
    return Task(
        config=self.tasks_config['find_trending'],
        output_pydantic=TrendingCompanyList,    # ← structured output!
    )
```

### Nested Pydantic models for complex data

```python
class TrendingCompanyResearch(BaseModel):
    name: str
    market_position: str
    future_outlook: str
    investment_potential: str

class TrendingCompanyResearchList(BaseModel):
    research_list: List[TrendingCompanyResearch]
```

```mermaid
graph LR
    TASK["📋 Task<br/>output_pydantic=Model"]:::task --> PYDANTIC["Pydantic Object<br/>.companies[0].name<br/>.companies[0].ticker"]:::pydantic
    PYDANTIC -->|"context"| NEXT["📋 Next Task<br/>(receives structured data)"]:::next

    classDef task fill:#0078d4,color:#fff
    classDef pydantic fill:#52b788,color:#fff
    classDef next fill:#2d6a4f,color:#fff
```

### Structured output comparison across frameworks

| Framework | How to get structured output |
|-----------|------------------------------|
| **CrewAI** | `output_pydantic=MyModel` on the Task |
| **LangGraph** | `llm.with_structured_output(MyModel)` |
| **AutoGen** | `output_content_type=MyModel` on the Agent |
| **OpenAI SDK** | `output_type=MyModel` on the Agent |

---

## 8. The Stock Picker — Hierarchical Process & Memory

### What it does

3 agents + a manager find trending companies, research them, and pick the best stock.

```mermaid
graph TD
    MGR["👔 Manager Agent<br/>(gpt-4o, delegates)"]:::mgr

    MGR --> FIND["📋 find_trending<br/>(trending_company_finder<br/>+ SerperDevTool)"]:::task1
    FIND -->|"context<br/>TrendingCompanyList"| RESEARCH["📋 research_companies<br/>(financial_researcher<br/>+ SerperDevTool)"]:::task2
    RESEARCH -->|"context<br/>ResearchList"| PICK["📋 pick_best<br/>(stock_picker<br/>+ PushNotificationTool)"]:::task3

    classDef mgr fill:#d62828,color:#fff
    classDef task1 fill:#0078d4,color:#fff
    classDef task2 fill:#2d6a4f,color:#fff
    classDef task3 fill:#52b788,color:#fff
```

### Hierarchical Process

```python
@crew
def crew(self) -> Crew:
    manager = Agent(
        config=self.agents_config['manager'],
        allow_delegation=True
    )
    return Crew(
        agents=self.agents,
        tasks=self.tasks,
        process=Process.hierarchical,   # ← manager delegates
        manager_agent=manager,
        verbose=True,
        memory=True
    )
```

| Process | How it works |
|---------|-------------|
| `Process.sequential` | Tasks run in order, one after another |
| `Process.hierarchical` | A **manager agent** delegates tasks and coordinates |

### Memory — 3 types

```python
from crewai.memory import LongTermMemory, ShortTermMemory, EntityMemory
from crewai.memory.storage.rag_storage import RAGStorage
from crewai.memory.storage.ltm_sqlite_storage import LTMSQLiteStorage

Crew(
    ...,
    memory=True,

    # Persistent storage across sessions (SQLite)
    long_term_memory=LongTermMemory(
        storage=LTMSQLiteStorage(db_path="./memory/ltm.db")
    ),

    # Current context using RAG embeddings
    short_term_memory=ShortTermMemory(
        storage=RAGStorage(
            embedder_config={"provider": "openai", "config": {"model": "text-embedding-3-small"}},
            type="short_term", path="./memory/"
        )
    ),

    # Track key info about entities
    entity_memory=EntityMemory(
        storage=RAGStorage(
            embedder_config={"provider": "openai", "config": {"model": "text-embedding-3-small"}},
            type="short_term", path="./memory/"
        )
    ),
)
```

```mermaid
graph TD
    subgraph "CrewAI Memory System"
        STM["Short-Term Memory<br/>(RAG / embeddings)"]:::stm
        LTM["Long-Term Memory<br/>(SQLite)"]:::ltm
        EM["Entity Memory<br/>(RAG / embeddings)"]:::em
    end

    STM -->|"current session"| CREW["🚢 Crew"]:::crew
    LTM -->|"across sessions"| CREW
    EM -->|"entity tracking"| CREW

    classDef stm fill:#0078d4,color:#fff
    classDef ltm fill:#2d6a4f,color:#fff
    classDef em fill:#f77f00,color:#fff
    classDef crew fill:#d62828,color:#fff
```

| Memory Type | Storage | Persistence | Purpose |
|-------------|---------|-------------|---------|
| **Short-Term** | RAG (embeddings) | Current session | Context within current run |
| **Long-Term** | SQLite | Across sessions | Remember past runs |
| **Entity** | RAG (embeddings) | Current session | Track important entities |

---

## 9. Code Execution & The Coder Agent

### What it does

An agent writes Python code, executes it in a Docker sandbox, and returns the output.

```python
@agent
def coder(self) -> Agent:
    return Agent(
        config=self.agents_config['coder'],
        allow_code_execution=True,    # ← can run code!
        code_execution_mode="safe",   # ← Docker sandbox
        max_execution_time=30,        # seconds
        max_retry_limit=3
    )
```

```mermaid
graph LR
    ASSIGN["Assignment:<br/>'Calculate pi series'"]:::input --> CODER["🤖 Coder Agent<br/>allow_code_execution=True"]:::agent
    CODER -->|"writes code"| DOCKER["🐳 Docker Sandbox<br/>code_execution_mode='safe'"]:::docker
    DOCKER -->|"output"| CODER
    CODER --> FILE["📄 output/code_and_output.txt"]:::file

    classDef input fill:#f77f00,color:#fff
    classDef agent fill:#0078d4,color:#fff
    classDef docker fill:#2d6a4f,color:#fff
    classDef file fill:#52b788,color:#fff
```

### Key code execution settings

| Setting | Value | Purpose |
|---------|-------|---------|
| `allow_code_execution` | `True` | Enable the agent to write & run code |
| `code_execution_mode` | `"safe"` | Run in Docker (requires Docker Desktop) |
| `max_execution_time` | `30` | Timeout in seconds |
| `max_retry_limit` | `3` | Retries on failure |

> **Prerequisite:** Docker Desktop must be installed. CrewAI runs code inside a container for safety.

---

## 10. The Engineering Team — Multi-Agent Pipeline

### What it does

A full software team: Lead designs, Backend codes, Frontend builds UI, QA writes tests.

```mermaid
graph TD
    REQ["Requirements:<br/>'Account management system'"]:::input

    REQ --> LEAD["🤖 Engineering Lead<br/>(gpt-4o)<br/>📋 design_task"]:::lead
    LEAD -->|"context: design"| BACKEND["🤖 Backend Engineer<br/>(claude-3.7-sonnet)<br/>📋 code_task"]:::backend
    BACKEND -->|"context: code"| FRONTEND["🤖 Frontend Engineer<br/>(claude-3.7-sonnet)<br/>📋 frontend_task"]:::frontend
    BACKEND -->|"context: code"| QA["🤖 Test Engineer<br/>(claude-3.7-sonnet)<br/>📋 test_task"]:::qa

    LEAD --> D_OUT["📄 design.md"]:::out
    BACKEND --> C_OUT["📄 accounts.py"]:::out
    FRONTEND --> F_OUT["📄 app.py"]:::out
    QA --> T_OUT["📄 test_accounts.py"]:::out

    classDef input fill:#f77f00,color:#fff
    classDef lead fill:#d62828,color:#fff
    classDef backend fill:#0078d4,color:#fff
    classDef frontend fill:#2d6a4f,color:#fff
    classDef qa fill:#9b59b6,color:#fff
    classDef out fill:#52b788,color:#fff
```

### The 4-agent pipeline

| Agent | LLM | Task | Output |
|-------|-----|------|--------|
| **Engineering Lead** | `gpt-4o` | Design the module | `design.md` |
| **Backend Engineer** | `claude-3.7-sonnet` | Write the code | `accounts.py` |
| **Frontend Engineer** | `claude-3.7-sonnet` | Build Gradio UI | `app.py` |
| **Test Engineer** | `claude-3.7-sonnet` | Write unit tests | `test_accounts.py` |

### Context chain

```yaml
# tasks.yaml
design_task:
  agent: engineering_lead
  output_file: output/{module_name}_design.md

code_task:
  agent: backend_engineer
  context:
    - design_task           # ← receives the design
  output_file: output/{module_name}

frontend_task:
  agent: frontend_engineer
  context:
    - code_task             # ← receives the code
  output_file: output/app.py

test_task:
  agent: test_engineer
  context:
    - code_task             # ← receives the code
  output_file: output/test_{module_name}
```

### Key takeaway

This demonstrates **agents producing real, executable artifacts** — not just text responses. The backend engineer and test engineer have `allow_code_execution=True` to actually run and verify their code.

---

## 11. Cheat Sheet & Key Patterns

### Essential Imports

```python
# Core
from crewai import Agent, Crew, Process, Task
from crewai.project import CrewBase, agent, crew, task

# Tools
from crewai_tools import SerperDevTool
from crewai.tools import BaseTool

# Memory
from crewai.memory import LongTermMemory, ShortTermMemory, EntityMemory
from crewai.memory.storage.rag_storage import RAGStorage
from crewai.memory.storage.ltm_sqlite_storage import LTMSQLiteStorage

# Structured output
from pydantic import BaseModel, Field
```

### Running a CrewAI project

```bash
cd my_project
crewai run         # or: uv run my_project
```

### Agent Configuration Cheat Sheet

```python
Agent(
    config=self.agents_config['name'],   # from YAML
    verbose=True,                         # show thinking
    tools=[SerperDevTool()],             # tools available
    memory=True,                          # enable memory
    allow_code_execution=True,            # can run code
    code_execution_mode="safe",           # Docker sandbox
    allow_delegation=True,                # can delegate (manager)
    llm="openai/gpt-4o-mini",           # or set in YAML
)
```

### Task Configuration Cheat Sheet

```python
Task(
    config=self.tasks_config['name'],    # from YAML
    output_file="output/result.md",      # save to file
    output_pydantic=MyModel,             # structured output
    context=[other_task],                # input from other tasks
)
```

### Process Types

```python
# Sequential: tasks run in order
Crew(process=Process.sequential, ...)

# Hierarchical: manager delegates
Crew(process=Process.hierarchical, manager_agent=manager, ...)
```

### Full Concept Map

```mermaid
graph LR
    subgraph "Configuration"
        YAML_A["agents.yaml"]:::yaml
        YAML_T["tasks.yaml"]:::yaml
        INPUTS["inputs dict<br/>{company, motion, ...}"]:::input
    end

    subgraph "Core Objects"
        AGENT["Agent<br/>role + goal + tools"]:::agent
        TASK["Task<br/>description + output"]:::task
        CREW["Crew<br/>process + memory"]:::crew
    end

    subgraph "Features"
        TOOLS["Tools<br/>SerperDev, Custom"]:::tools
        MEMORY["Memory<br/>STM, LTM, Entity"]:::memory
        PYDANTIC["Structured Output<br/>output_pydantic"]:::pydantic
        CODE["Code Execution<br/>Docker sandbox"]:::code
    end

    YAML_A --> AGENT
    YAML_T --> TASK
    INPUTS -->|"{variable}"| YAML_A
    INPUTS -->|"{variable}"| YAML_T
    AGENT --> CREW
    TASK --> CREW
    TOOLS --> AGENT
    MEMORY --> CREW
    PYDANTIC --> TASK
    CODE --> AGENT
    CREW -->|"kickoff()"| RESULT["Result<br/>.raw + output files"]:::result

    classDef yaml fill:#f77f00,color:#fff
    classDef input fill:#74c69d,color:#000
    classDef agent fill:#0078d4,color:#fff
    classDef task fill:#2d6a4f,color:#fff
    classDef crew fill:#d62828,color:#fff
    classDef tools fill:#52b788,color:#fff
    classDef memory fill:#1b4332,color:#fff
    classDef pydantic fill:#9b59b6,color:#fff
    classDef code fill:#95d5b2,color:#000
    classDef result fill:#b7e4c7,color:#000
```

---

## 📋 Quick Reference: Day → Project → Topic Mapping

| Day | Project | Topics Covered |
|-----|---------|----------------|
| **Day 1** | `debate/` | CrewAI intro, `@CrewBase` pattern, agents.yaml/tasks.yaml, `Agent`, `Task`, `Crew`, `Process.sequential`, multi-LLM (`gpt-4o-mini` + `claude`), variable interpolation `{motion}`, output files |
| **Day 2** | `financial_researcher/` | `SerperDevTool` (web search), `context` between tasks, research → analysis pipeline, output to markdown |
| **Day 3** | `stock_picker/` | Structured outputs (`output_pydantic`), Pydantic models (nested lists), custom tools (`BaseTool`, `PushNotificationTool`), `Process.hierarchical` with `manager_agent`, `allow_delegation` |
| **Day 4** | `stock_picker/` + `coder/` | Memory (LTM/STM/Entity with RAGStorage + SQLite), code execution (`allow_code_execution`, `code_execution_mode="safe"`, Docker), single-agent coding |
| **Day 5** | `engineering_team/` | 4-agent pipeline (lead → backend → frontend → test), multi-LLM team (`gpt-4o` + `claude-3.7-sonnet`), agents producing executable code, full software development workflow |

### All 5 Projects at a Glance

| Project | Agents | Process | Key Feature |
|---------|--------|---------|-------------|
| **Debate** | 2 (debater + judge) | Sequential | Multi-LLM, simple intro |
| **Financial Researcher** | 2 (researcher + analyst) | Sequential | Web search, context passing |
| **Stock Picker** | 3 + manager | Hierarchical | Pydantic output, memory, custom tools |
| **Coder** | 1 | Sequential | Docker code execution |
| **Engineering Team** | 4 | Sequential | Full dev pipeline, multi-artifact output |

---

*Generated as a fast-track reference for the CrewAI module.*
