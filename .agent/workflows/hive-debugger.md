# Hive Debugger

Interactive debugging companion that helps developers identify and fix runtime issues in Hive agents by analyzing logs (L1/L2/L3).

## When to Use

- Your agent is failing or producing unexpected results.
- A specific node is retrying repeatedly.
- Tool calls are failing (auth, timeouts, etc.).
- Agent execution is stalled or taking too long.

## Workflow

### Stage 1: Context Gathering
Identify the agent in `exports/AGENT_NAME/` and locate its session logs in `~/.hive/agents/AGENT_NAME/`.

### Stage 2: Triage (L1 Analysis)
Identify which sessions need attention. Look for runs with:
- `retry_count > 3`
- `escalate_count > 2`
- `latency_ms > 60000`
- `status` is "degraded" or "failure".

### Stage 3: Diagnosis (L2 Analysis)
Identify which specific nodes failed. Categorize the issue:
- **Missing Outputs**: Node finished but didn't call `set_output`.
- **Tool Errors**: Tool calls failed (check `tool_error_count`).
- **Retry Loops**: Judge rejected output (check `verdict_counts.RETRY`).
- **Stalled**: High step count with no progress.

### Stage 4: Root Cause (L3 Analysis)
Examine raw logs for the failing node.
- **For Tool Errors**: Check `tool_results` for API messages.
- **For Retry Loops**: Check `verdict_feedback` from the judge.
- **For Logic Errors**: Read the LLM's response text to see where its reasoning failed.

### Stage 5: Fix Recommendations

- **Missing Outputs**: Update system prompt with "STEP 1 / STEP 2" pattern.
- **Retry Loops**: Adjust judge rules or clarify prompt expectations.
- **Tool Errors**: Run `hive-credentials` to verify keys or increase `timeout_ms` in `mcp_servers.json`.
- **Dead Ends**: Add an edge in `agent.py` to handle a specific state.

### Stage 6: Verification
Apply the fix and re-run the agent via `hive tui`. Confirm that `needs_attention` flags no longer appear in the logs.
