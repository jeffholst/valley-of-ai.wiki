# Troubleshooting

Common failure modes and how to fix them, organized by area.

---

## Supabase

**API routes return `503 Service unavailable`**

`SUPABASE_URL` or `SUPABASE_SECRET_KEY` is missing or empty in your environment. Check your `.env` file and ensure both are set to real values (not the placeholder strings from `.env.example`).

---

**Migrations not applied — votes or scores return 500**

The database tables (`app_votes`, `versus_votes`, `leaderboard_scores`) don't exist yet.

```bash
supabase link --project-ref <your-project-ref>
npm run db:push
```

See [Supabase Setup Guide](Supabase-Setup-Guide) for the full walkthrough.

---

**Using the wrong key — anon key vs. service role key**

`SUPABASE_SECRET_KEY` must be the **service role** key, not the anon/public key. The service role key bypasses Row Level Security and is required for all writes. The anon key is only appropriate for client-side queries, which this project does not use directly.

Find the service role key in your Supabase dashboard under **Project Settings → API → service_role**.

---

**Votes or scores reset after `npm run dev`**

The sync step (`sync-public-content.mjs`) deletes and re-copies `public/apps/` on every run. This does not affect the database — votes and scores are stored in Supabase, not in files.

If you're seeing stale UI, clear your browser's localStorage (vote deduplication is stored there).

---

## Cloudflare Turnstile

**Widget not visible but submission fails with "Please complete the bot check first."**

The Turnstile script was blocked (ad blocker, privacy extension, or network issue). The shell exhausts its retry attempts and sets `turnstileLoadFailed = true`, which bypasses the client-side guard and lets the submission proceed to the server. If this error still appears:
- Temporarily disable your ad blocker
- Check the browser console for network errors loading `challenges.cloudflare.com`

---

**Turnstile always passes in development**

This is expected. When `NODE_ENV === 'development'`, all API routes skip Turnstile verification entirely. No widget is rendered and no token is required.

---

**`NEXT_PUBLIC_TURNSTILE_SITE_KEY` is set but no widget appears**

Ensure the placeholder was replaced by running `npm run sync`. In local dev, the widget only appears if the site key is a real Cloudflare key (not a placeholder string). If `resolveConfigUrl` returns a falsy or placeholder value, the shell skips rendering the widget.

---

**`403 Bot verification failed` in production**

The Turnstile token expired (valid for ~5 minutes) or the IP mismatch check failed. Refresh the page and resubmit. If this happens consistently, confirm `TURNSTILE_SECRET_KEY` matches the site key's associated secret in your Cloudflare dashboard.

---

## GitHub API (Suggestions & Improvements)

**Suggestions or improvements return `503 Improvements unavailable`**

`GITHUB_SUGGESTIONS_TOKEN` or `GITHUB_REPO` is not set. Set both in your `.env` file.

---

**Submissions return `502 Failed to submit`**

The GitHub API rejected the request. Common causes:
- Token has expired or been revoked — generate a new fine-grained PAT in GitHub Settings → Developer Settings
- Token lacks the correct permissions — it needs **Issues: Read and Write** on the target repository
- `GITHUB_REPO` is in the wrong format — must be `owner/repo-name` (no URL, no trailing slash)

---

**Issues are created but missing labels**

The `improvement` and `status:pending` labels must exist in the repository before the API can apply them. Run the GitHub Labels setup:

```bash
# See GitHub Labels Setup guide for the full command block
```

See [GitHub Labels Setup](GitHub-Labels-Setup).

---

## Build & Registry

**`npm run build` fails with "apps.json out of sync"**

A `meta.json` file was added or changed but `data/apps.json` was not regenerated.

```bash
npm run generate:apps
git add data/apps.json
```

---

**`npm run validate:apps` fails with "versus-registry out of sync"**

`data/versus.json` was edited but `data/versus-registry.json` was not regenerated.

```bash
npm run generate:versus
git add data/versus-registry.json
```

---

**Apps not appearing in the gallery after adding them**

1. Verify `meta.json` exists and has `"status": "active"` and `"visible"` is not `false`
2. Run `npm run generate:apps` to rebuild `data/apps.json`
3. Run `npm run sync` to copy the app into `public/apps/`
4. Restart the dev server (`npm run dev`)

---

## Stripe

**Webhook returns `400` — signature verification failed**

`STRIPE_WEBHOOK_SECRET` doesn't match the webhook's signing secret. This happens if:
- You're using a test webhook secret with a live key or vice versa
- The webhook endpoint URL changed and a new secret was generated
- For local testing, the Stripe CLI `--forward-to` URL doesn't match

For local testing, use the Stripe CLI and copy the webhook signing secret it prints:

```bash
stripe listen --forward-to localhost:3000/api/stripe/webhook
```

See [Stripe Setup Guide](Stripe-Setup-Guide) for the full local testing workflow.

---

**Checkout redirects to the right URL but `verify-payment` returns `{ success: false }`**

The payment hasn't completed yet, or the session ID in the URL is wrong. `verify-payment` checks `session.payment_status === 'paid'`. In test mode, use Stripe's test card `4242 4242 4242 4242` to simulate a paid session.

---

## Leaderboard

**Score rejected with `400 Score exceeds maximum allowed value`**

The app's `meta.json` has a `maxScore` field and the submitted score exceeds it. If this is a legitimate score:
1. Increase `maxScore` in `meta.json`
2. Run `npm run generate:apps` to update `data/apps.json`
3. The new limit takes effect immediately — no deployment needed in dev

---

**Score rejected with `422 Player name contains disallowed content`**

The player name was flagged by the profanity filter (`bad-words` module). The player must choose a different name.

---

**Leaderboard button doesn't appear in the header**

The leaderboard button appears when the app is detected as leaderboard-enabled (`meta.json.leaderboard === true`). If it is missing:
1. Confirm the app actually uses leaderboard submission/show logic in `index.html` (for example `window.voaLeaderboard.submit(...)`)
2. Run `npm run generate:apps` to sync the `leaderboard` flag into `meta.json` and `data/apps.json`
3. Reload the app (or restart dev server if needed)

---

## Responsive Validation

**`npx playwright install chromium` error during validation**

Playwright browsers must be installed separately. Run:

```bash
npx playwright install chromium
```

---

**`validate:responsive` hangs or times out**

The ephemeral HTTP server failed to start. Check for port conflicts and try again. If it consistently hangs, try running with `--limit 1` to isolate which app is causing the problem:

```bash
npm run validate:responsive -- --limit 1
```

---

## General

**Changes to `apps/` not reflected on `localhost:3000`**

The sync step copies `apps/` into `public/apps/`. It runs automatically with `npm run dev`, but only once at startup. If you add or edit an app while the server is running:

```bash
npm run sync
```

Then reload the browser. You don't need to restart the dev server.

---

**ESLint fails with unexpected errors after editing**

Run auto-fix first:

```bash
npm run lint:fix
npm run format
```

If errors remain they must be fixed manually. The project enforces `0 warnings` — warnings are treated as errors.

---

## Related Docs

- [Environment Variables Reference](Environment-Variables-Reference)
- [Supabase Setup Guide](Supabase-Setup-Guide)
- [Cloudflare Setup Guide](Cloudflare-Setup-Guide)
- [Stripe Setup Guide](Stripe-Setup-Guide)
- [GitHub Labels Setup](GitHub-Labels-Setup)
- [API Routes Reference](API-Routes-Reference)
