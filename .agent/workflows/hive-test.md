# Testing Workflow

Run goal-based evaluation tests for agents to verify they achieve their success criteria and respect constraints.

## Workflow Overview

1. **Check existing tests**: `ls exports/AGENT_NAME/tests/`
2. **Setup Credentials**: Ensure ALL required API keys are set (`ANTHROPIC_API_KEY` and any tool-specific keys).
3. **Generate Tests**: Create `test_constraints.py` and `test_success_criteria.py`.
4. **Run Tests**: Use `pytest`.
5. **Debug failures**: Analyze stack traces and logs.

## ⚠️ Credential Requirements for Testing

**CRITICAL: Testing requires ALL credentials the agent depends on.**

- **LLM API Key**: `ANTHROPIC_API_KEY` is always required.
- **Tool Keys**: e.g., `BRAVE_SEARCH_API_KEY`, `HUBSPOT_ACCESS_TOKEN`.

### Enforcing Credentials in Tests

Include this snippet in your test files to skip tests if credentials are missing:
```python
import os
import pytest
from aden_tools.credentials import CredentialManager

pytestmark = pytest.mark.skipif(
    not CredentialManager().is_available("anthropic") and not os.environ.get("MOCK_MODE"),
    reason="API key required for real testing. Set ANTHROPIC_API_KEY or use MOCK_MODE=1."
)
```

## Step-by-Step Testing

### Step 1: Initialize Test Environment
Create the tests directory: `mkdir -p exports/AGENT_NAME/tests/`.
Create `conftest.py` for shared fixtures.

### Step 2: Write Constraint Tests
Verify that the agent respects its defined constraints (e.g., "Must not mention competitors").
```python
@pytest.mark.asyncio
async def test_constraint_no_competitors():
    result = await default_agent.run({"input": "..."})
    assert "competitor_name" not in result.output_text
```

### Step 3: Write Success Criteria Tests
Verify that the agent achieves its goals (e.g., "Must find 3 relevant leads").
```python
@pytest.mark.asyncio
async def test_success_find_leads():
    result = await default_agent.run({"input": "..."})
    assert len(result.output["leads"]) >= 3
```

### Step 4: Run the Suite
```bash
PYTHONPATH=exports uv run pytest exports/AGENT_NAME/tests/
```

## Mock Mode
`MOCK_MODE=1` bypasses LLM calls and tools. Use it only for verifying graph connectivity and basic code health.
```bash
MOCK_MODE=1 PYTHONPATH=exports uv run pytest exports/AGENT_NAME/tests/
```

## Debugging Failed Tests

On failure, categorize the error:
- **IMPLEMENTATION_ERROR**: Code bug in nodes or agent logic.
- **LOGIC_ERROR**: Goal definition is too strict or incorrect.
- **EDGE_CASE**: Input scenario not handled by the agent.

### Iteration Loop
1. Run test → Failure
2. Check logs: `pytest -v -s exports/AGENT_NAME/tests/test_file.py::test_name`
3. Identify root cause in `agent.py` or `nodes/__init__.py`.
4. Apply fix and re-run.
