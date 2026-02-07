# Building Agents - Core Concepts

Foundational knowledge for building goal-driven agents using the Hive framework.

## Architecture: Python Packages

Agents in Hive are not static JSON configurations; they are full Python packages. This allows for deep customization, complex logic, and easy deployment.

### Package Structure
```
exports/my_agent/
├── __init__.py          # Package exports
├── __main__.py          # CLI Interface (run, info, validate)
├── agent.py             # Main entry point (Goal, Edges, Agent Class)
├── nodes/               # Individual node logic
│   └── __init__.py      # Node specifications (NodeSpec)
├── config.py            # Runtime configuration (LLM models, etc.)
└── README.md            # Agent documentation
```

## Core Building Blocks

### 1. The Goal
Success criteria and constraints that define what the agent is trying to achieve.
- **SuccessCriterion**: Measurable outcomes (e.g., "Find at least 5 leads").
- **Constraint**: Strict rules (e.g., "Do not use paid search").

### 2. Nodes (The Work Units)
Nodes are the vertices of your agent's graph.
- **event_loop**: Reasoning loops that use LLMs. They can call tools and iterate until a judge accepts the output.
- **function**: Deterministic Python functions. Use these for 100% reliable operations that don't need reasoning.

### 3. Edges (The Connections)
Edges define how data and control flow between nodes.
- **On Success / On Failure**: Basic pathing based on node outcome.
- **Conditional**: Pathing based on specific output values.
- **Priority**: Use negative priority for loops (returns to an earlier node).

## Key Components

### The Judge
Every `event_loop` node has a judge that decides when the loop is finished.
- **Implicit**: Finishes when all required output keys are set.
- **SchemaJudge**: Finishes only when output matches a specific Pydantic schema.

### Tool Discovery
Before building a node, you must discover available tools using `list_mcp_tools()`. MCP (Model Context Protocol) is a standardized protocol for exposing tools and resources to AI agents. An agent is only as capable as the tools it can access.

> For more details on MCP, see the [Model Context Protocol specification](https://spec.modelcontextprotocol.io/).

## Interaction Pattern: Client Facing
Nodes marked as `client_facing=True` will pause execution to wait for user input. This is ideal for intake forms, approval checkpoints, or collaborative research.

## Workflow Summary
1. Define **Goal** → 2. Design **Nodes** → 3. Connect **Edges** → 4. Write **Files** → 5. **Validate** & Run.
