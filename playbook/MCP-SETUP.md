# MCP setup

This playbook is driven by an AI agent in [Cursor](https://cursor.com) (or any MCP-aware editor: Claude Desktop, Windsurf, Zed, etc.). Exactly **one MCP server** is required: the [Vercel MCP](https://vercel.com/docs/mcp/vercel-mcp).

The Vercel MCP carries the parts of the triage where it has tools, and the agent falls back to direct Vercel API calls (using your local Vercel CLI token) for everything else. That's the entire surface area of the playbook — nothing else needs to be installed.

---

## Install the Vercel MCP

**Cursor:** click "Add to Cursor" on the [Vercel MCP docs page](https://vercel.com/docs/mcp/vercel-mcp), or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "vercel": {
      "url": "https://mcp.vercel.com",
      "headers": {}
    }
  }
}
```

Sign in to Vercel when prompted. The MCP inherits your dashboard permissions.

**Other editors:** the same `https://mcp.vercel.com` URL works in Claude Desktop, Windsurf, and Zed — see the editor's own MCP install instructions.

---

## Log in to the Vercel CLI

Several Phase-0 endpoints (env vars, tokens, members, integrations, domains, webhooks) aren't exposed by the MCP yet. The agent fills those gaps with direct API calls, authenticating with your locally-installed Vercel CLI token. If you haven't already:

```sh
npm i -g vercel   # or: brew install vercel-cli
vercel login
```

The CLI writes its token to:

- macOS: `~/Library/Application Support/com.vercel.cli/auth.json`
- Linux: `~/.local/share/com.vercel.cli/auth.json`

The agent reads it from there at runtime. You can also set `VERCEL_TOKEN` explicitly in your shell if you prefer.

---

## What the Vercel MCP can do

| Tool | Used in playbook for |
|---|---|
| `list_teams`, `list_projects`, `get_project` | Discover your org structure (start of Prompt 1). |
| `list_deployments`, `get_deployment`, `get_deployment_build_logs`, `get_runtime_logs` | Phase-0 deploy anomaly check. |
| `search_vercel_documentation` | Look up Vercel surfaces mid-triage without leaving the chat. |
| `deploy_to_vercel` | Trigger redeploys after env-var rotations. |

## What the agent does via direct API instead

| Surface | Why you need it | Agent fallback |
|---|---|---|
| List env vars per project | Phase-0 inventory; the basis for triage | `GET /v9/projects/{id}/env?teamId=...&decrypt=false` |
| List team members | Identify accounts without MFA | `GET /v2/teams/{id}/members` |
| List access tokens | Find stale CLI/web tokens to revoke | `GET /v5/user/tokens` |
| List integrations | Find third-party apps with `read-write:project-env-vars` scope | `GET /v2/integrations/configurations?teamId=...&view=account` |
| List webhooks | Catch attacker-installed deploy webhooks | `GET /v1/webhooks?teamId=...` |
| List domains | Catch attacker-added domains | `GET /v5/domains?teamId=...` |
| Audit log | Forensic deep-dive on the last 30 days | `GET /v1/teams/{id}/audit-logs` (Pro/Enterprise only — on lower tiers read the dashboard manually) |

You don't need to memorise these — the prompts in [`AGENT-PROMPTS.md`](AGENT-PROMPTS.md) tell the agent which endpoint to call for each Phase-0 surface.

---

## Verify the setup

Open a chat in your editor and ask:

> List my Vercel teams and projects, and for each project tell me how many env vars it has.

If you get a clean list with env-var counts, you're ready to run Prompt 1. If env-var counts error out, your Vercel CLI token isn't logged in — run `vercel login` and try again.

---

## Why no provider MCPs

Earlier drafts of this doc recommended installing Supabase, Notion, GitHub, PostHog, AWS, and other provider MCPs to "verify rotations" and "audit usage logs." In practice none of that is necessary:

- **Rotation execution happens at each provider's dashboard** (deep-linked from `ROTATION-PLAN.md`). The agent doesn't issue keys for you.
- **Verification is a smoke test in the running app**, not an API call from the agent.
- **Usage-log audits** are easier in the provider's own UI than via an MCP query.

Every additional MCP is a new auth surface. Skip them.

---

## Security notes

- The Vercel MCP inherits your full dashboard scopes. Do this work in an editor session you trust, with chat history that won't be shared.
- The agent's API fallbacks **never write env vars** in the playbook prompts — they only read. Actual rotation always goes through you, at the provider's own dashboard, so a hijacked agent can't rotate behind your back.
- After the incident, rotate the Vercel CLI token (`vercel logout && vercel login`) so the token the MCP fallbacks were using is no longer valid.
