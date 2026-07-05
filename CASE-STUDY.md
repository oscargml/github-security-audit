# Case Study — Auditing a 40-Repo Indie SaaS Portfolio

> A real audit run with the `github-security-audit` skill, anonymized. The subject
> is a solo founder shipping a large portfolio of small monetized web apps —
> calculators, document generators, and a handful of full-stack tools — across
> ~40 public and private repositories. Findings and identifying details are
> generalized; severities and patterns are exactly as reported.

## Why this profile is a good test

It mirrors the hardest real-world case for a security review:

- **Volume** — 40+ repos, far more than anyone reviews by hand before a launch.
- **Mixed stacks** — static HTML tools, client-side TypeScript apps, and a few
  Next.js + Prisma backends with payments and third-party webhooks.
- **Monetized** — most sites run Google AdSense and GA4, which pulls in
  GDPR/CCPA obligations the founder never explicitly signed up for.
- **Regulated verticals** — debt, tax, mortgage, telecom-complaint, and medical-
  billing tools, where a missing disclaimer is a compliance issue, not a nitpick.

## Sampling strategy (stated up front)

Auditing 40 repos to equal depth is wasteful. The skill classifies each repo by
risk profile first, then spends effort where exposure is highest:

| Tier | Repos | Depth |
|------|-------|-------|
| Full-stack (backend, DB, payments, webhooks) | 3 | Deep source review |
| Client-side TS apps calling external APIs | ~15 | Key-exposure + XSS scan |
| Static HTML tools (monetized) | ~18 | Secret scan + compliance review |
| Private repos | 7 | Metadata + surface only (no source access) |

Every public repo was scanned for exposed secrets; deep source review was
reserved for the backend tier.

## Results at a glance

| Severity | Count | Example |
|----------|:-:|---------|
| Critical | 0 | No live secrets exposed in public source |
| High | 2 | Forgeable third-party webhook; ad tracking with no consent gate |
| Medium | 3 | Hardcoded webhook fallback token; missing financial disclaimers; false "nothing is stored" claim beside active analytics |
| Low | 2 | Children's-education app COPPA posture; build artifacts committed |

### The good news first

A full secret scan across every public repo — `sk-ant-`, `sk_live_`, `AIza`,
`ghp_`, `AKIA`, and private-key headers — returned **zero hits**. No live API
keys, no committed `.env` files with real values. For a 40-repo solo operation
shipping fast, that's a strong baseline and worth stating plainly rather than
burying under the problems.

### High — Forgeable webhook on a Next.js integration

A full-stack tool (Next.js + Prisma/Postgres + a WhatsApp Business integration)
exposed a webhook route that processed inbound messages — writing to the database
and triggering outbound messages — **without validating the provider's
`X-Hub-Signature-256` HMAC signature**. The handler read `request.json()` and
acted on the payload directly.

**Impact:** anyone who knows the URL can POST a crafted `whatsapp_business_account`
payload and drive the bot's logic, create session rows, and trigger outbound
messaging on the owner's account — no authentication required.

**Fix:** compute an HMAC-SHA256 of the raw request body with the app secret and
compare against the `X-Hub-Signature-256` header before parsing or acting on the
body. Reject on mismatch.

### Medium — Hardcoded webhook verify-token fallback in public source

The same route defined its subscription verify token as
`process.env.WHATSAPP_WEBHOOK_VERIFY_TOKEN || '<hardcoded-fallback>'`. The
fallback string is committed to a **public** repo. If the environment variable is
ever unset in production, the subscription challenge is verifiable by anyone
reading the source.

**Fix:** remove the fallback; fail closed if the env var is missing.

### High — Ad tracking with no consent gate (GDPR/CCPA)

Across the monetized static tools, Google AdSense and GA4 loaded on page view,
but a cookie-consent / Consent Mode gate was only wired on a root redirect page —
not on the content pages users actually land on. For EEA/UK visitors, serving
ads and analytics before consent is a direct GDPR exposure and blocks AdSense's
own certified-CMP requirement.

**Fix:** load a Consent Mode v2 banner (denied-by-default) site-wide, or publish
Google's certified "Privacy & messaging" CMP; gate analytics/ads on consent.

### Medium — "Nothing is stored" beside active analytics

A privacy-first tool advertised that "nothing you enter is stored or transmitted"
while the same pages loaded Google Analytics. Even when the *tool* is genuinely
client-side, an active analytics tag makes the blanket claim inaccurate — an
FTC/consumer-protection liability, not just wording.

**Fix:** scope the claim ("the calculator runs entirely in your browser; we use
privacy-respecting analytics for page traffic") and disclose analytics in the
privacy policy.

### Medium — Missing disclaimers on financial/legal tools

Several calculators (debt, mortgage, tax, severance) and a telecom-complaint
generator lacked a plain "informational purposes only, not financial/legal
advice" disclaimer. For user-facing tools in regulated verticals, that's a
Medium compliance gap.

### Low — COPPA posture on a children's-education app

A kids' learning app collected no personal data and had no account system, so it
was already largely COPPA-safe — flagged only to confirm the age-appropriate data
posture and recommend an explicit statement.

## What the owner got

- A prioritized, launch-aware action list: two "fix this week" blockers (the
  forgeable webhook and the consent gate) separated from "within 30 days" items.
- Exact file/pattern references for each finding — no "you might have a problem
  somewhere" hand-waving.
- A defensible baseline to show partners/customers: *no live secrets exposed*,
  with the real risks named and scoped.

## Why a skill, not a scanner

Generic secret scanners would have reported the clean secret scan and stopped.
They would not have caught a webhook missing signature validation, a privacy
*claim* contradicted by an analytics tag, or a missing disclaimer on a mortgage
calculator. Those require understanding what the app *is* and what regulation
applies — which is exactly what this skill encodes.

---

*Run this audit on your own profile: see the [README](README.md). Want it done
for you? See [SERVICE.md](SERVICE.md).*
