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
- `anthropic` (Always required) → `ANTHROPIC_API_KEY`
  - **Where to get it**: Sign up at [anthropic.com](https://anthropic.com), create an API key in [account settings](https://console.anthropic.com/settings/keys)
  - **Local setup**: `export ANTHROPIC_API_KEY=your_key` or add to `.env`
  - **CI/Deployment**: Add as a repository secret or hosting environment variable
- `hubspot` → `HUBSPOT_ACCESS_TOKEN`
- `brave_search` → `BRAVE_SEARCH_API_KEY`
- `google_search` → `GOOGLE_API_KEY`, `GOOGLE_CSE_ID`

### Step 3: Present Auth Options

For each missing credential, determine available methods:
1. **Direct API Key**: User provides the key manually.
2. **Aden Platform (OAuth)**: Recommended for supported integrations (HubSpot, GitHub).
3. **Local Credential Setup**: Advanced programmatic configuration (load from encrypted file or environment variables).

### Step 4: Execute Auth Flow

#### Ensure HIVE_CREDENTIAL_KEY is set
Before storing, verify `HIVE_CREDENTIAL_KEY` is in the environment. **CRITICAL**: This key is as sensitive as the credentials it protects.

**Secure Options (Recommended)**:
- **OS Keychain/Secret Manager**: macOS Keychain, Windows Credential Manager, Linux secret-service, or cloud secret managers (AWS Secrets Manager, Azure Key Vault)
- **Protected File**: Store in a file with strict permissions (`chmod 600`) outside the repo, load at runtime

**Environment Variable (Use with Caution)**:
If using shell profile, ensure:
1. File has strict permissions: `chmod 600 ~/.bashrc`
2. Never commit to git
3. Understand the security trade-off (key stored in plaintext)

```bash
# Generate a key
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"

# Option 1: Export in shell profile (least secure)
export HIVE_CREDENTIAL_KEY="..."

# Option 2: Load from protected file (more secure)
export HIVE_CREDENTIAL_KEY=$(cat ~/.hive/credential_key)
chmod 600 ~/.hive/credential_key
```

#### Option 1: Aden Platform (OAuth)
1. Direct the user to [hive.adenhq.com](https://hive.adenhq.com) to connect integrations.
2. Collect the `ADEN_API_KEY` from the user.
3. Set the environment variable and sync credentials:
```bash
export ADEN_API_KEY="your_aden_api_key_here"
```
```python
from core.framework.credentials import CredentialStore
# The ADEN_API_KEY environment variable is automatically used
store = CredentialStore.with_aden_sync()
```

#### Option 2: Direct API Key
1. Provide setup instructions (e.g., link to HubSpot Private Apps).
2. Collect the key securely from the user.
3. Run a health check (with output suppression to prevent credential leakage):
```python
import sys
import io
from aden_tools.credentials import check_credential_health

# Suppress stdout/stderr during health check to prevent credential leakage
old_stdout, old_stderr = sys.stdout, sys.stderr
sys.stdout, sys.stderr = io.StringIO(), io.StringIO()
try:
    result = check_credential_health("hubspot", token)
finally:
    sys.stdout, sys.stderr = old_stdout, old_stderr

# Sanitize error messages before logging (no tokens, API keys, or credential snippets)
if not result.success:
    safe_message = result.error_code  # Use error codes, not raw messages
    print(f"Health check failed: {safe_message}")
```
4. Store in the local encrypted store:
```python
from core.framework.credentials import CredentialStore, CredentialObject, CredentialKey
from pydantic import SecretStr

store = CredentialStore.with_encrypted_storage()
cred = CredentialObject(
    id="hubspot",
    keys={"HUBSPOT_ACCESS_TOKEN": CredentialKey(name="HUBSPOT_ACCESS_TOKEN", value=SecretStr(token))}
)
store.save_credential(cred)
```

#### Option 3: Local Credential Setup
For advanced users who want to programmatically load credentials from local sources:

1. **Load from Environment Variables**:
```python
import os
from core.framework.credentials import CredentialStore, CredentialObject, CredentialKey
from pydantic import SecretStr

store = CredentialStore.with_encrypted_storage()

# Load from environment
hubspot_token = os.getenv("HUBSPOT_ACCESS_TOKEN")
if hubspot_token:
    cred = CredentialObject(
        id="hubspot",
        keys={"HUBSPOT_ACCESS_TOKEN": CredentialKey(name="HUBSPOT_ACCESS_TOKEN", value=SecretStr(hubspot_token))}
    )
    store.save_credential(cred)
```

2. **Load from Encrypted File**:
```python
import json
from pathlib import Path
from cryptography.fernet import Fernet
from pydantic import SecretStr

# Read encrypted credential file
key = os.getenv("HIVE_CREDENTIAL_KEY").encode()
cipher = Fernet(key)
encrypted_data = Path("~/.hive/my_credentials.enc").expanduser().read_bytes()
decrypted_data = cipher.decrypt(encrypted_data)
credentials = json.loads(decrypted_data)

# Store in credential store
for cred_id, cred_keys in credentials.items():
    cred = CredentialObject(
        id=cred_id,
        keys={k: CredentialKey(name=k, value=SecretStr(v)) for k, v in cred_keys.items()}
    )
    store.save_credential(cred)
```

3. **Validation**: Always validate credentials after loading:
```python
from aden_tools.credentials import check_credential_health

for cred_id in ["hubspot", "brave_search"]:
    result = check_credential_health(cred_id, store.get_credential(cred_id))
    if not result.success:
        print(f"⚠️  {cred_id}: {result.error_code}")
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
- **NEVER** log credentials during health checks—suppress stdout/stderr or redirect output.
- **ALWAYS** sanitize error messages from health checks (use error codes, not raw messages with tokens).
- **ALWAYS** use `SecretStr` for handling values in Python.
- **ALWAYS** use the local encrypted store (`~/.hive/credentials`).
- **ALWAYS** run health checks before storing credentials.
- **ALWAYS** use `SCREAMING_SNAKE_CASE` for credential key names (e.g., `HUBSPOT_ACCESS_TOKEN`, `BRAVE_SEARCH_API_KEY`).
