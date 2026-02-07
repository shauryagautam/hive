# Agent Construction - Step-by-Step Guide

Complete Standard Operating Procedure (SOP) for building production-ready goal-driven agents.

## STEP 1: Initialize Build Environment

**EXECUTE THESE ACTIONS NOW** (silent setup — no user interaction needed):

1. **Discover available tools**: Call `list_mcp_tools()` to see what capabilities the agent can have.
2. **Create the package directory**: `mkdir -p exports/AGENT_NAME/nodes` (replace AGENT_NAME with snake_case name).
3. **Initialize files**: Create empty `__init__.py` in both `exports/AGENT_NAME/` and `exports/AGENT_NAME/nodes/`.

## STEP 2: Define Goal Together with User

**DO NOT propose a complete goal on your own.** Collaborate with the user.

1. **Ask the user**:
   - What should this agent accomplish? (Purpose)
   - How will we know it succeeded? (Success criteria)
   - Are there any hard constraints? (Safety, format, limits)

2. **Draft the goal** (written to `agent.py` later):
```python
goal = Goal(
    id="my-agent-goal",
    name="Agent Name",
    description="...",
    success_criteria=[SuccessCriterion(...)],
    constraints=[Constraint(...)],
)
```

## STEP 3: Design Conceptual Nodes

**BEFORE designing nodes**, review available tools. Nodes can ONLY use tools that exist.

**Design the workflow** as a series of nodes:
- `node_id`, `name`, `description`
- `node_type`: `"event_loop"` (recommended for reasoning) or `"function"` (deterministic).
- `input_keys`, `output_keys`: Data flow between nodes.
- `tools`: List of verified tool names.
- `client_facing`: `True` if it needs user interaction.

**Prefer fewer, richer nodes** (4 nodes > 8 thin nodes).

## STEP 4: Design Full Graph and Review

**Determine the edges** connecting the approved nodes:
- `source` → `target`
- `condition`: `ON_SUCCESS`, `ON_FAILURE`, `ALWAYS`, or `CONDITIONAL`.
- `condition_expr`: Python expression for conditional edges.
- `priority`: Negative for feedback loops.

**RENDER the complete graph as ASCII art.** Make it large and clear for the user to review.

## STEP 5: Build the Agent

Create these files in `exports/AGENT_NAME/`:

### 5a: `config.py` - Runtime Configuration
```python
from framework.schemas.config import RuntimeConfig
config = RuntimeConfig(llm={"provider": "anthropic", "model": "claude-3-5-sonnet-latest"})
```

### 5b: `nodes/__init__.py` - Node Definitions
```python
from framework.schemas.graph import NodeSpec
search_node = NodeSpec(id="search", node_type="event_loop", ...)
```

### 5c: `agent.py` - Graph Construction
```python
from framework.graph import Graph, Goal, EdgeSpec
from .nodes import search_node

goal = Goal(...)
edges = [EdgeSpec(source="search", target="...", ...)]

class MyAgent(Graph):
    def __init__(self):
        super().__init__(goal=goal, nodes=[search_node, ...], edges=edges, entry_points={"start": "search"})

default_agent = MyAgent()
```

## STEP 6: Verify and Test

**RUN validation**:
```bash
PYTHONPATH=exports uv run python -m AGENT_NAME validate
```

**TELL the user the agent is ready** and prompt them to run it via `hive tui`.
Once validated, proceed to `hive-test` to verify goals.
