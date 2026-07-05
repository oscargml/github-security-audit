# 🔐 github-security-audit

A Claude skill that runs a **structured security & compliance audit** of any
GitHub profile — surfacing exposed secrets, backend vulnerabilities, and
legal/privacy gaps with real severity levels and a prioritized fix list.

Built for the people who ship fastest and review least: solo founders and small
teams with a pile of repos and a launch deadline.

---

## The problem

You have 10, 30, 50 repos. Some are static tools, some have a real backend, some
take payments. You loaded AdSense and analytics on most of them. You're about to
put your name on a "SaaS" and you have no idea whether:

- a live API key is sitting in public source right now,
- a webhook or auth route is trivially forgeable,
- your ad-monetized sites are GDPR/CCPA-exposed,
- your "we don't store anything" claim is contradicted by a tracking tag.

A generic secret scanner answers *one* of those. This skill answers all four,
the way a security reviewer would — by understanding what each app actually is.

## What it checks

| Category | Examples |
|----------|----------|
| **Exposed secrets** | `sk-ant-`, `sk_live_`, `AIza`, `ghp_`, `AKIA`, committed `.env`, keys in client-side JS |
| **Backend vulnerabilities** | Missing webhook/HMAC signature checks, CORS reflection, missing auth rate-limiting, `postMessage('*')`, disabled TLS verification, raw error leakage |
| **Privacy & compliance** | Missing privacy policy / ToS, no cookie consent under GDPR/CCPA, missing financial/legal disclaimers, COPPA, false privacy claims |
| **CI/CD supply chain** | `pull_request_target` misuse, unpinned third-party actions, secrets on fork-triggered events |

Severity is **calibrated by context**, not keyword-matched: a static HTML tool
with no data collection isn't flagged for a missing privacy policy, but a tool
with user accounts + payments and no ToS is flagged **High**.

## Benchmarked

Tested against baseline (no skill) on representative audit scenarios:

| | With skill | Baseline |
|--|:-:|:-:|
| Findings correctly identified & severity-calibrated | **100%** | 82% |

Open [`benchmark.html`](benchmark.html) in a browser for the full side-by-side.

## See it in action

[**CASE-STUDY.md**](CASE-STUDY.md) — a real, anonymized audit of a 40-repo indie
SaaS portfolio. Zero live secrets exposed (the good news), but a forgeable
WhatsApp webhook, an ad-tracking consent gap, and a privacy claim contradicted by
an analytics tag (the findings that matter).

## Install & use

This is a [Claude Code](https://claude.com/claude-code) skill. Install it any of
three ways:

**A. As a plugin (one command, recommended)** — in Claude Code:

```
/plugin marketplace add oscargml/github-security-audit
/plugin install github-security-audit@oscargml-security
```

**B. Drop-in skill** — clone this repo into your skills directory as
`~/.claude/skills/github-security-audit/` (it has `SKILL.md` at the root).

**C. Packaged file** — download
[`github-security-audit.skill`](github-security-audit.skill) and install it.

Then, in Claude, just ask:

   > "Audit my GitHub profile for security and compliance — I'm oscargml"
   > "Check my repos for exposed keys"
   > "Do my sites have the privacy policies they need?"

The skill discovers your repos, classifies each by risk, scans source and live
sites, and returns a report with an exposed-secrets section, a vulnerability
table, a per-repo compliance matrix, and a prioritized action list.

## Want it done for you?

The skill is free. If you'd rather hand it off — a fixed-price audit with a
written report, remediation PRs, and a "no live secrets exposed" attestation you
can show partners — see [**SERVICE.md**](SERVICE.md).

## License

MIT — use it, fork it, run it on your own repos. See [LICENSE](LICENSE).
