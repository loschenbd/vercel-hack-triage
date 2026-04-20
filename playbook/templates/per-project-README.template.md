<!--
  Index for per-project rotation plans. Save as per-project-plans/README.md.
  The agent populates this after generating individual project plans.
-->

# Per-project rotation plans

One drop-in `SECURITY-ROTATION.md` per project. Copy the relevant file into the corresponding repo root so every project has its rotation context tracked alongside the code.

| File | Project | Architecture | Surface | High-priority secrets | Progress | Hard-mode? |
|---|---|---|---|---|---|---|
| [`{{project-slug}}.md`]({{project-slug}}.md) | `{{project-slug}}` | {{Next.js / Tamagui+Expo / Vite / etc.}} | {{web / mobile / both}} | {{N}} | {{done}} / {{total}} | {{no / **YES** with reason}} |

`{{any-projects-with-no-vars}}` have no env vars to rotate.

## Status — {{YYYY-MM-DD}}

{{One paragraph: which project is being worked on, which Rounds are complete, any blockers, whether the highest-blast-radius project is done.}}

- ✅ **Round 1 — Database & storage** ({{n}}/{{n}}): {{vars listed}}
- ✅ **Round 3 — Third-party API keys** ({{n}}/{{n}}): {{vars listed}}
- ⏳ Remaining: {{which rounds}}, {{count}} secrets.

All other projects: {{not started / in progress / done}}.

## The mobile/native gotcha

If any project in the table above is marked **hard mode**, it's because some of its env vars (`EXPO_PUBLIC_*`, native config plugin values, etc.) are **inlined into iOS/Android binaries at EAS build time**, not read at runtime. That means:

1. Rotating the value at the provider doesn't help — old binaries still hold the old key.
2. You must run `eas build` + `eas submit` to ship a new binary.
3. App Store review adds 1–3 days; Play Store usually <12h.
4. Even after release, **users on old binaries keep using the old key** until they update — typically a 7–14 day adoption tail.
5. You therefore **cannot revoke the old key for ~14 days** without breaking those users.

OTA updates (`eas update`) usually don't shortcut this because keys wired into native config via Expo config plugins (Branch, push providers, etc.) are baked at build time, not bundle time.

This is why the per-project mobile plan has a separate, longer rotation procedure with explicit dual-key windows.

Every other project here propagates rotations in <5 minutes (web-only, Vercel auto-redeploys).
