# Vercel Secret-Rotation Playbook

A reusable toolkit for responding to a Vercel-style env-var disclosure incident — the kind where you have to assume every non-`Sensitive` env var across every project is potentially exposed, and you need to rotate, audit, and harden in a hurry without missing anything.

Battle-tested on a 9-project / 91-env-var team during the [Vercel April 2026 security incident](https://vercel.com/kb/bulletin/vercel-april-2026-security-incident). Designed to be forked, parameterised, and run by any dev on any Vercel team.

---

## What's in here

```
playbook/
├── README.md                     ← you are here
├── STRATEGY.md                   ← the mental model (read this first)
├── CATEGORIZATION.md             ← how to triage each env var (rotate-now / rotate / safe / low)
├── MCP-SETUP.md                  ← what to install before starting (one MCP)
├── AGENT-PROMPTS.md              ← copy-paste prompts that drive the whole triage
├── _gitignore.example            ← rename to `.gitignore` at your triage repo root
└── templates/
    ├── ROTATION-PLAN.template.md             ← top-level, multi-project, phased plan
    ├── PHASE-0-FINDINGS.template.md          ← write-up for the forensic snapshot
    ├── per-project-README.template.md        ← index for the per-project plans
    ├── SECURITY-ROTATION-web.template.md     ← drop-in plan for a Next.js / SSR repo
    └── SECURITY-ROTATION-mobile.template.md  ← drop-in plan for an Expo / EAS / native repo
```

This playbook is **agent-driven**. There are no scripts to run. You set up a small set of MCP servers, then paste prompts from [`AGENT-PROMPTS.md`](AGENT-PROMPTS.md) into Cursor (or any MCP-aware editor) and the agent does the inventory, classification, and per-project plan generation against your own Vercel team. You stay in the loop for every actual rotation.

---

## How it works at a glance

Six prompts, in order. Color tells you who's driving each step:

- 🟦 **Agent step** — the AI does it via Vercel MCP / API.
- 🟨 **Human step** — you do it (review, rotate, verify).
- ⬜ **Artifact** — file the agent drops into your triage repo.
- 🟩 **Start / end** — entry and exit of the playbook.

```mermaid
flowchart TD
    %% Start
    Setup(["Install Vercel MCP<br/>vercel login"]):::endpoint

    %% Agent prompts
    P1["<b>Prompt 1 · Phase 0 forensics</b><br/>list teams/projects via MCP<br/>pull env vars, members, tokens,<br/>integrations, webhooks, domains via API<br/>scan last 30d of deploys"]:::agent
    P2["<b>Prompt 2 · Categorise + master plan</b><br/>classify every var by severity<br/>(safe / rotate-now / rotate / low)<br/>build dependency-ordered phases<br/>generate provider [rotate] + [Vercel env] links"]:::agent
    P3["<b>Prompt 3 · Per-project plans</b><br/>read each repo to detect architecture<br/>pick web or mobile template<br/>fill vars, rounds, verification + rollback"]:::agent
    P4["<b>Prompt 4 · Per-project index</b><br/>roll up all per-project plans<br/>highlight mobile rollout windows"]:::agent
    P5["<b>Prompt 5 · Per-secret rotation loop</b><br/>iterate every rotate-now secret<br/>in strict dependency order<br/>(DB → HMAC → APIs → integrations → OAuth → public)"]:::agent
    P6["<b>Prompt 6 · Codebase + downstream sweep</b><br/>rg + git log across every connected repo<br/>flag hardcoded fallbacks &amp; committed secrets<br/>list provider usage-log URLs to audit"]:::agent

    %% Human gates
    H1["<b>Human gate</b><br/>read PHASE-0-FINDINGS.md<br/>enable MFA on every account<br/>audit Vercel dashboard activity log<br/>check identity provider for IOC OAuth app"]:::human
    H2["<b>Human gate</b><br/>sanity-check severities<br/>+ dependency order<br/>before any rotation begins"]:::human
    H5["<b>Human in the loop</b> (per secret)<br/>rotate at provider →<br/>agent updates Vercel as Sensitive + redeploys →<br/>smoke-test in running app →<br/>revoke old key at provider"]:::human

    %% Artifacts
    F1[("forensics-YYYY-MM-DD/<br/>env-snapshot/, members.json, tokens.json,<br/>integrations.json, webhooks.json, domains.json,<br/>PHASE-0-FINDINGS.md")]:::artifact
    F2[("ROTATION-PLAN.md<br/>at triage repo root")]:::artifact
    F3[("SECURITY-ROTATION.md in each repo<br/>+ mirror under per-project-plans/")]:::artifact
    F4[("per-project-plans/README.md")]:::artifact
    F6[("forensics-YYYY-MM-DD/<br/>SWEEP-FINDINGS.md")]:::artifact

    %% End
    Done(["Incident closed<br/>audit trail intact"]):::endpoint

    %% Flow
    Setup --> P1 --> F1 --> H1 --> P2 --> F2 --> H2 --> P3 --> F3 --> P4 --> F4 --> P5 --> H5
    H5 -->|next secret| P5
    H5 -->|all secrets done| P6 --> F6 --> Done

    classDef agent fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    classDef human fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef artifact fill:#f1f5f9,stroke:#475569,color:#0f172a
    classDef endpoint fill:#dcfce7,stroke:#15803d,color:#14532d
```

A few things to notice:

- **Two human gates before any rotation.** Phase 0 findings (Prompt 1) and the master plan (Prompt 2) both stop for human review. The agent never starts changing values until you've signed off on what to change and in what order.
- **The rotation loop is the only place the agent writes anything.** Prompts 1–4 and 6 are read-only; Prompt 5 is the one that updates Vercel env vars, and only after you've handed the new value over and verified it works in the running app.
- **Artifacts accumulate in your triage repo.** By the end you have a forensics snapshot, a master plan, per-project plans, a per-project index, and a sweep-findings doc — a complete audit trail without anything secret committed (the `.gitignore` excludes all the populated artifacts).

---

## Who this is for

- A solo dev or small team using Vercel for one or many projects.
- You just got a Vercel security bulletin (or any "your platform was compromised" email) and need a structured response, not a panic.
- You want to share a credible plan with collaborators / stakeholders inside an hour.

If you're on Vercel Enterprise with SOC 2-grade incident response already, this is too lightweight. For everyone else it's a strong starting point.

---

## How to use this

### 1. Fork or copy this `playbook/` directory into a new repo

Create a new private repo for your triage work — something like `~/Projects/<your-org>-rotation-triage/` — then drop `playbook/` into the root. **You also need a `.gitignore` that hides everything the playbook will generate** (forensics snapshots, populated rotation plans, per-project plans). The playbook ships one for you:

```sh
mkdir -p ~/Projects/<your-org>-rotation-triage
cd ~/Projects/<your-org>-rotation-triage
git init
cp -r /path/to/playbook .
cp playbook/_gitignore.example .gitignore   # ← important: rename the leading underscore
```

That's it. The `.gitignore` excludes `forensics-*/`, `/ROTATION-PLAN.md`, `/per-project-plans/`, `.env*`, `.vercel/`, and the usual editor / OS / log noise — so you can safely push the `playbook/` directory itself if you want to share your fork, while every artifact from your own triage stays local.

If you'd rather just clone this whole repo as a starter, that works too — `playbook/` and `.gitignore` are both already in place.

### 2. Read [`STRATEGY.md`](STRATEGY.md) (~15 min)

Explains the mental model:

- Why **`Sensitive` vs `Encrypted` vs `Plain`** is the only Vercel distinction that matters in this incident class.
- Why you rotate in **dependency order** (database → internal webhook secrets → third-party APIs → OAuth apps → public/follow-ups).
- Why **mobile/native projects** require a separate rollout window.
- The **Phase 0 → Phase N+1** sequence and what each phase produces.

Then skim [`CATEGORIZATION.md`](CATEGORIZATION.md) for the severity rubric.

### 3. Set up MCPs — [`MCP-SETUP.md`](MCP-SETUP.md)

Install the [Vercel MCP](https://vercel.com/docs/mcp/vercel-mcp) and run `vercel login` once if you haven't already. That's it — no provider MCPs needed. Full instructions in [`MCP-SETUP.md`](MCP-SETUP.md).

### 4. Drive the triage from [`AGENT-PROMPTS.md`](AGENT-PROMPTS.md)

Open a chat in Cursor (or any MCP-aware editor) and paste prompts in order:

| Prompt | Phase | What it produces |
|---|---|---|
| 1. Phase 0 forensics | 0 | `forensics-YYYY-MM-DD/` with env snapshot, members, tokens, integrations, deploys, and a starter `PHASE-0-FINDINGS.md` |
| 2. Categorisation + master plan | 0.5 | `ROTATION-PLAN.md` at the repo root, severity-classified, with deep links to every provider rotation page |
| 3. Per-project plans | 0.5 | `SECURITY-ROTATION.md` dropped into each consuming repo + mirrored under `per-project-plans/` |
| 4. Per-project plan index | 0.5 | `per-project-plans/README.md` |
| 5. Per-secret rotation loop | 1…N | One pass per `rotate-now` secret, in dependency order, with verification + rollback gates |
| 6. Codebase + downstream sweep | N+1 | `forensics-YYYY-MM-DD/SWEEP-FINDINGS.md` |

After each prompt: read what the agent produced before moving on. The whole point is human-in-the-loop — the agent does the busywork, you keep judgement.

---

## Why an agent-driven playbook and not a script?

Because **the rotation itself can't be safely automated**. Every secret has its own:

- Provider login flow — no universal API across providers; some only let you rotate from a logged-in dashboard.
- Verification step (does the new value actually work? if not, you've broken prod and revoked the only way back).
- Coordination requirement (rotating an OAuth client secret while a user is mid-install? bad).
- Side effects (rotating Supabase JWT secret invalidates every active user session).

What *can* be templated is **everything around the rotation** — the inventory, the categorisation, the dependency ordering, the audit trail, the verification checklists, the rollback plan. The agent runs that scaffolding through MCP tools and direct API calls; you supply the judgement and the actual rotation clicks.

Compared to a fixed script, the agent approach also adapts to your stack: Next.js vs Tamagui/Expo vs Vite, single project vs monorepo vs multi-team. You don't have to fork a script per shape; you just point the agent at your repos.

---

## What this playbook is *not*

- **Not a replacement for the Vercel KB bulletin.** Always read the official guidance for the incident you're responding to. This playbook is a structural overlay on top of it.
- **Not a substitute for a real IR process** if you handle PII, payment data, or anything subject to compliance disclosure. Use this to move fast in the first hour, then loop in your security team / counsel.
- **Not a way to avoid downtime risk.** Rotating production secrets always has risk. The playbook minimises it via dependency ordering, dual-key windows, and verification gates — but it doesn't eliminate it.

---

## Credits & origin

Built in real time during a Vercel incident response by a single dev with Cursor + Claude + the Vercel MCP. The artifacts that lived in the original repo (a populated `ROTATION-PLAN.md`, a `forensics-YYYY-MM-DD/` snapshot, per-project plans, and a live progress canvas) are gitignored — only the generalised `playbook/` is committed. If you fork this, your own equivalents will get gitignored automatically.
