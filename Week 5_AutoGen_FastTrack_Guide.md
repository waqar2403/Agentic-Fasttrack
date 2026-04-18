# 🤖 Microsoft AutoGen Fast-Track Reference Guide

> **Everything you need to know — to the point, no fluff.**  
> Covers all 5 days (4 labs + final project) of the AutoGen module.

---

## 📑 Table of Contents

| # | Topic | Lab |
|---|-------|-----|
| 1 | [What is AutoGen & Its Two Layers](#1-what-is-autogen--its-two-layers) | Day 1 |
| 2 | [AgentChat: Model → Message → Agent](#2-agentchat-model--message--agent) | Day 1 |
| 3 | [Tools & Database Integration](#3-tools--database-integration) | Day 1 |
| 4 | [Multi-Modal Messages & Structured Outputs](#4-multi-modal-messages--structured-outputs) | Day 2 |
| 5 | [LangChain Tools & MCP Integration](#5-langchain-tools--mcp-integration) | Day 2 |
| 6 | [Teams: Round-Robin & Termination](#6-teams-round-robin--termination) | Day 2 |
| 7 | [AutoGen Core: Runtime & RoutedAgents](#7-autogen-core-runtime--routedagents) | Day 3 |
| 8 | [Core: Inter-Agent Communication](#8-core-inter-agent-communication) | Day 3 |
| 9 | [Distributed Runtime (gRPC)](#9-distributed-runtime-grpc) | Day 4 |
| 10 | [Self-Creating Agent Swarm (Final Project)](#10-self-creating-agent-swarm-final-project) | Day 5 |
| 11 | [Cheat Sheet & Key Patterns](#11-cheat-sheet--key-patterns) | — |

---

## 1. What is AutoGen & Its Two Layers

**AutoGen** (v0.5.1) = Microsoft's framework for building **AI agent systems** — from simple single-agent to distributed multi-agent architectures.

### The Two-Layer Architecture

```mermaid
graph TD
    subgraph "High Level — Easy to Use"
        AC["AutoGen AgentChat"]
    end
    subgraph "Low Level — Full Control"
        CORE["AutoGen Core"]
    end
    AC -->|"built on top of"| CORE

    style AC fill:#0078d4,color:#fff,stroke:#005a9e
    style CORE fill:#1b4332,color:#fff,stroke:#0d2818
```

| Layer | Purpose | Analogy |
|-------|---------|---------|
| **AgentChat** | Quick agent creation, tools, teams | Like CrewAI — role-based, easy |
| **Core** | Agent lifecycle, message routing, runtimes | Like LangGraph — low-level control |

### How AutoGen compares to other frameworks

| Feature | AutoGen AgentChat | AutoGen Core | CrewAI | LangGraph |
|---------|-------------------|--------------|--------|-----------|
| Ease of use | ★★★★★ | ★★★ | ★★★★★ | ★★★ |
| Control | ★★★ | ★★★★★ | ★★ | ★★★★★ |
| Distributed | ✗ | ✅ (gRPC) | ✗ | ✗ |
| Multi-modal | ✅ native | Via AgentChat | Limited | Via LangChain |
| Structured output | ✅ `output_content_type` | Via AgentChat | ✅ | ✅ Pydantic |
| Teams | ✅ built-in | Manual | ✅ Crew/Task | Manual graph |

---

## 2. AgentChat: Model → Message → Agent

### The Three Core Concepts

```mermaid
graph LR
    M["🧠 Model"]:::model --> A["🤖 Agent"]:::agent
    MSG["💬 Message"]:::msg --> A
    A --> R["📨 Response"]:::resp

    classDef model fill:#0078d4,color:#fff,stroke:#005a9e
    classDef msg fill:#f77f00,color:#fff,stroke:#c56200
    classDef agent fill:#2d6a4f,color:#fff,stroke:#1b4332
    classDef resp fill:#52b788,color:#fff,stroke:#40916c
```

### Concept 1: The Model

```python
from autogen_ext.models.openai import OpenAIChatCompletionClient
model_client = OpenAIChatCompletionClient(model="gpt-4o-mini")

# Or use local models via Ollama:
from autogen_ext.models.ollama import OllamaChatCompletionClient
ollama_client = OllamaChatCompletionClient(model="llama3.2")
```

### Concept 2: The Message

```python
from autogen_agentchat.messages import TextMessage
message = TextMessage(content="I'd like to go to London", source="user")
```

### Concept 3: The Agent

```python
from autogen_agentchat.agents import AssistantAgent

agent = AssistantAgent(
    name="airline_agent",
    model_client=model_client,
    system_message="You are a helpful assistant for an airline.",
    model_client_stream=True    # enables streaming
)
```

### Put It All Together

```python
from autogen_core import CancellationToken

response = await agent.on_messages([message], cancellation_token=CancellationToken())
response.chat_message.content  # the reply
```

> **Key pattern:** `agent.on_messages([messages], cancellation_token)` → `Response`  
> The response has `.chat_message.content` (final reply) and `.inner_messages` (tool calls, etc.)

---

## 3. Tools & Database Integration

### Adding tools is dead simple — just pass Python functions

```python
def get_city_price(city_name: str) -> float | None:
    """Get the roundtrip ticket price to travel to the city"""
    conn = sqlite3.connect("tickets.db")
    c = conn.cursor()
    c.execute("SELECT round_trip_price FROM cities WHERE city_name = ?", (city_name.lower(),))
    result = c.fetchone()
    conn.close()
    return result[0] if result else None
```

```python
smart_agent = AssistantAgent(
    name="smart_airline_agent",
    model_client=model_client,
    system_message="You are a helpful airline assistant. Include ticket prices.",
    tools=[get_city_price],        # ← just pass the function!
    reflect_on_tool_use=True       # ← agent reflects on tool output before replying
)
```

```mermaid
graph TD
    U["User: I'd like to go to London"] --> A["AssistantAgent"]
    A -->|"tool call"| T["get_city_price('london')"]
    T -->|"returns 299.0"| A
    A -->|"reflect_on_tool_use=True"| R["Final Response with price"]

    style U fill:#f77f00,color:#fff
    style A fill:#0078d4,color:#fff
    style T fill:#2d6a4f,color:#fff
    style R fill:#52b788,color:#fff
```

### Inspecting the inner messages (tool call chain)

```python
response = await smart_agent.on_messages([message], cancellation_token=CancellationToken())

# See the tool calls:
for inner_message in response.inner_messages:
    print(inner_message.content)

# Final answer:
response.chat_message.content
```

---

## 4. Multi-Modal Messages & Structured Outputs

### Multi-Modal: Sending Images to Agents

```python
from autogen_agentchat.messages import MultiModalMessage
from autogen_core import Image as AGImage
from PIL import Image

# Load an image
pil_image = Image.open(BytesIO(requests.get(url).content))
img = AGImage(pil_image)

# Create multi-modal message
multi_modal_message = MultiModalMessage(
    content=["Describe this image in detail", img],
    source="User"
)

# Send to agent
response = await agent.on_messages([multi_modal_message], cancellation_token=CancellationToken())
```

### Structured Outputs: Get typed data back

```python
from pydantic import BaseModel, Field
from typing import Literal

class ImageDescription(BaseModel):
    scene: str = Field(description="The overall scene")
    message: str = Field(description="The point the image conveys")
    style: str = Field(description="The artistic style")
    orientation: Literal["portrait", "landscape", "square"]

agent = AssistantAgent(
    name="describer",
    model_client=model_client,
    system_message="You describe images in detail",
    output_content_type=ImageDescription,  # ← structured output!
)

response = await agent.on_messages([multi_modal_message], cancellation_token=CancellationToken())
reply = response.chat_message.content  # This is an ImageDescription object!
reply.scene        # str
reply.orientation  # "portrait" | "landscape" | "square"
```

```mermaid
graph LR
    IMG["🖼️ Image + Text"]:::img --> AGENT["AssistantAgent<br/>output_content_type=Schema"]:::agent
    AGENT --> OBJ["Pydantic Object<br/>.scene .message .style"]:::obj

    classDef img fill:#f77f00,color:#fff
    classDef agent fill:#0078d4,color:#fff
    classDef obj fill:#2d6a4f,color:#fff
```

### AutoGen vs LangGraph structured output comparison

| Feature | AutoGen AgentChat | LangGraph |
|---------|-------------------|-----------|
| Define schema | `output_content_type=MyModel` | `llm.with_structured_output(MyModel)` |
| Returns | Pydantic object in `.content` | Pydantic object directly |
| Effort | One parameter | Separate LLM binding |

---

## 5. LangChain Tools & MCP Integration

### Using LangChain tools in AutoGen

AutoGen provides `LangChainToolAdapter` to wrap any LangChain tool:

```python
from autogen_ext.tools.langchain import LangChainToolAdapter
from langchain_community.utilities import GoogleSerperAPIWrapper
from langchain.agents import Tool

# Create LangChain tool
serper = GoogleSerperAPIWrapper()
langchain_tool = Tool(name="search", func=serper.run, description="Web search")

# Wrap for AutoGen
autogen_tool = LangChainToolAdapter(langchain_tool)

# Use in agent
agent = AssistantAgent(
    name="searcher",
    model_client=model_client,
    tools=[autogen_tool],
    reflect_on_tool_use=True
)
```

### MCP (Model Context Protocol) Integration

AutoGen natively supports MCP servers — Anthropic's protocol for tool sharing:

```python
from autogen_ext.tools.mcp import StdioServerParams, mcp_server_tools

# Connect to an MCP server
fetch_mcp_server = StdioServerParams(
    command="uvx",
    args=["mcp-server-fetch"],
    read_timeout_seconds=30
)
fetcher_tools = await mcp_server_tools(fetch_mcp_server)

# Use MCP tools in an agent
agent = AssistantAgent(
    name="fetcher",
    model_client=model_client,
    tools=fetcher_tools,
    reflect_on_tool_use=True
)
result = await agent.run(task="Summarize edwarddonner.com")
```

```mermaid
graph TD
    subgraph "Tool Sources"
        PY["Python Functions"]:::py
        LC["LangChain Tools"]:::lc
        MCP["MCP Servers"]:::mcp
    end

    PY -->|"direct"| AGENT["AssistantAgent"]:::agent
    LC -->|"LangChainToolAdapter"| AGENT
    MCP -->|"mcp_server_tools()"| AGENT

    classDef py fill:#52b788,color:#fff
    classDef lc fill:#f77f00,color:#fff
    classDef mcp fill:#9b59b6,color:#fff
    classDef agent fill:#0078d4,color:#fff
```

---

## 6. Teams: Round-Robin & Termination

### The Team concept — agents working together

```python
from autogen_agentchat.teams import RoundRobinGroupChat
from autogen_agentchat.conditions import TextMentionTermination

# Agent 1: Does the work
primary_agent = AssistantAgent(
    "primary",
    model_client=model_client,
    tools=[autogen_serper],
    system_message="Research assistant. Incorporate feedback.",
)

# Agent 2: Evaluates the work
evaluation_agent = AssistantAgent(
    "evaluator",
    model_client=model_client,
    system_message="Give feedback. Say 'APPROVE' when satisfied.",
)

# Termination condition: stop when "APPROVE" appears
text_termination = TextMentionTermination("APPROVE")

# Create team
team = RoundRobinGroupChat(
    [primary_agent, evaluation_agent],
    termination_condition=text_termination,
    max_turns=20  # safety limit
)

# Run the team
result = await team.run(task="Find flights from JFK to LHR")
```

```mermaid
graph TD
    TASK["Task: Find flights"]:::task --> P["Primary Agent<br/>(has tools)"]:::primary
    P -->|"response"| E["Evaluator Agent"]:::eval
    E -->|"feedback"| P
    E -->|"APPROVE"| DONE["✅ Done"]:::done

    classDef task fill:#f77f00,color:#fff
    classDef primary fill:#0078d4,color:#fff
    classDef eval fill:#2d6a4f,color:#fff
    classDef done fill:#52b788,color:#fff
```

### How Round-Robin works

1. Task goes to Agent 1 (primary) → responds
2. Response goes to Agent 2 (evaluator) → gives feedback or says "APPROVE"
3. If not approved → loops back to Agent 1 with feedback
4. Stops when termination condition is met OR `max_turns` reached

### Key difference from LangGraph

| Aspect | AutoGen Teams | LangGraph |
|--------|---------------|-----------|
| Flow control | Automatic round-robin | Manual edges in graph |
| Termination | `TextMentionTermination`, `max_turns` | Custom router functions |
| Setup effort | ~10 lines | ~30 lines |
| Flexibility | Pre-defined patterns | Fully custom |

---

## 7. AutoGen Core: Runtime & RoutedAgents

### What is AutoGen Core?

A **lower-level framework** that decouples agent logic from message delivery.

> **Key principle:** Core provides **communication infrastructure** + **agent lifecycle**.  
> Agents are responsible for their own work.

```mermaid
graph TD
    subgraph "AutoGen Core Architecture"
        RT["Runtime<br/>(message delivery)"]:::runtime
        A1["RoutedAgent 1"]:::agent
        A2["RoutedAgent 2"]:::agent
        A3["RoutedAgent 3"]:::agent
    end

    RT <-->|"send_message"| A1
    RT <-->|"send_message"| A2
    RT <-->|"send_message"| A3

    classDef runtime fill:#d62828,color:#fff,stroke:#a61c1c
    classDef agent fill:#0078d4,color:#fff,stroke:#005a9e
```

### The 4-Step Pattern

```
Step 1: Define Message    → dataclass with your message structure
Step 2: Define Agent      → subclass RoutedAgent, use @message_handler
Step 3: Create Runtime    → SingleThreadedAgentRuntime()
Step 4: Register & Run    → register agents, start runtime, send messages
```

### Step 1: Define Message

```python
from dataclasses import dataclass

@dataclass
class Message:
    content: str
```

### Step 2: Define Agent

```python
from autogen_core import RoutedAgent, message_handler, MessageContext

class SimpleAgent(RoutedAgent):
    def __init__(self) -> None:
        super().__init__("Simple")

    @message_handler
    async def on_my_message(self, message: Message, ctx: MessageContext) -> Message:
        return Message(content=f"You said '{message.content}' and I disagree.")
```

### Agent IDs

Every agent has an **AgentId** with two parts:

```python
from autogen_core import AgentId

agent_id = AgentId("simple_agent", "default")
#                   ^^^^^^^^^^^^^^  ^^^^^^^
#                   type (kind)     key (instance)
```

### Step 3 & 4: Runtime → Register → Run

```python
from autogen_core import SingleThreadedAgentRuntime

runtime = SingleThreadedAgentRuntime()
await SimpleAgent.register(runtime, "simple_agent", lambda: SimpleAgent())

runtime.start()
response = await runtime.send_message(Message("Hello!"), AgentId("simple_agent", "default"))
print(response.content)

await runtime.stop()
await runtime.close()
```

---

## 8. Core: Inter-Agent Communication

### Agents talking to each other via the Runtime

The real power: agents can **send messages to other agents** using `self.send_message()`.

```mermaid
graph TD
    USER["User"]:::user -->|"go"| RPS["RockPaperScissors<br/>Agent (Judge)"]:::judge
    RPS -->|"instruction"| P1["Player 1<br/>(GPT-4o-mini)"]:::p1
    RPS -->|"instruction"| P2["Player 2<br/>(Llama 3.2)"]:::p2
    P1 -->|"rock/paper/scissors"| RPS
    P2 -->|"rock/paper/scissors"| RPS
    RPS -->|"verdict"| USER

    classDef user fill:#f77f00,color:#fff
    classDef judge fill:#d62828,color:#fff
    classDef p1 fill:#0078d4,color:#fff
    classDef p2 fill:#2d6a4f,color:#fff
```

### Rock-Paper-Scissors Example (3 agents)

```python
class RockPaperScissorsAgent(RoutedAgent):
    def __init__(self, name):
        super().__init__(name)
        model_client = OpenAIChatCompletionClient(model="gpt-4o-mini")
        self._delegate = AssistantAgent(name, model_client=model_client)

    @message_handler
    async def handle(self, message: Message, ctx: MessageContext) -> Message:
        instruction = "Respond with one word: rock, paper, or scissors."

        # Send to other agents via self.send_message()
        response1 = await self.send_message(
            Message(content=instruction),
            AgentId("player1", "default")
        )
        response2 = await self.send_message(
            Message(content=instruction),
            AgentId("player2", "default")
        )

        # Judge the result
        result = f"Player 1: {response1.content}\nPlayer 2: {response2.content}"
        judgement_msg = TextMessage(content=f"Who wins?\n{result}", source="user")
        response = await self._delegate.on_messages([judgement_msg], ctx.cancellation_token)
        return Message(content=result + "\n" + response.chat_message.content)
```

### Wrapping AgentChat inside Core

A common pattern — use AgentChat's `AssistantAgent` as a **delegate** inside a `RoutedAgent`:

```python
class MyLLMAgent(RoutedAgent):
    def __init__(self):
        super().__init__("LLMAgent")
        model_client = OpenAIChatCompletionClient(model="gpt-4o-mini")
        self._delegate = AssistantAgent("LLMAgent", model_client=model_client)

    @message_handler
    async def handle(self, message: Message, ctx: MessageContext) -> Message:
        text_msg = TextMessage(content=message.content, source="user")
        response = await self._delegate.on_messages([text_msg], ctx.cancellation_token)
        return Message(content=response.chat_message.content)
```

> **This is the bridge:** Core handles routing & lifecycle, AgentChat handles LLM interaction.

---

## 9. Distributed Runtime (gRPC)

### From Single-Process to Multi-Process

AutoGen Core supports **distributed agents** across processes via gRPC:

```mermaid
graph TD
    subgraph "Process 1 — Host"
        HOST["GrpcWorkerAgentRuntimeHost<br/>localhost:50051"]:::host
    end
    subgraph "Process 2 — Worker 1"
        W1["GrpcWorkerAgentRuntime"]:::worker
        A1["Player1Agent"]:::agent
    end
    subgraph "Process 3 — Worker 2"
        W2["GrpcWorkerAgentRuntime"]:::worker
        A2["Player2Agent"]:::agent
    end
    subgraph "Process 4 — Worker 3"
        W3["GrpcWorkerAgentRuntime"]:::worker
        A3["Judge Agent"]:::agent
    end

    W1 <-->|"gRPC"| HOST
    W2 <-->|"gRPC"| HOST
    W3 <-->|"gRPC"| HOST

    classDef host fill:#d62828,color:#fff
    classDef worker fill:#f77f00,color:#fff
    classDef agent fill:#0078d4,color:#fff
```

### Setting up a Distributed Runtime

```python
from autogen_ext.runtimes.grpc import GrpcWorkerAgentRuntimeHost, GrpcWorkerAgentRuntime

# 1. Start the host (message broker)
host = GrpcWorkerAgentRuntimeHost(address="localhost:50051")
host.start()

# 2. Create workers (can be in separate processes!)
worker1 = GrpcWorkerAgentRuntime(host_address="localhost:50051")
await worker1.start()
await Player1Agent.register(worker1, "player1", lambda: Player1Agent("player1"))

worker2 = GrpcWorkerAgentRuntime(host_address="localhost:50051")
await worker2.start()
await Player2Agent.register(worker2, "player2", lambda: Player2Agent("player2"))

worker3 = GrpcWorkerAgentRuntime(host_address="localhost:50051")
await worker3.start()
await Judge.register(worker3, "judge", lambda: Judge("judge"))

# 3. Send message to trigger the flow
response = await worker3.send_message(Message(content="Go!"), AgentId("judge", "default"))

# 4. Cleanup
await worker1.stop()
await worker2.stop()
await worker3.stop()
await host.stop()
```

### Standalone vs Distributed

| Aspect | Standalone | Distributed |
|--------|-----------|-------------|
| Runtime | `SingleThreadedAgentRuntime` | `GrpcWorkerAgentRuntimeHost` + `GrpcWorkerAgentRuntime` |
| Processes | Single | Multiple (via gRPC) |
| Scaling | Limited | Horizontal |
| Use case | Dev/testing, small apps | Production, heavy workloads |
| Message delivery | In-memory | Network (gRPC) |

---

## 10. Self-Creating Agent Swarm (Final Project)

The Day 5 project is a **self-replicating agent system** — agents that create other agents!

### Architecture

```mermaid
graph TD
    WORLD["world.py<br/>Orchestrator"]:::world -->|"create agent1.py"| CREATOR["Creator Agent<br/>(writes Python code)"]:::creator
    WORLD -->|"create agent2.py"| CREATOR
    WORLD -->|"create agentN.py"| CREATOR

    CREATOR -->|"generates code"| LLM["GPT-4o-mini<br/>(temperature=1.0)"]:::llm
    CREATOR -->|"writes file"| FILE["agent{i}.py"]:::file
    CREATOR -->|"registers"| RT["gRPC Runtime"]:::runtime
    CREATOR -->|"asks for idea"| NEW["New Agent"]:::new

    NEW -->|"50% chance"| BOUNCE["Bounces idea off<br/>another agent"]:::bounce

    classDef world fill:#d62828,color:#fff
    classDef creator fill:#f77f00,color:#fff
    classDef llm fill:#0078d4,color:#fff
    classDef file fill:#52b788,color:#fff
    classDef runtime fill:#1b4332,color:#fff
    classDef new fill:#9b59b6,color:#fff
    classDef bounce fill:#74c69d,color:#000
```

### File Structure

```
5_autogen/
├── world.py        ← Orchestrator: spawns creator, creates N agents
├── creator.py      ← Creator agent: uses LLM to write new agent code
├── agent.py        ← Template agent (used as reference for new agents)
├── messages.py     ← Shared Message dataclass + agent discovery
├── agent1.py       ← Auto-generated agent (created at runtime)
├── agent2.py       ← Auto-generated agent (created at runtime)
└── ...
```

### How it works (step by step)

1. **`world.py`** starts a gRPC host + worker, registers a `Creator`
2. Sends `N` concurrent messages to Creator: `"agent1.py"`, `"agent2.py"`, etc.
3. **`creator.py`** reads `agent.py` as a template, asks GPT to generate a **new unique agent** with different personality/interests
4. Creator **writes the code to disk**, **imports it**, and **registers** the new agent with the runtime
5. Creator asks the new agent for a business idea
6. The new agent has a **50% chance** of bouncing the idea off another agent for refinement
7. Final idea is written to `idea{i}.md`

### The Creator Agent (key code)

```python
class Creator(RoutedAgent):
    @message_handler
    async def handle(self, message, ctx):
        filename = message.content  # e.g. "agent3.py"
        # Ask LLM to generate new agent code based on template
        response = await self._delegate.on_messages([template_prompt], ctx.cancellation_token)
        # Write code to file
        with open(filename, "w") as f:
            f.write(response.chat_message.content)
        # Dynamically import and register
        module = importlib.import_module(agent_name)
        await module.Agent.register(self.runtime, agent_name, lambda: module.Agent(agent_name))
        # Get an idea from the new agent
        result = await self.send_message(Message("Give me an idea"), AgentId(agent_name, "default"))
        return Message(content=result.content)
```

### The Agent Template (key code)

```python
class Agent(RoutedAgent):
    CHANCES_THAT_I_BOUNCE_IDEA_OFF_ANOTHER = 0.5

    @message_handler
    async def handle_message(self, message, ctx):
        response = await self._delegate.on_messages([text_message], ctx.cancellation_token)
        idea = response.chat_message.content
        # 50% chance to refine with another agent
        if random.random() < self.CHANCES_THAT_I_BOUNCE_IDEA_OFF_ANOTHER:
            recipient = messages.find_recipient()  # picks random agent
            response = await self.send_message(Message(content=idea), recipient)
            idea = response.content
        return Message(content=idea)
```

### Running it

```bash
python world.py
# Creates 20 agents, each generates business ideas, some collaborate
# Output: idea1.md, idea2.md, ..., idea20.md
```

---

## 11. Cheat Sheet & Key Patterns

### Essential Imports

```python
# AgentChat layer
from autogen_agentchat.agents import AssistantAgent
from autogen_agentchat.messages import TextMessage, MultiModalMessage
from autogen_agentchat.teams import RoundRobinGroupChat
from autogen_agentchat.conditions import TextMentionTermination
from autogen_ext.models.openai import OpenAIChatCompletionClient
from autogen_core import CancellationToken

# Core layer
from autogen_core import AgentId, RoutedAgent, message_handler, MessageContext
from autogen_core import SingleThreadedAgentRuntime

# Tool adapters
from autogen_ext.tools.langchain import LangChainToolAdapter
from autogen_ext.tools.mcp import StdioServerParams, mcp_server_tools

# Distributed
from autogen_ext.runtimes.grpc import GrpcWorkerAgentRuntimeHost, GrpcWorkerAgentRuntime
```

### AgentChat Patterns

```python
# Basic agent
agent = AssistantAgent(name="x", model_client=client, system_message="...")

# With tools
agent = AssistantAgent(name="x", model_client=client, tools=[func], reflect_on_tool_use=True)

# With structured output
agent = AssistantAgent(name="x", model_client=client, output_content_type=MyModel)

# Send messages
response = await agent.on_messages([message], cancellation_token=CancellationToken())
response.chat_message.content   # final answer
response.inner_messages         # tool calls, intermediate steps
```

### Core Patterns

```python
# Define agent
class MyAgent(RoutedAgent):
    @message_handler
    async def handle(self, message: Message, ctx: MessageContext) -> Message:
        ...

# Register & run
runtime = SingleThreadedAgentRuntime()
await MyAgent.register(runtime, "my_agent", lambda: MyAgent())
runtime.start()
response = await runtime.send_message(Message("hi"), AgentId("my_agent", "default"))
await runtime.stop()
```

### Full Concept Map

```mermaid
graph LR
    subgraph "AgentChat"
        Model["Model Client"]:::model
        Agent["AssistantAgent"]:::agent
        Team["Team (RoundRobin)"]:::team
        Tools["Tools"]:::tools
    end

    subgraph "Core"
        Runtime["Runtime"]:::runtime
        Routed["RoutedAgent"]:::routed
        MsgH["@message_handler"]:::handler
        AgentID["AgentId(type, key)"]:::id
    end

    subgraph "Extensions"
        LC["LangChain Adapter"]:::ext
        MCPx["MCP Tools"]:::ext
        gRPC["gRPC Distributed"]:::ext
    end

    Model --> Agent
    Tools --> Agent
    Agent --> Team
    Agent -->|"delegate inside"| Routed
    Runtime --> Routed
    MsgH --> Routed
    AgentID --> Runtime
    LC --> Tools
    MCPx --> Tools
    gRPC --> Runtime

    classDef model fill:#0078d4,color:#fff
    classDef agent fill:#2d6a4f,color:#fff
    classDef team fill:#52b788,color:#fff
    classDef tools fill:#f77f00,color:#fff
    classDef runtime fill:#d62828,color:#fff
    classDef routed fill:#1b4332,color:#fff
    classDef handler fill:#74c69d,color:#000
    classDef id fill:#95d5b2,color:#000
    classDef ext fill:#9b59b6,color:#fff
```

---

## 📋 Quick Reference: Lab → Topic Mapping

| Day | Lab | Topics Covered |
|-----|-----|----------------|
| **Day 1** (Videos 91–94) | `1_lab1_autogen_agentchat.ipynb` | Model client, Messages, AssistantAgent, tools (Python functions), `on_messages`, `reflect_on_tool_use`, SQLite integration |
| **Day 2** (Videos 95–97) | `2_lab2_autogen_agentchat.ipynb` | Multi-modal messages, structured outputs (`output_content_type`), LangChain tool adapter, Teams (RoundRobinGroupChat), termination conditions, MCP server integration |
| **Day 3** (Videos 98–101) | `3_lab3_autogen_core.ipynb` | AutoGen Core concepts, `RoutedAgent`, `@message_handler`, `SingleThreadedAgentRuntime`, AgentId, inter-agent messaging, delegate pattern (AgentChat inside Core), Rock-Paper-Scissors |
| **Day 4** (Videos 102–104) | `4_lab4_autogen_distributed.ipynb` | gRPC distributed runtime, `GrpcWorkerAgentRuntimeHost`, `GrpcWorkerAgentRuntime`, multi-worker setup, cross-process agent communication |
| **Day 5** (Videos 105–107) | `world.py` + `creator.py` + `agent.py` + `messages.py` | Self-creating agent swarm, dynamic code generation, runtime agent registration, inter-agent idea refinement, `asyncio.gather` for concurrency |

---

*Generated as a fast-track reference for the Microsoft AutoGen module.*
