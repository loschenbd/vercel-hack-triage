# Strategy

The mental model behind this playbook. Read this once before touching any of the templates or running any of the agent prompts.

---

## The core insight

Vercel stores env vars in three modes:

| Mode | Vercel-internal storage | Readable by an attacker who got into Vercel? |
|---|---|---|
| **Sensitive** | Only ever decrypted at runtime, never returned via API or UI | **No** (per Vercel's bulletin) |
| **Encrypted** | Encrypted at rest, decryptable on demand by the dashboard / API | **Treat as yes** |
| **Plain** | Stored as-is | **Yes** |

In a Vercel-style breach, **everything that was not marked `Sensitive` should be considered exposed.** Everything `Sensitive` is presumed safe until Vercel says otherwise.

That single distinction collapses 90% of the triage work into a binary question per env var.

---

## Triage in one sentence

> For every env var on every project: if it's `Sensitive`, leave it alone; if it's `Encrypted` and grants real access, **rotate it now**; if it's `Encrypted` but a public-by-design value, **rotate it soon**; if it's `Encrypted` but configuration only (URLs, IDs, flags), **leave it but check git history**.

The detailed rubric lives in [`CATEGORIZATION.md`](CATEGORIZATION.md).

---

## Why phased, dependency-ordered rotation

If you just bash through env vars alphabetically you will:

1. Rotate `DATABASE_URL` after some service that depends on it has already started using a stale connection string.
2. Rotate one half of an HMAC pair (producer) without updating the other half (consumer), and break webhook delivery for the duration of the deploy.
3. Rotate an OAuth client secret in the middle of a user's install flow and brick the install.
4. Rotate a key that's also used in a mobile app build, not realise it, and break every device on the old binary the moment you revoke the old value.

The fix is a fixed phase order, executed once per project:

| Round | Class | Why this order |
|---|---|---|
| **1. Database & storage** | Postgres URI, S3/Blob tokens, service-role keys | Everything else depends on the DB; rotate first so nothing is held against a stale connection |
| **2. Internal HMAC / webhook secrets** | Self-issued shared secrets between your services | Rotate producer + consumer atomically in one deploy |
| **3. Third-party API keys** | Anthropic, Notion, Klaviyo, etc. | Each is independent; safe to do in parallel |
| **4. Composio / integration platforms** | Auth-config IDs created by reconnecting an integration | Depends on the underlying API key (Round 3) being valid first |
| **5. OAuth apps** | Shopify, Google Ads, Meta, etc. | Coordinated with the provider; longest verification cycle (must test full install/refresh flow) |
| **6. Public-by-design follow-ups** | Web3Forms keys, public CDN keys | Low priority but rotate to deny abuse; safe to batch |

For mobile / native apps, **Round 0** comes first: figure out which keys are inlined into the binary (any `EXPO_PUBLIC_*`, native config plugin values, Branch keys, etc.) and plan a separate rollout window for those — typically **14 days minimum** before you can revoke the old value, because users on old binaries will still be using it.

---

## The Phase-0 → Phase-N+1 sequence

This playbook structures the entire response as a fixed phase sequence. Use it as your top-level checklist.

### Phase 0 — Containment & evidence
**Goal:** lock down identity, snapshot everything, and surface anomalies before any rotation begins.

- Snapshot every env var on every project to disk (Prompt 1 in `AGENT-PROMPTS.md` does this via the Vercel MCP + API fallbacks).
- Enumerate team members, access tokens, integrations, domains, webhooks, recent deploys.
- Enable MFA on every human account.
- Revoke stale access tokens and any third-party CLI tokens that haven't been used in 90 days.
- Manually check the Vercel activity log for unfamiliar deploys, env-var reads, or member changes in the last 30 days (the API endpoint requires Pro/Enterprise; on lower tiers do this in the dashboard).
- If you use Google Workspace as your identity provider, search for the IOC OAuth app id from the breach bulletin and revoke any user grants.

**Deliverable:** a `forensics-YYYY-MM-DD/` directory with raw API responses + a written `PHASE-0-FINDINGS.md`.

### Phase 0.5 — Triage & plan generation
**Goal:** turn the raw forensics into a structured, dependency-ordered, per-project rotation plan that you can sign off on before any rotation begins.

This entire phase is agent-driven via Prompts 2–4 in `AGENT-PROMPTS.md`. You stay in the loop as the reviewer.

- **Categorise** every env var across every project as `safe` / `rotate-now` / `rotate` / `low` using the rubric in `CATEGORIZATION.md` (Prompt 2).
- **Generate `ROTATION-PLAN.md`** at the triage repo root from `templates/ROTATION-PLAN.template.md`, with one phase per project (biggest blast radius first), each grouped into the dependency-ordered rounds (DB → HMAC → APIs → integrations → OAuth → public). Every secret gets inline `[rotate]` (provider page) + `[Vercel env]` deep links (Prompt 2).
- **Generate per-project plans** — for each project the agent reads the repo, picks `templates/SECURITY-ROTATION-{web|mobile}.template.md` based on architecture, fills in the variable inventory, and drops a `SECURITY-ROTATION.md` into the repo root + a mirror under `per-project-plans/<slug>.md` (Prompt 3).
- **Generate the per-project index** (`per-project-plans/README.md`) with progress columns and a callout for any "hard mode" mobile/native projects (Prompt 4).
- **Human review gate.** Before continuing, sanity-check severity assignments and dependency order. The next phase is the only one that touches live env vars.

**Deliverable:** `ROTATION-PLAN.md`, one `SECURITY-ROTATION.md` per repo, and `per-project-plans/README.md`. None of these are committed (see `.gitignore`).

### Phase 1 — N — Per-project rotation execution
**Goal:** walk the per-project plans top-to-bottom, rotating every exposed secret in dependency order, with a verification gate before each old key is revoked.

This phase is the per-secret loop in Prompt 5 of `AGENT-PROMPTS.md`. The agent guides; you do the rotation at each provider and the verification in the running app.

- **One phase per project**, in the order the master plan lays out — biggest blast radius first (typically your primary production app).
- **Per secret:** generate the new value at the provider → agent updates Vercel as **Sensitive** + redeploys → you smoke-test in the running app → only then do you revoke the old value at the provider. The verification-before-revocation gate is what preserves your rollback window.
- Re-adding rotated secrets as **Sensitive** is part of the loop so this incident class can't recur with the same blast radius.
- **Mobile projects** route through the mobile template's longer path (EAS build + submit + 14-day adoption tail before old-key revocation).

**Deliverable:** every checkbox in every `SECURITY-ROTATION.md` ticked, with verification notes inline.

### Phase N+1 — Codebase + downstream sweep
**Goal:** make sure no secrets survive in code, builds, or external systems.

- `rg` for hardcoded fallbacks (`process.env.X || "..."`) — common leak source.
- `git log -p -S '<secret-prefix>'` for every distinctive prefix you can think of (`sk-`, `sbp_`, `shpat_`, `re_`, `phc_`, etc.).
- For each rotated provider: pull the **API usage logs** for the 30 days before rotation. Look for unusual call patterns, new IPs, new connected apps, unfamiliar webhook destinations.

**Deliverable:** explicit "no anomalies found in usage logs" or list of follow-ups.

---

## What automation buys you, and what it doesn't

### Automatable

- Pulling the env-var inventory off the Vercel API.
- Listing tokens, members, integrations, domains, webhooks, deploys.
- Pattern-matching env-var names to a severity bucket.
- Generating boilerplate `[rotate]` and `[Vercel env]` deep links per secret.
- Tracking progress (canvas, markdown checkboxes, per-project READMEs).

### NOT automatable

- The actual rotation at the upstream provider (every provider's API is different and most require human-in-the-loop).
- The verification step (does the new value still let the app work?).
- The cleanup at the provider (revoking the old value only after verification passes).
- The judgment call about whether a given env var is actually a secret (`API_VERSION` looks scary but isn't; `SITE_PASSWORD` looks innocuous but is).
- Anything to do with mobile/native apps (build + submit + review + adoption tail is unavoidably human-time).

The playbook leans heavily on automation for everything in the first list and templates / checklists for everything in the second.

---

## Risk model

What this playbook protects against:

- Forgetting to rotate something (the inventory + per-project tracking covers this).
- Rotating things in the wrong order and breaking dependent services (the round structure covers this).
- Revoking the old value before the new value is verified (the per-secret rotation loop has a verification gate before revocation).
- Leaving a backdoor in (the Phase-0 token + member + integration audit covers this).
- Re-introducing the same exposure class next time (re-add every rotated secret as **Sensitive** in Vercel during the per-secret loop).

What it does **not** protect against:

- A breach that already exfiltrated data via these credentials. Rotation stops *future* abuse — past abuse requires log review (Phase N+1) and possibly disclosure / remediation outside the scope of this playbook.
- A compromise that includes your CI/CD secrets store (GitHub Actions secrets, EAS secrets, etc.) — those need to be rotated separately, with the same dependency-ordering discipline.
- A compromise that includes your local dev machine. If you suspect that, treat your laptop as compromised first: rotate every API token you've used locally in the last 90 days, not just Vercel-stored ones.
