# Multi-Provider Setup

This guide shows how to configure OpenClaude with three providers simultaneously:

1. **z.ai** — OpenAI-compatible coding-focused provider (primary session)
2. **Claude (Anthropic)** — Default first-party provider for interactive sessions
3. **Vertex AI Gateway** — Google Vertex AI via its OpenAI-compatible endpoint, used as a routed sub-agent provider

---

## Architecture Overview

```
Primary session  ──►  Claude (Anthropic)          [ANTHROPIC_API_KEY]
                       │
                       └── sub-agents via agentRouting:
                               Explore / Plan  ──►  z.ai
                               general-purpose ──►  Vertex AI Gateway
                               default         ──►  z.ai
```

The primary interactive session runs on Claude. Sub-agents spawned by the
AgentTool (Explore, Plan, general-purpose, etc.) are routed to either z.ai or
the Vertex AI gateway based on the `agentRouting` table in `~/.claude/settings.json`.

---

## Provider 1 — Claude (Anthropic)

No provider flag is needed. Set your Anthropic API key:

```bash
export ANTHROPIC_API_KEY=sk-ant-your-key-here
# Optional: pin a specific model
# export ANTHROPIC_MODEL=claude-sonnet-4-5
```

This is the **default** when no `CLAUDE_CODE_USE_*` flag is set. The primary
interactive session will use this provider.

---

## Provider 2 — z.ai (coding plan)

z.ai exposes an OpenAI-compatible API. It is used for cost-effective coding
sub-tasks such as exploration and planning.

**As primary session** (instead of Claude):

```bash
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_BASE_URL=https://api.z.ai/v1
export OPENAI_API_KEY=your-z-ai-key-here
export OPENAI_MODEL=your-z-ai-model-here   # e.g. the model name from your z.ai plan
```

**As a sub-agent via agentRouting** (see `~/.claude/settings.json` section below):

Add z.ai to `agentModels` with your API key and endpoint. Sub-agents routed to
`z.ai-coder` will use these credentials automatically.

> Verify your z.ai endpoint URL and model name in your z.ai dashboard. The
> values shown above are placeholders.

---

## Provider 3 — Vertex AI Gateway

Google Vertex AI exposes an OpenAI-compatible endpoint. This allows you to use
Vertex as a routed sub-agent provider without any additional SDK configuration.

**Vertex AI OpenAI-compatible endpoint format:**

```
https://{REGION}-aiplatform.googleapis.com/v1beta1/projects/{PROJECT_ID}/locations/{REGION}/endpoints/openapi
```

**As primary session** (native Vertex SDK, full Anthropic Claude on Vertex):

```bash
export CLAUDE_CODE_USE_VERTEX=1
export ANTHROPIC_VERTEX_PROJECT_ID=your-gcp-project-id
export CLOUD_ML_REGION=us-east5
export GOOGLE_CLOUD_PROJECT=your-gcp-project-id
```

**As a sub-agent via agentRouting** (OpenAI-compatible gateway):

Use a short-lived access token or a service account key converted to a bearer
token. Set `OPENAI_API_KEY` to the token value when adding Vertex to
`agentModels`.

```bash
# Obtain a Google access token (requires gcloud CLI and ADC configured)
gcloud auth print-access-token
```

Add the endpoint and token to `agentModels` in `~/.claude/settings.json`
(see the full example below).

---

## ~/.claude/settings.json — Full Three-Provider Example

This configures sub-agent routing so that coding-focused agents (Explore, Plan)
use z.ai while general-purpose agents fall back to the Vertex AI gateway.

```json
{
  "agentModels": {
    "z.ai-coder": {
      "base_url": "https://api.z.ai/v1",
      "api_key": "your-z-ai-key-here"
    },
    "vertex-gateway": {
      "base_url": "https://us-central1-aiplatform.googleapis.com/v1beta1/projects/YOUR_PROJECT_ID/locations/us-central1/endpoints/openapi",
      "api_key": "your-gcp-access-token-here"
    }
  },
  "agentRouting": {
    "Explore": "z.ai-coder",
    "Plan": "z.ai-coder",
    "general-purpose": "vertex-gateway",
    "default": "z.ai-coder"
  }
}
```

> **Security:** `api_key` values are stored in plaintext. Keep
> `~/.claude/settings.json` private and never commit it to version control.
> For the Vertex gateway, rotate short-lived access tokens regularly or use
> Workload Identity Federation for production.

---

## .env Template

Copy this block into a `.env` file or export into your shell. Uncomment the
block for whichever provider you want as the **primary session** provider.

```bash
# ── Provider 1: Claude (Anthropic) — default, no flag needed ──────────────
ANTHROPIC_API_KEY=sk-ant-your-key-here
# ANTHROPIC_MODEL=claude-sonnet-4-5

# ── Provider 2: z.ai — OpenAI-compatible coding provider ─────────────────
# CLAUDE_CODE_USE_OPENAI=1
# OPENAI_BASE_URL=https://api.z.ai/v1
# OPENAI_API_KEY=your-z-ai-key-here
# OPENAI_MODEL=your-z-ai-model-here

# ── Provider 3: Vertex AI — native SDK (full Claude on Vertex) ────────────
# CLAUDE_CODE_USE_VERTEX=1
# ANTHROPIC_VERTEX_PROJECT_ID=your-gcp-project-id
# CLOUD_ML_REGION=us-central1
# GOOGLE_CLOUD_PROJECT=your-gcp-project-id
```

---

## Switching Between Providers

To temporarily override the primary session provider in your current terminal:

```bash
# Switch to z.ai for this shell session
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_BASE_URL=https://api.z.ai/v1
export OPENAI_API_KEY=your-z-ai-key-here
export OPENAI_MODEL=your-z-ai-model-here
openclaude

# Switch back to Claude (clear the OpenAI flag)
unset CLAUDE_CODE_USE_OPENAI OPENAI_BASE_URL OPENAI_API_KEY OPENAI_MODEL
openclaude

# Switch to Vertex (native SDK)
export CLAUDE_CODE_USE_VERTEX=1
export ANTHROPIC_VERTEX_PROJECT_ID=your-gcp-project-id
export CLOUD_ML_REGION=us-central1
export GOOGLE_CLOUD_PROJECT=your-gcp-project-id
openclaude
```

---

## How agentRouting Works

When OpenClaude's AgentTool spawns a sub-agent (e.g. an Explore agent), it
looks up the agent's `subagent_type` in the `agentRouting` table in
`~/.claude/settings.json`. If a match is found, it resolves the model name to
an entry in `agentModels` and overrides the API client's base URL and key for
that sub-agent only.

Priority order within a single lookup:
1. Agent name (if the spawned agent has a named identity)
2. `subagent_type` (e.g. `"Explore"`, `"Plan"`, `"general-purpose"`)
3. `"default"` key

The primary interactive session is **never affected** by `agentRouting` — it
always uses the environment-variable–configured provider.

---

## LiteLLM Gateway Alternative

If you want all three providers behind a single unified endpoint (with spend
tracking, fallbacks, and retries), see [litellm-setup.md](./litellm-setup.md).
LiteLLM can proxy requests to Anthropic, z.ai, and Vertex simultaneously,
exposing a single OpenAI-compatible URL to OpenClaude.
