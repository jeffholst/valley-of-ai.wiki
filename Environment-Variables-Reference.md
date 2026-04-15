# Environment Variables Reference

This project ships with `.env.example` as the canonical template for local setup.

## Quick Start

```bash
cp .env.example .env
```

Edit `.env` with your real values. In production, add the same values to your host's environment-variable dashboard.

## File Roles

| File | Committed | Purpose |
| --- | --- | --- |
| `.env.example` | Yes | Template with placeholder values for all expected runtime variables |
| `.env` | No | Local development configuration with real secrets |
| `.env.local` | No | Optional local override layer that takes precedence over `.env` |
| `guardrails.example` | Yes | Baseline issue-review guardrail template |
| `guardrails.production` | No | Optional private overlay for stricter production issue-review rules |

## Client vs Server Variables

Variables prefixed with `NEXT_PUBLIC_` are bundled into the browser and must never contain secrets. Variables without that prefix stay server-side.

## Variable Reference

| Variable | Side | Used For |
| --- | --- | --- |
| `SUPABASE_URL` | Server | Supabase project URL used by server-side API routes |
| `SUPABASE_SECRET_KEY` | Server | Supabase service role key for votes, versus votes, and leaderboard writes |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY` | Client | Cloudflare Turnstile site key used on suggestion and improvement forms |
| `NEXT_PUBLIC_GA_MEASUREMENT_ID` | Client | Google Analytics measurement ID |
| `NEXT_PUBLIC_MAIN_SITE_URL` | Client | Canonical site URL injected into app shell links and metadata |
| `NEXT_PUBLIC_SITE_NAME` | Client | Site name used across page metadata and shared app shell UI |
| `NEXT_PUBLIC_SOCIAL_X_URL` | Client | X profile URL used in shared footer links |
| `NEXT_PUBLIC_SOCIAL_FACEBOOK_URL` | Client | Facebook profile or page URL used in shared footer links |
| `NEXT_PUBLIC_SOCIAL_INSTAGRAM_URL` | Client | Instagram profile URL used in shared footer links |
| `NEXT_PUBLIC_SOCIAL_DISCORD_URL` | Client | Discord invite URL used in shared footer links |
| `NEXT_PUBLIC_GITHUB_URL` | Client | GitHub repository URL used in shared footer links |
| `TURNSTILE_SECRET_KEY` | Server | Cloudflare Turnstile secret used for server-side verification |
| `GITHUB_SUGGESTIONS_TOKEN` | Server | Fine-grained GitHub token used to create and update suggestion issues |
| `GITHUB_REPO` | Server | Target repository in `owner/repo` format for issue automation |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Client | Stripe publishable key for client-side checkout initialization |
| `STRIPE_SECRET_KEY` | Server | Stripe secret key used to create checkout sessions |
| `STRIPE_WEBHOOK_SECRET` | Server | Stripe webhook signing secret for payment event verification |

## Notes

- Missing required values will usually fail at runtime, not at install time.
- For local-only experimentation, you can leave optional analytics or social-link values unset.
- The issue-review workflow reads `guardrails.production` when present and falls back to `guardrails.example` otherwise.

## Related Docs

- [Vercel Environment Setup](Vercel-Environment-Setup.md)
- [Supabase Setup Guide](Supabase-Setup-Guide.md)
- [Stripe Setup Guide](Stripe-Setup-Guide.md)
