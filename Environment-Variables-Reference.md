# Environment Variables Reference

This project ships with `.env.example` as the canonical template for local setup.

## Quick Start

```bash
cp .env.example .env
```

Edit `.env` with your real values. In production, add the same values to your host's environment-variable dashboard (e.g. Vercel).

---

## File Roles

| File | Committed | Purpose |
| --- | --- | --- |
| `.env.example` | Yes | Template with placeholder values — source of truth for required variables |
| `.env` | No | Local development configuration with real secrets |
| `.env.local` | No | Optional local override layer that takes precedence over `.env` |
| `guardrails.example` | Yes | Baseline issue-review guardrail template |
| `guardrails.production` | No | Optional private overlay for stricter production issue-review rules |

Shell and CI environment variables always take precedence over `.env` and `.env.local`.

---

## Client vs. Server Split

Variables prefixed with `NEXT_PUBLIC_` are bundled into the browser bundle at build time. They are visible to anyone who inspects the page source — **never put secrets in `NEXT_PUBLIC_` variables**.

Variables without the prefix are server-side only. They are available in Next.js API routes and server components, but never sent to the browser.

---

## Variable Reference

### Supabase (server-only)

| Variable | Side | Required | Purpose |
| --- | --- | --- | --- |
| `SUPABASE_URL` | Server | Yes | Supabase project URL (e.g. `https://abcxyz.supabase.co`) |
| `SUPABASE_SECRET_KEY` | Server | Yes | Service role key — bypasses RLS for all API route writes. **Never expose to the browser.** |

Omitting either variable causes all vote, score, and versus endpoints to return `503`.

---

### Cloudflare Turnstile

| Variable | Side | Required | Purpose |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY` | Client | For production | Site key used to render the Turnstile widget in the leaderboard, suggestions, and improvements forms |
| `TURNSTILE_SECRET_KEY` | Server | For production | Used server-side to verify the token the widget produces. Must match the site key's secret in the Cloudflare dashboard. |

Turnstile is automatically skipped when `NODE_ENV === 'development'`. See [Cloudflare Setup Guide](Cloudflare-Setup-Guide).

---

### GitHub (server-only)

| Variable | Side | Required | Purpose |
| --- | --- | --- | --- |
| `GITHUB_SUGGESTIONS_TOKEN` | Server | For suggestions/improvements | Fine-grained personal access token with **Issues: Read and Write** on `GITHUB_REPO` |
| `GITHUB_REPO` | Server | For suggestions/improvements | Repository in `owner/repo-name` format (e.g. `jeffholst/valley-of-ai`) |

Omitting these returns `503` from `/api/suggestions` and `/api/improvements`.

---

### Google Analytics

| Variable | Side | Required | Purpose |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_GA_MEASUREMENT_ID` | Client | No | GA4 measurement ID (e.g. `G-XXXXXXXXXX`). Also injected into every app's HTML at sync time via the `__GA_MEASUREMENT_ID__` placeholder. Omit to disable analytics. |

---

### Site Configuration

| Variable | Side | Required | Purpose |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_MAIN_SITE_URL` | Client | Yes | Canonical base URL (e.g. `https://www.valleyofai.com`). Used in metadata, share links, app shell, and agent prompts. Build fails if missing. |
| `NEXT_PUBLIC_SITE_NAME` | Client | Yes | Display name for the site (e.g. `Valley of AI`). Used in page titles and app shell header. |
| `NEXT_PUBLIC_SITE_DESCRIPTION` | Client | No | SEO meta description. |
| `NEXT_PUBLIC_SITE_EMOJI` | Client | No | Emoji shown in branding contexts. |
| `NEXT_PUBLIC_SITE_AUTHOR` | Client | No | Author name for meta tags. |
| `NEXT_PUBLIC_STORAGE_PREFIX` | Client | No | Short slug used as a prefix for all `localStorage` keys (default: `app`). Change this when forking to avoid key collisions if you share a domain with another instance. |

---

### Social Links

All social link variables are optional. Omitting one simply hides that icon from the app shell footer.

| Variable | Side | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_SOCIAL_X_URL` | Client | X (Twitter) profile URL |
| `NEXT_PUBLIC_SOCIAL_FACEBOOK_URL` | Client | Facebook page URL |
| `NEXT_PUBLIC_SOCIAL_INSTAGRAM_URL` | Client | Instagram profile URL |
| `NEXT_PUBLIC_SOCIAL_DISCORD_URL` | Client | Discord server invite URL |
| `NEXT_PUBLIC_GITHUB_URL` | Client | GitHub repository URL |

---

### Stripe (optional)

| Variable | Side | Required | Purpose |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Client | For payments | Stripe publishable key for client-side checkout |
| `STRIPE_SECRET_KEY` | Server | For payments | Stripe secret key used to create checkout sessions |
| `STRIPE_WEBHOOK_SECRET` | Server | For payments | Webhook signing secret for verifying Stripe events |

Omitting Stripe variables disables the tip/donation flow. The rest of the app functions normally. See [Stripe Setup Guide](Stripe-Setup-Guide).

---

### Giscus (blog comments)

| Variable | Side | Required | Purpose |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_GISCUS_REPO` | Client | For blog comments | Repository in `owner/repo-name` format |
| `NEXT_PUBLIC_GISCUS_REPO_ID` | Client | For blog comments | Repository ID from giscus.app (e.g. `R_kg...`) |
| `NEXT_PUBLIC_GISCUS_CATEGORY` | Client | For blog comments | Discussion category name (default: `Blog Comments`) |
| `NEXT_PUBLIC_GISCUS_CATEGORY_ID` | Client | For blog comments | Category ID from giscus.app (e.g. `DIC_...`) |

Omitting these variables shows a "Comments coming soon" placeholder on blog post pages. See [Blog Reference](Blog-Reference) for setup steps.

---

## Minimum Viable Local Setup

To run the dev server with the gallery working but without payments or bot protection:

```
SUPABASE_URL=...
SUPABASE_SECRET_KEY=...
NEXT_PUBLIC_MAIN_SITE_URL=http://localhost:3000
NEXT_PUBLIC_SITE_NAME=My Local Instance
```

Everything else is optional for local development. Turnstile is skipped automatically in dev mode.

---

## How Variables Are Loaded

Next.js loads `.env` at startup. `NEXT_PUBLIC_*` variables are embedded into the browser bundle at **build time** — changing them in Vercel requires a new deployment.

Server-only variables (no `NEXT_PUBLIC_` prefix) are read at **request time** by API routes and server components. Changing them in Vercel takes effect after the next deployment or function cold start.

Variables injected into `apps/` HTML (the `__PLACEHOLDER__` tokens) are replaced by `sync-public-content.mjs` at build/sync time. They are read from the environment **when sync runs**, not at request time. This means a change to `NEXT_PUBLIC_MAIN_SITE_URL` requires a new sync (or a full rebuild) to propagate into app HTML.

---

## Related Docs

- [Vercel Environment Setup](Vercel-Environment-Setup)
- [Supabase Setup Guide](Supabase-Setup-Guide)
- [Cloudflare Setup Guide](Cloudflare-Setup-Guide)
- [Stripe Setup Guide](Stripe-Setup-Guide)
- [Build and Deployment](Build-and-Deployment)
