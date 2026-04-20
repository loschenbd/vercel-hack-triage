# Agent prompts

Copy-paste prompts that drive an MCP-equipped agent through each phase of the playbook. They're tested in Cursor with Claude; they should work unchanged in any MCP-aware editor.

Each prompt assumes:

- You've installed the MCPs in [`MCP-SETUP.md`](MCP-SETUP.md).
- The agent has access to your filesystem (read + write), shell (for API fallback calls), and the Vercel MCP.
- You're in a working directory where the playbook lives (`playbook/`) and where you want forensics + plans written (e.g. `~/Projects/<your-org>-rotation-triage/`).

After every prompt, **read what the agent did** before continuing to the next one. The whole point of the playbook is human-in-the-loop — the agent does the inventory, you do the judgement.

---

## Prompt 1 — Phase 0 forensics

> I'm responding to a Vercel security incident. Run Phase 0 of `playbook/STRATEGY.md` for me. Specifically:
>
> 1. Use the Vercel MCP (`list_teams`, `list_projects`) to discover my team and projects. If I have multiple teams, list them and ask me which one to triage.
> 2. For every project on that team, fetch the env-var inventory and save the raw JSON under `forensics-YYYY-MM-DD/env-snapshot/<projectId>.json`. The Vercel MCP doesn't expose env vars — fall back to `GET /v9/projects/{id}/env?teamId=...&decrypt=false` using my Vercel CLI token (read it from `$VERCEL_TOKEN`, or from the Vercel CLI's `auth.json` — `playbook/MCP-SETUP.md` lists the OS-specific paths).
> 3. Pull the team identity surface and save under `forensics-YYYY-MM-DD/`:
>     - `members.json` (`GET /v2/teams/{id}/members`)
>     - `tokens.json` (`GET /v5/user/tokens`)
>     - `integrations.json` (`GET /v2/integrations/configurations?teamId=...&view=account`)
>     - `domains.json` (`GET /v5/domains?teamId=...`)
>     - `webhooks.json` (`GET /v1/webhooks?teamId=...`)
> 4. For each project, pull the last 30 days of deployments via `list_deployments` (Vercel MCP) and save as `deploys-<projectId>.json`.
> 5. Write `forensics-YYYY-MM-DD/PHASE-0-FINDINGS.md` summarising:
>     - Headline counts (projects, env vars total, sensitive vs encrypted vs plain, members without MFA, stale tokens, integrations with `read-write:project-env-vars` scope, recent deploys).
>     - Anything anomalous (deploys not authored by me, unfamiliar domains/webhooks/integrations, members I don't recognise).
>     - A manual checklist of items only I can do (enable MFA, check Vercel dashboard activity log, check Google Workspace for the IOC OAuth app from the bulletin).
>
> Use `playbook/templates/PHASE-0-FINDINGS.template.md` as the structure for the summary. Do not modify any env vars or rotate anything — read-only.

The agent will produce a `forensics-YYYY-MM-DD/` directory and a starter `PHASE-0-FINDINGS.md`. Read the findings doc end-to-end before continuing — the manual items at the bottom are non-skippable.

---

## Prompt 2 — Categorisation + master plan (Phase 0.5)

After Phase 0:

> Read `forensics-YYYY-MM-DD/env-snapshot/*.json` and classify every env var by severity using the rubric in `playbook/CATEGORIZATION.md`:
>
> - `safe` — Vercel `type: sensitive`
> - `rotate-now` — real credentials (DB URIs, `_SECRET`, server-side `_API_KEY`/`_TOKEN`, `_PRIVATE_KEY`, `_SERVICE_ROLE`, `BLOB_READ_WRITE_TOKEN`, etc.)
> - `rotate` — lower blast-radius (OAuth client IDs paired with secrets, integration auth-configs, public form keys, mobile SDK live keys)
> - `low` — configuration (URLs, IDs, version strings, feature flags, public-by-design SDK keys)
>
> Apply the override rules from CATEGORIZATION.md (mis-prefixed `*_PUBLIC_*` server credentials → rotate-now). Default ambiguous to `rotate` not `low`.
>
> Then build `ROTATION-PLAN.md` at the repo root from `playbook/templates/ROTATION-PLAN.template.md`:
>
> - Phase 0 already done — link to `forensics-YYYY-MM-DD/PHASE-0-FINDINGS.md`.
> - One phase per project, ordered biggest-blast-radius first (largest count of `rotate-now` items).
> - Within each project, group by round (database → internal HMAC → third-party APIs → integration auth-configs → OAuth apps → public follow-ups).
> - For every secret include two inline links: `[rotate]` (provider's rotation URL — search Vercel docs / your knowledge if unsure, or ask me) and `[Vercel env]` (`https://vercel.com/<team-slug>/<project-slug>/settings/environment-variables`).
> - End with Phase N+1 (codebase sweep).
>
> Show me the plan before writing the file so I can sanity-check the dependency order and severity assignments.

You'll iterate with the agent on miscategorisations and missing rotation links. Don't let it write `ROTATION-PLAN.md` until the inventory looks right.

---

## Prompt 3 — Per-project plans (Phase 0.5)

For each project with `rotate-now` or `rotate` items:

> For project `<project-slug>`, generate a per-project rotation plan:
>
> 1. Read the repo at `<absolute-path-to-repo>` to determine the architecture (Next.js? Tamagui/Expo monorepo? Vite? Other?).
> 2. If it's a pure web project (Next.js, Remix, Vite + Vercel, etc.), use `playbook/templates/SECURITY-ROTATION-web.template.md`.
> 3. If it's an Expo / React Native / EAS project — anything where some env vars are inlined into a native binary at build time — use `playbook/templates/SECURITY-ROTATION-mobile.template.md`. The mobile template covers the rollout-window problem (App Store review, ~14-day adoption tail before old key can be revoked).
> 4. Fill in the variable inventory from `forensics-YYYY-MM-DD/env-snapshot/<projectId>.json`.
> 5. Group secrets into the rounds defined in `playbook/STRATEGY.md`. Order matters — DB first, internal HMAC second, third-party APIs third, integration auth-configs fourth, OAuth apps fifth, public follow-ups last.
> 6. For each secret, include the rotation URL, the verification step (what to test after rotation), and the rollback path.
> 7. Save as `<repo-path>/SECURITY-ROTATION.md` AND copy to `per-project-plans/<project-slug>.md` so the central index stays current.

Repeat per project. Most will take a single prompt; the mobile one will need a few rounds of clarification (especially around `EXPO_PUBLIC_*` ambiguity — see CATEGORIZATION.md).

---

## Prompt 4 — Per-project plan index (Phase 0.5)

Once at least two per-project plans exist:

> Generate `per-project-plans/README.md` from `playbook/templates/per-project-README.template.md`. List every per-project plan, the project's architecture, surface (web / mobile / both), high-priority secret count, current progress (count of rotated vs total — read each plan's checkboxes), and whether it's "hard mode" (mobile binaries with their multi-week rollout). Add a one-paragraph callout for any mobile project explaining the EAS / native binary inlining gotcha.

---

## Prompt 5 — Per-secret rotation, the loop (Phases 1…N)

For each `rotate-now` item, in dependency order:

> Walk me through rotating `<VAR_NAME>` for `<project-slug>`.
>
> 1. Confirm what the value is used for (read the codebase if needed).
> 2. Tell me where to generate the new value at the provider — a deep link if possible.
> 3. After I tell you I have the new value (I'll paste it into a temp file or hand it over via env var, never into chat for true secrets), update Vercel: remove the old env var entry and create a new one with the same name, the new value, marked **Sensitive**, scoped to whichever environments (production/preview/development) the old one was scoped to. Use `decrypt=false` to read the existing entry's metadata so you don't break the scope.
> 4. Trigger a redeploy (`deploy_to_vercel` MCP, or it will happen automatically on env-var save).
> 5. Verify: tell me what to smoke-test in the running app to confirm the new value is live.
> 6. Once I confirm verification passed, tell me to revoke the old value at the provider. Do not do this before verification — that closes off the rollback window.
> 7. Tick the checkbox in `<repo>/SECURITY-ROTATION.md` and `per-project-plans/<project-slug>.md`.
> 8. Move on to the next secret in the round.

The agent should never ask you to paste a value labelled `_SECRET`, `_PRIVATE_KEY`, `SERVICE_ROLE`, `DATABASE_URL`, or `_PASSWORD` into chat. If it does, push back; have it suggest the env-var or temp-file handover pattern instead.

**Mobile projects:** the agent will route this loop through the EAS variant from `templates/SECURITY-ROTATION-mobile.template.md`, which has additional steps for `eas env:update` + `eas build` + `eas submit` and explicit instructions to keep the old key alive for 14 days.

---

## Prompt 6 — Codebase + downstream sweep (Phase N+1)

When all projects are rotated:

> Phase N+1 of `playbook/STRATEGY.md` — codebase + downstream sweep. For every repo under `~/Projects/` that's connected to one of my Vercel projects:
>
> 1. `rg -n 'process\.env\.\w+\s*\|\|\s*["'\'']'` — flag any hardcoded env-var fallbacks.
> 2. `git log -p -S 'sk-' -S 'sbp_' -S 'shpat_' -S 're_' -S 'phc_' -S 'whsec_'` for any obvious secret prefixes ever committed (rotated or not).
> 3. `rg -n` the names of every var I just rotated to see if any leaked into committed `.env*` files or example files.
> 4. For each provider whose key I rotated, find (via doc-search) where its API usage / auth log lives. Tell me the URL to check the 30 days before rotation for unfamiliar activity.
>
> Compile findings into `forensics-YYYY-MM-DD/SWEEP-FINDINGS.md`. Do not commit any secrets you find — just point at file:line.

---

## Tips for working with the agent

- **Show, don't tell, your repo conventions.** If you have an `AGENTS.md` or `CLAUDE.md` in the repo, the agent will pick it up. Add per-repo specifics (e.g. "this app is deployed to `apps/next` not the repo root") so plans land in the right place.
- **Resist scope creep.** The agent will offer to "also fix" miscategorised env-var prefixes, simplify your `.env` loading code, etc. Decline during incident response — every change adds risk. Add to a follow-up backlog.
- **Always verify destructive actions.** The MCP can write env vars and trigger deploys. Prompts 1–4 and 6 are read-only by design — they only enumerate, classify, and write planning markdown. Prompt 5 is the only one that mutates Vercel state, and it does so per-secret with a confirmation step before each write. If the agent ever proposes to write env vars during Prompts 1–4 or 6, that's wrong — push back.
- **Re-run Phase 0 after the incident is closed.** The forensics dir becomes a baseline; future incidents diff against it.
