<!--
  Phase 0 findings doc. The agent populates this after Prompt 1 in
  AGENT-PROMPTS.md. Save as forensics-YYYY-MM-DD/PHASE-0-FINDINGS.md
  alongside the raw API responses.
-->

# Phase 0 — Audit findings

**Run:** {{YYYY-MM-DD}} · **Team:** `{{TEAM_SLUG}}` (`{{TEAM_ID}}`) · **Account:** {{owner_email}}

All raw API responses live alongside this file in `forensics-{{YYYY-MM-DD}}/`.

---

## Summary

| Check | Result | Action |
|---|---|---|
| Env-var snapshot | {{N}} projects captured | done — `env-snapshot/` |
| Team members | {{N}} member(s); {{count_no_mfa}} without MFA | {{action}} |
| Vercel access tokens | {{N}} total, {{stale}} stale (>90d unused) | {{action}} |
| 3rd-party integrations | {{N}} connected; {{env_write_count}} with env-var write access | {{action}} |
| Outgoing webhooks | {{N}} | {{clean_or_review}} |
| Domains | {{N}} | {{clean_or_review}} |
| Recent deploys (30d) | {{N}} across {{M}} active projects | {{clean_or_anomalies}} |
| Team audit log | {{available_or_404}} | {{action}} |
| Identity-provider IOC check | not accessible from here | **check manually** |

{{one-paragraph headline takeaway}}

---

## Finding 1 — {{title}}  ({{HIGH | MEDIUM | LOW}})

{{evidence — paste relevant JSON snippet or table}}

**Why it matters:** {{plain-language explanation}}

**Action:** {{single concrete step}}

---

## Finding 2 — {{title}}

{{...}}

---

<!-- Repeat findings 3..N. Common findings to expect:
       - MFA off on at least one account
       - Stale access tokens (>90d unused)
       - Integrations with read-write:project-env-vars scope
       - Audit-log API not accessible (sub-Pro plan)
       - Recent deploys all clean (or flagged)
       - Domains and webhooks clean (or flagged)
-->

---

## Updated Phase 0 checklist

- [{{x_or_blank}}] Env-var snapshot saved to `forensics-{{YYYY-MM-DD}}/env-snapshot/`
- [{{x_or_blank}}] Team-member enumeration
- [{{x_or_blank}}] Token enumeration
- [{{x_or_blank}}] Integration enumeration
- [{{x_or_blank}}] Domain enumeration
- [{{x_or_blank}}] Webhook enumeration
- [{{x_or_blank}}] Recent-deploy scan
- [ ] **Enable MFA** at https://vercel.com/account/security
- [ ] **Revoke {{stale}} stale tokens** at https://vercel.com/account/tokens
- [ ] **Revoke + reissue Vercel CLI token** (do last, after Phase N+1 / codebase sweep)
- [ ] **Review the {{N}} integrations**, remove unused
- [ ] **Check Vercel dashboard activity log manually** (last 30 days, all projects + team)
- [ ] **Check identity provider** for IOC `{{IOC_INDICATOR}}` and revoke

When all manual items are done, you're cleared to continue with Phase 0.5 (categorisation + plan generation — Prompt 2 in `AGENT-PROMPTS.md`). Actual rotation execution (Phase 1…N) only begins after the master plan and per-project plans are reviewed and signed off.
