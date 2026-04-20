<!--
  Per-project security rotation plan for a pure-web project (Next.js, Remix,
  SvelteKit, Vite + Vercel, etc.). Drop into the repo root as
  SECURITY-ROTATION.md and let the agent fill in the {{...}} placeholders.

  For Expo / EAS / native apps use SECURITY-ROTATION-mobile.template.md instead.
-->

# Security rotation — `{{PROJECT_SLUG}}`

> Tracks the {{INCIDENT_NAME}} response for this project. Companion plan at the org level: `{{path-to-ROTATION-PLAN.md}}`.

**Architecture:** {{Next.js app router / Remix / Vite / etc.}}
**Domains:** {{primary domain}}, {{additional domains}}
**Surface:** web only — no native app, no client binary distribution. Every secret rotation propagates within minutes of a Vercel redeploy.

{{One-line summary of what makes this project's rotation interesting — e.g. "highest-risk project: production DB + 5 OAuth integrations" or "single Klaviyo key, low blast radius".}}

---

## How env vars are consumed

| Var class | Where they run | Inlined into shipped JS? | Rotation propagation |
|---|---|---|---|
| `NEXT_PUBLIC_*` / `VITE_*` / `REACT_APP_*` | Browser bundle | YES (build-time inlining) | Live on next deploy + page load (<5 min) |
| Everything else (server) | Node runtime in serverless functions | NO | Live on next deploy invocation (<5 min) |
| Vars marked Sensitive | Server only | NO | Already safe per Vercel — no action required |

There is no client-side cache concern beyond browser asset caching, which the framework fingerprints; users hit the new bundle on next page load.

---

## Rotation procedure (per secret)

1. **Provider:** rotate at the upstream console; copy new value.
2. **Vercel:** at https://vercel.com/{{TEAM_SLUG}}/{{PROJECT_SLUG}}/settings/environment-variables — find var → Edit → paste new value → toggle **Sensitive** → Save.
3. **Local:** if you have a `.env.local` for dev, update it.
4. **Redeploy:** Vercel auto-redeploys on env-var save. Wait for the new deployment to be `READY`.
5. **Verify:** smoke test the relevant feature (DB query, OAuth install, AI call, etc.).
6. **Revoke** old value at provider after verification.
7. Tick the checkbox below.

---

## Dependency-ordered rotation

Order matters — rotate database first so dependent services don't see a partial state.

### Round 1 — Database & storage

- [ ] **`{{VAR_NAME}}`** — [{{provider rotate page}}]({{URL}}). {{one-line action}}. Verify: {{what to test}}.

### Round 2 — Internal webhook secrets

> Generate locally: `openssl rand -hex 32`. These are HMAC keys you control on both sides; producer + consumer must update atomically in the same deploy.

- [ ] **`{{WEBHOOK_VAR}}`** — generate new, update Vercel, deploy. Same value must be in {{any cron/worker/external caller}}.

### Round 3 — Third-party API keys (each independent)

- [ ] **`{{VAR_NAME}}`** — [{{provider rotate page}}]({{URL}}). Verify: {{what to test}}.

### Round 4 — Integration platform auth-configs

> Reconnect each integration in {{platform name}} to issue a new auth-config ID.

- [ ] **`{{AUTH_CONFIG_VAR}}`** — [reconnect]({{URL}}).

### Round 5 — OAuth apps (provider-coordinated, watch redirect URIs)

- [ ] **{{ProviderName}}** — `{{CLIENT_ID_VAR}}` + `{{CLIENT_SECRET_VAR}}`
  - [{{Provider OAuth admin}}]({{URL}}) → app → Reset client secret.
  - Confirm app's redirect URLs still point at production.
  - Test full OAuth install on a dev/test account.

### Round 6 — Public form / abuse-prevention keys (low priority)

- [ ] **`{{NEXT_PUBLIC_ABUSE_KEY}}`** — [{{provider}}]({{URL}}). Public-by-design but rotate to deny abuse.

---

## Cleanup checklist (after all rounds)

- [ ] Trigger one final clean redeploy of production.
- [ ] Smoke-test the full happy path: {{list end-to-end flows for this project}}.
- [ ] Confirm Sensitive vars (Stripe, etc.) are still **Sensitive**.
- [ ] Audit usage logs for unfamiliar activity in the 30 days before rotation:
  - [{{Provider 1}} usage]({{URL}})
  - [{{Provider 2}} logs]({{URL}})
- [ ] Search this repo for hardcoded fallbacks or leaked values:
  ```sh
  rg -n 'process\.env\.\w+\s*\|\|\s*["'\'']' --type ts --type js
  rg -n 'sk-|sbp_|shpat_|whsec_|re_|phc_' --type ts --type js
  ```
- [ ] Search git history for committed secrets:
  ```sh
  git log -p -S 'sk-' -S 'sbp_' -S 'shpat_'
  ```

---

## Rollback

For any rotated secret: re-paste the old value at the Vercel env page, save, redeploy. Live in <2 min. **You only have ~10 min to rollback before you've revoked the old key at the provider** — that's the dangerous window. Don't revoke at the provider until verification passes.
