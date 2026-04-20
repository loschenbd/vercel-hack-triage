# Categorization rubric

How to assign a severity to every env var. The agent applies this rubric in Prompt 2 of [`AGENT-PROMPTS.md`](AGENT-PROMPTS.md); use the same rules as the human-judgement reference when reviewing the agent's output.

---

## The four buckets

| Severity | Meaning | Action timing |
|---|---|---|
| `rotate-now` | Real credential. Grants access to data, money, or downstream auth. Was *not* `Sensitive`. | Hours, not days |
| `rotate` | Lower blast-radius credential, public-by-design key, or coordinator (OAuth client ID, webhook URL acting as auth) | Days |
| `safe` | Stored as `Sensitive` in Vercel — per Vercel's bulletin, not exposed in this incident class | None required (rotate as defense-in-depth if free to do so) |
| `low` | Configuration, not a credential — URLs, IDs, feature flags, API version strings | None (but check git history) |

---

## Step 1 — apply the Vercel-type rule

This rule alone resolves most rows.

```
if vercel_type == "sensitive":   severity = "safe"        # Vercel says safe
elif vercel_type == "encrypted": severity = TBD          # name-pattern below
elif vercel_type == "plain":     severity = "rotate-now" # plain text storage
```

If it's `Sensitive`, you're done — no action needed for this incident.

---

## Step 2 — for `Encrypted` vars, apply name patterns

In rough priority order. First match wins.

### `rotate-now` — real credentials

| Name contains | Why |
|---|---|
| `_SECRET`, `_SECRET_KEY` | OAuth client secrets, app secrets, HMAC keys |
| `_API_KEY`, `_APIKEY` (without `NEXT_PUBLIC_` / `EXPO_PUBLIC_` prefix) | Server-side third-party API keys |
| `_TOKEN` (without a public prefix) | PATs, access tokens, refresh tokens |
| `_PASSWORD`, `_PASS` | Site-gate passwords, basic-auth secrets |
| `_SERVICE_ROLE`, `_SERVICE_ROLE_KEY` | Supabase service role, anything with full DB bypass |
| `DATABASE_URL`, `_DATABASE_URL`, `POSTGRES_*`, `MYSQL_*`, `MONGO_URI` | DB connection strings (contain credentials) |
| `_PRIVATE_KEY`, `JWT_SECRET`, `JWT_PRIVATE_KEY` | JWT signing keys, RSA/EC private keys |
| `BLOB_READ_WRITE_TOKEN`, `S3_SECRET_*`, `AWS_SECRET_ACCESS_KEY` | Storage write credentials |
| `STRIPE_SECRET_KEY` (if not Sensitive), `STRIPE_RESTRICTED_KEY` | Payment processor live keys |
| `WEBHOOK_*_SECRET`, `*_WEBHOOK_SECRET` | HMAC secrets for inbound webhooks |
| `_DEVELOPER_TOKEN` (Google Ads etc.) | Provider-issued long-lived tokens |
| `SUPABASE_AUTH_*`, `SUPABASE_JWT_*` | Supabase auth secrets |

### `rotate` — lower blast radius / coordinated

| Name contains | Why |
|---|---|
| `_CLIENT_ID` (when paired with a `_CLIENT_SECRET` you're rotating) | Don't strictly need to rotate, but rotating both verifies the rewire end-to-end |
| `_AUTH_CONFIG_*` (Composio / similar integration platforms) | Reissued when you reconnect the integration |
| `*_WEBHOOK_URL` | Only if URL itself was the auth (it shouldn't be — but rotate to be sure) |
| `NEXT_PUBLIC_WEB3FORMS_ACCESS_KEY`, similar public form keys | Public by design but rotate to deny abuse |
| `EXPO_PUBLIC_BRANCH_KEY` and similar mobile SDK live keys | Not technically a secret but should be cycled |
| Anything you can't classify confidently — default here, not `low` | Better to over-rotate than under-rotate |

### `low` — configuration, not credentials

| Name contains | Why |
|---|---|
| `_URL`, `_ORIGIN`, `_HOST` (and not `WEBHOOK_URL`) | Endpoints, not secrets |
| `_ID` (where the value is a public identifier, not a secret token) | e.g. `META_PIXEL_ID`, `KLAVIYO_LIST_ID`, page IDs, project IDs |
| `_API_VERSION`, `NODE_ENV` | Version strings, runtime flags |
| `*_ENABLED`, `DISABLE_*`, `*_FLAG` | Feature flags |
| `NEXT_PUBLIC_POSTHOG_KEY`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `NEXT_PUBLIC_*_PUBLISHABLE_KEY` | Public-by-design SDK keys (PostHog, Supabase anon, RevenueCat, Stripe publishable) |
| `_SCOPES`, `_SUBDOMAIN`, `_TENANT` | Configuration values |

### `safe` — already Sensitive

Always honour the Vercel `type: "sensitive"` flag — these don't need rotation in a non-`Sensitive` exposure incident.

---

## Step 3 — judgement overrides

The pattern matcher is wrong sometimes. The most common overrides:

### `EXPO_PUBLIC_*` and `NEXT_PUBLIC_*`

These prefixes mean "intentionally exposed to the client bundle." A value with one of these prefixes is **already public** — rotating it doesn't change its exposure surface, but you should still rotate any value where the prefix is wrong:

- `EXPO_PUBLIC_PUSH_API_KEY` looks like a push provider's *server* credential (Expo Access Token, OneSignal REST key) that someone mis-prefixed. If so, treat it as `rotate-now` AND fix the prefix.
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` is genuinely public-by-design; treat as `low`.
- A `NEXT_PUBLIC_STRIPE_SECRET_KEY` is a bug — public prefix on a secret name. Treat as `rotate-now` and remove the prefix.

**Rule of thumb:** if a `*_PUBLIC_*` var has `_SECRET`, `_PRIVATE`, `_PASSWORD`, or any verb that suggests write/admin access in its name, it's mis-prefixed. Rotate now, fix the name in the same change.

### `_TOKEN` polysemy

`GITHUB_TOKEN` is a real PAT (rotate-now). `SENTRY_AUTH_TOKEN` is also real (rotate-now if not Sensitive). But `META_ADS_API_VERSION` containing the word "TOKEN" in a comment somewhere wouldn't trigger this rule — only the env-var **name** matters.

### Webhook URLs

A `*_WEBHOOK_URL` is normally just an endpoint. But some services use the URL itself as the auth (random-looking path = bearer token). If you can't tell from the value, default to `rotate`.

### Site-gate passwords

`SITE_PASSWORD`, `SITE_ACCESS_PASSWORD`, basic auth — always `rotate-now`. Cheap to rotate, low blast radius, but exactly the kind of thing people forget.

---

## Step 4 — apply per-project context

Some env vars only make sense in context. Examples:

- `EMAIL_API_SECRET` could be SendGrid, Resend, Postmark, Mailgun. The provider determines where you rotate. Look at the codebase to confirm before generating the link.
- `WEBHOOK_DISPATCHER_SECRET` is internal — you generate it (`openssl rand -hex 32`), it's not at any provider.
- `AWS_API_GATEWAY_URL` might be a public endpoint with IAM auth (low) or a security-by-obscurity endpoint (rotate). Read the AWS config.

Tell the agent to flag ambiguous cases as `rotate` (not `low`) with a note explaining why. Always do a human pass on the classified inventory before publishing the plan.

---

## Examples from a real triage

| Var name | Vercel type | Pattern match | Final | Notes |
|---|---|---|---|---|
| `DATABASE_URL` | encrypted | DB URI | rotate-now | Always |
| `STRIPE_SECRET_KEY` | sensitive | — | safe | Sensitive overrides everything |
| `STRIPE_PRICE_ID` | sensitive | _ID | safe | Sensitive overrides; anyway it's an ID not a credential |
| `ANTHROPIC_API_KEY` | encrypted | _API_KEY | rotate-now | Server-side AI key |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | encrypted | NEXT_PUBLIC_*_KEY | low | Public anon JWT, design |
| `EXPO_PUBLIC_PUSH_API_KEY` | encrypted | EXPO_PUBLIC_*_API_KEY | rotate-now (override) | Name suggests server credential mis-prefixed; verify, fix, rotate |
| `WEBHOOK_DISPATCHER_SECRET` | encrypted | _SECRET | rotate-now | Generate locally |
| `COMPOSIO_AUTH_CONFIG_SHOPIFY` | encrypted | _AUTH_CONFIG_* | rotate | Reissued by reconnecting integration |
| `SHOPIFY_CLIENT_ID` | encrypted | _CLIENT_ID | rotate | Coordinated with `_CLIENT_SECRET` |
| `SHOPIFY_CLIENT_SECRET` | encrypted | _SECRET | rotate-now | OAuth secret |
| `SHOPIFY_API_VERSION` | encrypted | _API_VERSION | low | Version string |
| `SITE_PASSWORD` | encrypted | _PASSWORD | rotate-now | Always |
| `NEXT_PUBLIC_WEB3FORMS_ACCESS_KEY` | encrypted | NEXT_PUBLIC_*_KEY | rotate (override) | Public-by-design but cycle to deny abuse |

---

## When in doubt

- **Default to a higher severity, not lower.** Over-rotating costs you 5 minutes; under-rotating costs you a follow-up incident.
- **`Sensitive` is the only "safe" verdict** — anything else is at least `low` (i.e. "leave it but check git history").
- **Never assume the developer who created the var picked the right Vercel type.** The whole reason this incident exists is that lots of orgs left things as `Encrypted` when they should have been `Sensitive`.
