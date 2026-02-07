# Setup Credentials

Interactive credential setup for agents with multiple authentication options. Detects what's missing, offers auth method choices, validates with health checks, and stores credentials securely.

## When to Use

- Before running or testing an agent for the first time
- When `AgentRunner.run()` fails with "missing required credentials"
- When a user asks to configure credentials for an agent
- After building a new agent that uses tools requiring API keys

## Workflow

### Step 1: Identify the Agent

Determine which agent needs credentials. The user will either:
- Name the agent directly
- Have an agent directory open in `exports/`

### Step 2: Detect Missing Credentials

Check the agent's nodes and tools in `exports/AGENT_NAME/nodes/__init__.py` or `agent.py`.
Common credentials mapped to tools:
- `anthropic` (Always required)
- `hubspot` → `HUBSPOT_ACCESS_TOKEN`
- `brave_search` → `BRAVE_SEARCH_API_KEY`
- `google_search` → `GOOGLE_API_KEY`, `GOOGLE_CSE_ID`

### Step 3: Present Auth Options

For each missing credential, determine available methods:
1. **Direct API Key**: User provides the key manually.
2. **Aden Platform (OAuth)**: Recommended for supported integrations (HubSpot, GitHub).
3. **Local Credential Setup**: Advanced programmatic configuration.

### Step 4: Execute Auth Flow

#### Ensure HIVE_CREDENTIAL_KEY is set
Before storing, verify `HIVE_CREDENTIAL_KEY` is in the environment or shell profile. If missing, generate one:
```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```
Tell the user to `export HIVE_CREDENTIAL_KEY="..."` in their shell profile.

#### Option 1: Aden Platform (OAuth)
1. Direct the user to [hive.adenhq.com](https://hive.adenhq.com) to connect integrations.
2. Collect the `ADEN_API_KEY` from the user.
3. Sync credentials using the framework:
```python
from core.framework.credentials import CredentialStore
store = CredentialStore.with_aden_sync()
```

#### Option 2: Direct API Key
1. Provide setup instructions (e.g., link to HubSpot Private Apps).
2. Collect the key securely from the user.
3. Run a health check:
```python
from aden_tools.credentials import check_credential_health
result = check_credential_health("hubspot", token)
```
4. Store in the local encrypted store:
```python
from core.framework.credentials import CredentialStore, CredentialObject, CredentialKey
from pydantic import SecretStr

store = CredentialStore.with_encrypted_storage()
cred = CredentialObject(id="hubspot", keys={"access_token": CredentialKey(name="access_token", value=SecretStr(token))})
store.save_credential(cred)
```

### Step 5: Verify Configuration

Run the agent validation tool:
```bash
PYTHONPATH=exports uv run python -m AGENT_NAME validate
```
If "ready" status is achieved, the agent is clear to run.

## Security Rules

- **NEVER** log, print, or echo credential values.
- **NEVER** store credentials in plaintext or git-tracked files.
- **ALWAYS** use `SecretStr` for handling values in Python.
- **ALWAYS** use the local encrypted store (`~/.hive/credentials`).
- **ALWAYS** run health checks before storing credentials.
