<!--
  Per-project security rotation plan for an Expo / React Native / EAS project,
  with or without a sibling Next.js web target. Drop into the repo root as
  SECURITY-ROTATION.md and let the agent fill in the {{...}} placeholders.

  The point of this template (vs the -web one) is to make the binary-rollout
  problem explicit: any value with EXPO_PUBLIC_* (or wired into native config
  via a config plugin) is inlined into the iOS/Android binary at build time.
  Rotating it requires a new build + submission + ~14 days adoption tail.
-->

# Security rotation — `{{PROJECT_SLUG}}`

> Tracks the {{INCIDENT_NAME}} response for this project.

**Architecture:** {{Tamagui yarn-monorepo / bare RN / Expo + Next}} with these targets:

| Target | Where it lives | Where env vars come from | Update mechanism |
|---|---|---|---|
| **`apps/next`** (web) | Vercel ({{primary domain}}, {{additional domains}}) | Vercel project env | `git push` → Vercel rebuild → live in seconds |
| **`apps/expo`** (iOS/Android) | EAS Build → App Store + Play Store | EAS environment + `eas.json` build profiles | `eas build` → `eas submit` → store review (~1–3 days for Apple, hours for Google) → users must update |
| **`apps/storybook`** or similar | local-only | n/a | n/a |

This split is what makes rotation hard: **`EXPO_PUBLIC_*` values are inlined into the iOS/Android binary at EAS build time**, so the old value remains valid in every binary already shipped to a user's device, even after you rotate at the provider.

---

## How env vars are consumed

| Var | Surface | Inlined into binary? | Rotation path |
|---|---|---|---|
| `EXPO_PUBLIC_{{KEY}}` | iOS + Android | **YES** (via `EXPO_PUBLIC_*` inlining) | Provider rotate → EAS build → submit → review → user update |
| `NEXT_PUBLIC_{{KEY}}` | Web bundle | YES (Next.js inlining) | Vercel redeploy → live on next page load |
| `NODE_ENV` | Both | build-time flag | n/a |
| Sensitive server-side vars | Server-side (Next API routes) | NO | already **Sensitive** in Vercel — safe |

---

## Round 0 — Binary triage (mobile only, do this first)

Before touching anything, classify every env var on this project into one of three buckets:

| Bucket | What | Where the rotation lands |
|---|---|---|
| **Web-only** (server-side or `NEXT_PUBLIC_*`) | Used by `apps/next` only | Vercel rotation only — fast path below |
| **Inlined into native binary** (`EXPO_PUBLIC_*`, anything wired into native config via an Expo config plugin like Branch, push providers, etc.) | Used by `apps/expo` | Slow path: provider rotate + EAS build + submit + 14-day adoption tail |
| **Both** | Same value used by both surfaces | Slow path (binary timing dominates) |

If you're not sure which bucket a var belongs to, `rg` for it across the repo and look at the call site. The slow-path bucket is what determines your overall rotation timeline — plan around it.

---

## Vars that actually need rotating

| Var | Severity | Bucket | Why |
|---|---|---|---|
| `{{VAR_NAME}}` | {{rotate-now / rotate}} | {{web-only / inlined / both}} | {{why}} |

Everything else on this project is either **Sensitive** (and per Vercel safe) or a public-by-design SDK key (PostHog public, RevenueCat public, Supabase anon, etc.).

### Open questions

<!-- Common case: an `EXPO_PUBLIC_*_API_KEY` that smells like a server credential
     mis-prefixed with EXPO_PUBLIC_*. The agent should flag these in the
     classification step and surface them here. -->

`{{VAR}}` is prefixed `EXPO_PUBLIC_*` (so it's inlined into the client binary) but its name suggests a server-side credential ({{provider}} API key). One of three things is true:

1. **It's actually used server-side** but mis-prefixed → safe to rotate Vercel-only, no app rebuild needed. **Move it out of `EXPO_PUBLIC_*`** while you're rotating to fix the bug.
2. **It's a client-side public registration key** mislabeled — public by design, low risk, but rotating still requires a new app build.
3. **It's a real server credential genuinely shipped to clients** — that's a leak from before this incident. Rotate now, stop shipping it to clients, gate access behind a server endpoint.

**Action:** `rg {{VAR}}` in this repo and look at the call site. Resolve which case applies before continuing.

---

## Rotation procedure

### Web (`apps/next`) — fast path

For any rotation that touches a `NEXT_PUBLIC_*` or server-side var (or for the safe Sensitive vars if you choose to cycle them):

1. Rotate at provider, copy new value.
2. Update at https://vercel.com/{{TEAM_SLUG}}/{{PROJECT_SLUG}}/settings/environment-variables. Mark **Sensitive** going forward.
3. Vercel auto-redeploys. Smoke test the web target.

**Time-to-live for old value: seconds** once the deploy finishes.

### Mobile (`apps/expo`) — slow path

For any `EXPO_PUBLIC_*` value (or anything wired into native config via an Expo config plugin):

1. **Generate new value at provider, but DO NOT REVOKE OLD YET.** Most providers support multiple active keys; you need both alive during the rollover window.
2. **Update Vercel** (so any web/server code that also uses the value picks up the new one immediately).
3. **Update EAS environment** for `production` profile:
   ```sh
   cd apps/expo
   eas env:create --environment production --name {{VAR_NAME}} --value "<new value>" --visibility plaintext --force
   ```
   (or `eas env:update`; see https://docs.expo.dev/eas/environment-variables/)
4. **Bump the app version** in `apps/expo/app.json` (`expo.version` and `expo.ios.buildNumber` / `expo.android.versionCode`). The store will reject duplicates.
5. **Build:**
   ```sh
   eas build --profile production --platform all --non-interactive
   ```
6. **Submit:**
   ```sh
   eas submit --profile production --platform all --latest
   ```
7. **Wait for review.** Apple ~24–48h; Google usually <12h. Track at:
   - App Store Connect: https://appstoreconnect.apple.com
   - Play Console: https://play.google.com/console
8. **After release, do not revoke the old key for at least 14 days** — that's typical adoption cadence. Watch active users on the old build via Sentry release health or PostHog release dimension.
9. **When old-build active sessions are <1% (or you accept the breakage), revoke the old key at the provider.**
10. Tick the checkbox below.

**Time-to-live for old value: weeks.** This is the unavoidable cost of having a client-embedded secret.

### Why OTA (Expo Updates) doesn't shortcut this

`EXPO_PUBLIC_*` env vars are inlined by Metro at **bundle time**, but they are also stamped into the **native config** at EAS build time (Branch in particular wires its key into native iOS/Android config files via the Branch config plugin). An OTA `eas update` only ships new JS — it does not regenerate native config. So OTA can update some EXPO_PUBLIC values that are JS-only, but **not** anything wired into a config plugin. Treat all `EXPO_PUBLIC_*` rotations as requiring a new binary unless you've explicitly verified the value is JS-only.

---

## Per-secret checklist

### High priority

- [ ] **`{{VAR_NAME}}`** — {{provider}} rotation procedure above.
  - Provider link: [{{provider}}]({{URL}})
  - Vercel: https://vercel.com/{{TEAM_SLUG}}/{{PROJECT_SLUG}}/settings/environment-variables
  - EAS: `eas env:update` against the `production` environment.
  - Mobile rollout window: 14 days minimum before revoking old key.

### Medium priority

- [ ] **`{{VAR_NAME}}`** — full mobile rotation procedure above.

### Optional (already Sensitive — safe per Vercel, rotate only as defense in depth)

- [ ] {{Sensitive var}} — [rotate]({{URL}}), update Vercel, no app rebuild needed (used at build/server time only).

### No action

- All `*_POSTHOG_*`, `*_SUPABASE_ANON_KEY`, `*_SUPABASE_URL`, `*_REVENUECAT_*`, `*_URL`, `NODE_ENV` — public by design or non-secret config. Leave them.

---

## Rollback

If the new key breaks production:

- **Web:** instant — re-add the old value at https://vercel.com/{{TEAM_SLUG}}/{{PROJECT_SLUG}}/settings/environment-variables and redeploy. ~2 minutes.
- **Mobile:** you cannot roll back a published app build to users instantly. Mitigations: (a) push a JS-only OTA via `eas update` if the breakage is in JS, (b) keep the old provider key alive — that's exactly why we wait 14 days before revoking it.

---

## Verification

- **Web:** load the production domain, check Network tab for the new value being used (SDK init log, etc.).
- **Mobile:** install the new TestFlight build before public release, exercise the affected SDKs, check provider dashboards for traffic against the new key.
- **Provider audits to run after rotation completes:**
  - {{Provider}} dashboard → confirm new key has events.
  - Sentry → Releases → check no spike in errors after the new build is live.
  - PostHog → release dimension showing both old + new versions during transition.
