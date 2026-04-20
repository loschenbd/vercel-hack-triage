<!--
  Top-level rotation plan.

  WHERE THIS FILE LIVES:
    Save it as `ROTATION-PLAN.md` at the ROOT of your triage repo (i.e. one
    level above `playbook/`, sibling to `forensics-YYYY-MM-DD/` and
    `per-project-plans/`). The default `.gitignore` ignores `/ROTATION-PLAN.md`
    at exactly that path so your populated plan stays local.

    Final layout once you've run Prompts 1–3:

      your-triage-repo/
      ├── playbook/                     # generic, committed
      ├── ROTATION-PLAN.md              # ← this file (gitignored)
      ├── per-project-plans/            # gitignored
      │   ├── README.md
      │   └── <project-slug>.md
      └── forensics-YYYY-MM-DD/         # gitignored

  The agent populates the {{...}} placeholders from the forensics snapshot.

  Style rules the agent should follow:
    - Every secret gets two inline links: [rotate] (provider page) + [Vercel env].
    - Group by project; biggest blast radius first; within project, by Round.
    - Mark Phase 0 items as you complete them; don't fake completion.
-->

# {{ORG_OR_TEAM_NAME}} — Secret Rotation Plan

**Incident:** {{INCIDENT_NAME_AND_LINK}}
**Team:** `{{TEAM_SLUG}}` (`{{TEAM_ID}}`)
**Inventory date:** {{YYYY-MM-DD}}
**Scope:** {{N}} projects, {{M}} env vars, {{K}} high-priority rotations + {{L}} follow-ups

> Per Vercel: env vars marked **Sensitive** are stored such that they cannot be read and have no evidence of access. Everything else (`encrypted` or `plain`) should be treated as potentially exposed.

---

## How to use this plan

Each rotatable secret has two inline links:

- **`[rotate]`** — direct deep link to where you generate the new value at the provider.
- **`[Vercel env]`** — direct deep link to that project's env-var settings page where you paste the new value (always re-add as **Sensitive**).

Per-secret loop:

1. Click `[rotate]` → generate new value at provider.
2. Click `[Vercel env]` → remove old var, add new value, mark **Sensitive**.
3. Update local `.env*` + your secret manager.
4. Trigger a redeploy (auto on env-var save in most cases).
5. Verify the new value works, then revoke the old one at the provider.
6. Tick the checkbox.

Forensic snapshot lives at `forensics-{{YYYY-MM-DD}}/`.

---

## Phase 0 — Containment & evidence

- [{{x_or_blank}}] **Snapshot env vars** → saved at `forensics-{{YYYY-MM-DD}}/env-snapshot/`.
- [{{x_or_blank}}] **Enumerate team members** → {{N}} member(s); MFA status: {{summary}}.
- [{{x_or_blank}}] **Enable MFA** on every account that doesn't have it.
- [{{x_or_blank}}] **Enumerate Vercel access tokens** → {{N}} total, {{stale}} stale.
- [{{x_or_blank}}] **Delete stale Vercel tokens**.
- [{{x_or_blank}}] **Enumerate integrations, domains, webhooks, recent deploys** → {{summary}}.
- [ ] **Audit Vercel activity log manually** — [team activity]({{VERCEL_TEAM_ACTIVITY_URL}}) and each project's Activity tab. Last 30 days.
- [ ] **Review installed integrations** — [team integrations]({{VERCEL_TEAM_INTEGRATIONS_URL}}). Anything with `read-write:project-env-vars` is high-value to attackers.
- [ ] **Check identity provider for the IOC** — search for `{{IOC_OAUTH_APP_ID_OR_INDICATOR}}` and revoke any user grants.
- [ ] **Rotate the Vercel CLI token** (do last) — revoke at [account/tokens](https://vercel.com/account/tokens), then `vercel login`.

Findings doc: [`forensics-{{YYYY-MM-DD}}/PHASE-0-FINDINGS.md`](forensics-{{YYYY-MM-DD}}/PHASE-0-FINDINGS.md).

---

<!-- For each project, biggest blast radius first, repeat the block below. -->

## Phase 1 — `{{PROJECT_SLUG}}` (production traffic, biggest blast radius)

**Project:** `{{PROJECT_ID}}` · **Domain:** `{{DOMAIN}}` · **{{K}} high-priority secrets**
**Vercel env page:** [{{PROJECT_SLUG}} → Environment Variables](https://vercel.com/{{TEAM_SLUG}}/{{PROJECT_SLUG}}/settings/environment-variables)
**Per-project plan:** [`per-project-plans/{{PROJECT_SLUG}}.md`](per-project-plans/{{PROJECT_SLUG}}.md)

> Strategy: rotate in dependency order. Database first (everything depends on it), then internal webhook secrets (so producers/consumers can't get out of sync), then third-party APIs, then OAuth apps.

### 1.1 Database & storage

- [ ] **`{{VAR_NAME}}`** — [rotate]({{PROVIDER_ROTATE_URL}}) · [Vercel env](https://vercel.com/{{TEAM_SLUG}}/{{PROJECT_SLUG}}/settings/environment-variables)
  - {{one-line action / verification note}}

### 1.2 Internal webhook secrets

> Generate locally: `openssl rand -hex 32`.

- [ ] **`{{VAR_NAME}}`** — [Vercel env](https://vercel.com/{{TEAM_SLUG}}/{{PROJECT_SLUG}}/settings/environment-variables) · update consumers in the same deploy.

### 1.3 Third-party API keys

- [ ] **`{{VAR_NAME}}`** — [rotate]({{PROVIDER_ROTATE_URL}}) · [Vercel env](https://vercel.com/{{TEAM_SLUG}}/{{PROJECT_SLUG}}/settings/environment-variables)

### 1.4 Integration platform auth-configs (Composio, etc.)

- [ ] **`{{VAR_NAME}}`** — [reconnect]({{INTEGRATION_RECONNECT_URL}}) · [Vercel env](https://vercel.com/{{TEAM_SLUG}}/{{PROJECT_SLUG}}/settings/environment-variables)

### 1.5 OAuth apps (provider-coordinated)

- [ ] **{{ProviderName}}** — `{{CLIENT_ID_VAR}}` + `{{CLIENT_SECRET_VAR}}` — [rotate]({{PROVIDER_OAUTH_URL}}) · [Vercel env](https://vercel.com/{{TEAM_SLUG}}/{{PROJECT_SLUG}}/settings/environment-variables)
  - Test the full install + refresh-token flow after rotation.

### 1.6 Project cleanup

- [ ] Final redeploy + smoke test (signup, OAuth installs, ad-platform connections, AI features, webhooks).
- [ ] Confirm any **Sensitive** vars (Stripe etc.) are still marked Sensitive.
- [ ] Audit usage logs at the provider for the 30 days before rotation.

---

<!-- Repeat phases 2..N for additional projects. -->

## Phase {{N}} — Codebase + downstream sweep

- [ ] Search every repo for hardcoded fallbacks:
  ```sh
  rg -n 'process\.env\.\w+\s*\|\|\s*["'\'']' --type ts --type js
  ```
- [ ] Search every repo for any rotated var name in committed `.env*` / example files.
- [ ] Search git history for committed secret prefixes:
  ```sh
  git log -p -S 'sk-' -S 'sbp_' -S 'shpat_' -S 're_' -S 'phc_' -S 'whsec_'
  ```
- [ ] Pull provider usage logs for the 30 days before rotation. Look for unfamiliar IPs, new connected apps, new outbound webhooks.

---

## Quick reference — provider rotation URLs

<!-- Auto-populated by the agent based on which providers appear in the inventory. -->

| Provider | Where to rotate |
|---|---|
| {{Provider}} | {{URL}} |

---

## Per-project Vercel env quick-jump

| Project | Env settings |
|---|---|
| {{PROJECT_SLUG}} | https://vercel.com/{{TEAM_SLUG}}/{{PROJECT_SLUG}}/settings/environment-variables |

---

## Progress tracking

- **Phase 0 (containment):** ☐ not started / ◐ in progress / ✓ done
- **Phase 1 (`{{PROJECT_SLUG}}`, {{K}} secrets):** ☐ not started
- **Phase 2 ...** ☐ not started

---

*Plan generated {{YYYY-MM-DD}} from live Vercel inventory. Forensic snapshot: `forensics-{{YYYY-MM-DD}}/`.*
