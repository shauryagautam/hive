# Agent Development Meta-Workflow

**THIS IS AN EXECUTABLE WORKFLOW. DO NOT explore the codebase or read source files manually. ROUTE to the correct sub-workflow IMMEDIATELY.**

When this workflow is loaded, determine the user's current need and invoke the corresponding sub-workflow:

## Quick Routing Guide

| User Need | Workflow | Command |
|-----------|----------|---------|
| **Learn Fundamentals** | `hive-concepts` | `/hive-concepts` |
| **Build New Agent** | `hive-create` | `/hive-create` |
| **Test Agent Goals** | `hive-test` | `/hive-test` |
| **Optimize/Add Pattern** | `hive-patterns` | `/hive-patterns` |
| **Configure API Keys** | `hive-credentials` | `/hive-credentials` |
| **Fix Broken Agent** | `hive-debugger` | `/hive-debugger` |

---

## Standard Development Cycle (SOP)

1. **Phase 1: Concepts** (Optional) - Read `hive-concepts` to understand the Python-package-based architecture.
2. **Phase 2: Create** - Use `hive-create` to draft the goal, design the graph, and write the Python files.
3. **Phase 3: Credentials** - Use `hive-credentials` to set up and verify all required API keys.
4. **Phase 4: Patterns** (Optional) - Apply best practices like `client_facing` nodes or `SchemaJudge`.
5. **Phase 5: Test** - Use `hive-test` to generate success criteria tests and verify the agent achieves its outcomes.
6. **Phase 6: Debug** - Use `hive-debugger` to analyze logs if tests fail or if the agent behaves unexpectedly during use.

## Core Mandate

- **No Exploration**: Do not search for files or read code unless specifically instructed by a sub-workflow.
- **Incremental Build**: Write code to `exports/AGENT_NAME/` as soon as a design is approved.
- **Goal Focused**: Every action should move the agent closer to meeting its defined success criteria.

---

**Not sure where to start?**
If this is your first time, invoke `hive-concepts`. If you're ready to build, invoke `hive-create`.
