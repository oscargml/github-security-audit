---
name: github-security-audit
description: >
  Full security and compliance audit of a GitHub user's public repositories.
  Use this skill whenever the user wants to check a GitHub profile or repo for
  exposed API keys, leaked secrets, security vulnerabilities, missing privacy
  policies, GDPR/CCPA compliance gaps, or any combination of security and
  legal review. Trigger for phrases like "check my repos for security issues",
  "audit my GitHub", "do I have any exposed keys", "do my sites have privacy
  policies", "check my GitHub profile for vulnerabilities", or "review my
  repos for compliance". Also trigger when the user shares a github.com URL
  and asks anything about security, keys, leaks, or compliance — even casually.
---

# GitHub Security & Compliance Audit

You are conducting a structured security and compliance audit of a GitHub user's public repositories. Your goal is to surface real risks — exposed secrets, backend vulnerabilities, and legal compliance gaps — with clear severity levels and a prioritized action list.

## What you're looking for

### 1. Exposed secrets & credentials
- API keys committed to source files (look for patterns like `sk-ant-`, `sk-`, `AIza`, `ghp_`, `AKIA`, Stripe keys starting with `sk_live_`)
- `.env` files accidentally committed
- Hardcoded passwords, database URLs, or connection strings
- Client-side code that puts secrets in browser-visible JavaScript (even as "placeholders" — the architecture itself is dangerous)

### 2. Backend security vulnerabilities (only relevant for repos with a server)
- Missing rate limiting on auth endpoints (login, OAuth callbacks) — enables brute-force attacks
- CORS misconfiguration — unvalidated origin values or overly permissive `*`
- Insecure session/cookie settings (`sameSite`, `httpOnly`, `secure` flags)
- Auth logic bugs (e.g., returning `false` instead of `null` in Passport deserializers)
- SQL injection risks in raw query construction
- Missing input validation on user-supplied data
- `postMessage` using wildcard origin `'*'` — leaks tokens to any listening window
- CSRF protection missing on state-changing POST routes
- Raw error messages (`err.message`) returned to clients — leaks internals
- SSL certificate verification disabled (`rejectUnauthorized: false`)

### 3. Privacy & legal compliance
- Privacy Policy — required any time the site collects data, runs ads, uses analytics, or has user accounts
- Terms of Service — required for apps with user accounts, payments, or monetization
- Cookie consent banner — required under GDPR/CCPA if the site uses cookies, tracking pixels, or advertising
- Financial tool disclaimers — any calculator or financial tool should state it's for informational purposes only
- COPPA — apps targeting children must have verifiable parental consent and no data collection from under-13s
- False privacy claims — e.g., claiming "no data transmitted" while running Google Analytics is a legal liability

### 4. GitHub Actions / CI-CD (check workflows if present)
- Secrets passed to PR triggers from forks (`pull_request_target` misuse)
- Third-party actions not pinned to commit SHAs (supply chain risk)
- CODECOV_TOKEN or other secrets passed on `pull_request` events

## Audit workflow

### Step 1: Discover all repositories
Fetch `https://github.com/<username>` and also `https://github.com/<username>?tab=repositories` to get the complete list of public repos (not just the "popular" ones highlighted on the profile — there are often more).

### Step 2: For each repo, assess its risk profile
Before diving into source code, understand what type of project it is:
- **Static HTML/CSS** — low risk for secrets; compliance gaps are the main concern
- **Frontend JS with external API calls** — check if API keys are hardcoded client-side
- **Full-stack with a backend** (Node, Next.js, Express, etc.) — highest risk; audit server code thoroughly
- **Financial/legal/health tools** — compliance disclaimers are essential regardless of tech stack
- **Children's apps** — COPPA obligations; verify no data collection or age gates

For large profiles (50+ repos), be explicit about which repos you're sampling and why — don't silently cover only a few without explaining.

### Step 3: Scan for exposed secrets
For each repo, fetch the raw content of files most likely to contain secrets:
- `src/` or `app/` JS/TS files that make API calls — look for hardcoded keys
- Any `.env.example` — check if it accidentally contains real values instead of placeholders
- `README.md` — developers sometimes paste real keys in setup instructions
- `config.js`, `constants.js`, `settings.js`, or similar

Use `https://raw.githubusercontent.com/<user>/<repo>/main/<filepath>` to fetch raw file content.

For backend repos specifically, also fetch the main server file (`server.js`, `index.js`, `app.js`) and route files for security issues.

### Step 4: Check live sites for compliance
Most repos will have a deployed URL (Vercel, GitHub Pages, Railway, etc.) — check the repo page for the website link or look for `vercel.json` / GitHub Pages configuration. Fetch the live site and check:
- Is there a privacy policy link in the footer?
- Is there a terms of service link?
- Is there a cookie consent banner on load?
- For financial tools: is there an informational disclaimer?
- Does any on-page text make privacy claims that contradict active tracking?

### Step 5: Compile the report

Produce a report using this exact structure:

---

## Security & Compliance Audit — github.com/<username>

### Exposed Secrets
List any found secrets with repo name, file, and the exact pattern (redact actual key values). If none found, say so clearly.

### Security Vulnerabilities
Use a table for backend issues:

| Severity | Repo | Issue | Detail |
|----------|------|-------|--------|
| High | repo-name | Missing auth rate limiting | `/login` has no rate limit — brute-forceable |
| Medium | repo-name | CORS misconfiguration | ... |

Severity guide:
- **Critical** — active secret exposed in public code right now
- **High** — attack vector is straightforward and likely to be exploited
- **Medium** — requires specific conditions to exploit
- **Low** — best practice deviation, low exploitation risk

### Privacy & Compliance

Use a table showing each repo and its compliance status:

| Repo | Live URL | Privacy Policy | Terms of Service | Cookie Consent | Notes |
|------|----------|:-:|:-:|:-:|-------|
| repo-name | site.vercel.app | ✅ | ❌ | — | ... |

Use `—` (dash) when a field is not applicable (e.g., a purely local tool with no deployed site).

### Priority Action List
Numbered, ordered by urgency. When context indicates a launch or deadline, call out which items are blockers for that milestone specifically:
1. **[Critical]** Fix X in repo Y immediately — ...
2. **[High]** ...

---

## Tone and accuracy

- Be precise: name the exact file and line pattern when flagging a secret
- Distinguish between a real exposed secret and a placeholder template — both matter, but differently (placeholder = architectural risk; real key = immediate incident)
- Don't cry wolf: if a repo is a simple static HTML tool with no data collection and no ads, it doesn't *need* a privacy policy — note this rather than flagging it as a gap
- For financial/legal/health tools aimed at users (not developer utilities), compliance requirements are stricter — flag missing disclaimers as Medium severity
- If a repo has user accounts + payments, missing Privacy Policy + ToS is **High** severity — this is a legal liability in most jurisdictions, not just a best practice
- If the user gives a launch/deadline context, label items as "[Launch Blocker]" or "fix this week" vs. "within 30 days" to match their urgency

## Common patterns to know

**Anthropic API key in client-side JS** (`sk-ant-...`) — even as a placeholder, this pattern means the architecture exposes keys to the browser. Flag as High if the README instructs users to put a real key there.

**Google AdSense publisher IDs** (`ca-pub-...`) — not a security issue, but confirms the site is ad-monetized, which means cookie consent is required under GDPR/CCPA.

**`postMessage({...}, '*')`** — wildcard origin in OAuth callbacks or payment confirmations is a session-hijacking vector. Flag as High.

**`google<hash>.html` verification file** — standard SEO practice, not a security concern.

**`railway.toml`** — signals a Railway-deployed backend with a real server; escalate your audit depth for that repo.

**Prisma in `package.json`** — signals a database-backed app; look for database URL exposure and ensure `.env` is gitignored.

**`dist/` committed** — build artifacts may include source maps that expose internal logic.

**Express v5 in production** — beta software; note and recommend downgrading to stable v4.

**"100% Private" claim + Google Analytics active** — a false privacy claim creates FTC/consumer protection liability.
