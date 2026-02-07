# Building Agents - Patterns & Best Practices

Design patterns, examples, and best practices for building robust goal-driven agents.

## Design Principles

- **Fewer, Richer Nodes**: Prefer 4 nodes that do complete tasks (e.g., "Research", "Draft", "Review") over 8 thin nodes that do single tool calls.
- **Transparent Build**: Write files to `exports/AGENT_NAME/` immediately as components are approved. No hidden state.
- **Goal-Driven**: Every node and edge should serve the agent's defined success criteria.

## Multi-Turn Interaction Patterns

Use `client_facing=True` on `event_loop` nodes for conversational interaction.

### STEP 1 / STEP 2 pattern (Required for Client-Facing)
- **STEP 1**: Text-only conversation. Use LLM reasoning to gather info or explain status. No tool calls.
- **STEP 2**: Once the user has confirmed or provided enough info, call `set_output` with the structured data.

## Edge-Based Routing & Feedback Loops

- **Conditional edges**: Use `condition_expr` on node outputs to decide the next path.
- **nullable_output_keys**: Lists keys that may not be set if other edges are taken.
- **priority**: Use negative priority (e.g., `-1`) for feedback edges to ensure forward progress is checked first.
- **max_node_visits**: Must be `> 1` for any node that is the target of a feedback loop.

## Judge Patterns

The judge is the ONLY mechanism for accepting node exit.
- **Implicit (Default)**: Accepts when all required `output_keys` are set. Works well for simple tasks.
- **SchemaJudge**: Validates output against a Pydantic model. Required for complex structured data.
- **LLMJudge**: Uses a fast LLM to verify quality or logic.

## Parallel Execution (Fan-Out / Fan-In)

Multiple `ON_SUCCESS` edges from one source = parallel execution via `asyncio.gather()`.
- Parallel nodes must have disjoint `output_keys`.
- Only one parallel branch can be `client_facing`.

## Anti-Patterns

- **Relying on session state**: Always persist data to files or output keys.
- **Premature `set_output`**: In client-facing nodes, wait for user confirmation.
- **Too many condition edges**: Use broad success pathways and specific error paths.

## Checklist for Production Ready Agents

- [ ] Agent validates: `uv run python -m AGENT_NAME validate`
- [ ] Nodes are defined in `nodes/__init__.py` using `NodeSpec`.
- [ ] Feedback targets have `max_node_visits > 1`.
- [ ] All required API keys are documented in the agent's `README.md`.
- [ ] Success criteria are measurable and tested in `test_success_criteria.py`.
