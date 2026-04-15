# Cloudflare Setup

This project uses **Cloudflare Turnstile** for bot protection on the App Suggestion and App Improvement submission forms. Turnstile is a privacy-friendly CAPTCHA alternative — it challenges bots invisibly without requiring users to solve puzzles.

No other Cloudflare services (CDN, Pages, Workers, etc.) are required.

> **Local development:** Turnstile verification is skipped automatically when `NODE_ENV=development`. You do not need Turnstile keys to run the app locally.

---

## 1. Create a Cloudflare Account

Go to [cloudflare.com](https://www.cloudflare.com) and sign up or log in. You do not need to add a domain or use any paid plan — Turnstile has a free tier.

---

## 2. Create a Turnstile Widget

1. In the Cloudflare dashboard, go to **Turnstile** (in the left sidebar under **Security**)
2. Click **Add widget**
3. Fill in the form:
   - **Widget name:** anything descriptive, e.g. `Valley of AI`
   - **Domains:** add your production domain (e.g. `valleyofai.com`) — add `localhost` only if you want to test Turnstile locally (not needed; dev mode bypasses it)
   - **Widget type:** choose **Managed** (recommended — Cloudflare decides when to show a challenge)
4. Click **Create**

After creating the widget you'll see two keys:

| Key | Env variable |
|-----|--------------|
| **Site key** (public) | `NEXT_PUBLIC_TURNSTILE_SITE_KEY` |
| **Secret key** (private — keep this server-side only) | `TURNSTILE_SECRET_KEY` |

---

## 3. Add Environment Variables

Add both keys to your `.env`:

```bash
NEXT_PUBLIC_TURNSTILE_SITE_KEY=0x4AAAAAAA...
TURNSTILE_SECRET_KEY=0x4AAAAAAA...
```

The site key is embedded in the client-side widget. The secret key is used server-side in `lib/turnstile.js` to verify tokens — never expose it to the browser.

---

## 4. Add to Vercel

In your Vercel project: **Settings → Environment Variables**

| Variable | Environment |
|----------|-------------|
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY` | Production, Preview, Development |
| `TURNSTILE_SECRET_KEY` | Production, Preview, Development |

Both keys come from the same Turnstile widget — there are no separate test/live keys like Stripe. If you want a separate widget for preview environments, create a second widget in the Cloudflare dashboard and use its keys for the Preview environment in Vercel.

---

## 5. Verify It Works

1. Deploy to production (or preview)
2. Open the **Suggest** or **Improve** page
3. The Turnstile widget should render near the submit button and verify automatically
4. Submit the form — it should succeed
5. In the Cloudflare dashboard under **Turnstile → your widget → Analytics**, you should see a request recorded

---

## How It Works

**Client side** (`app/suggest/page.jsx`, `app/improve/page.jsx`):
- Renders `<Turnstile sitekey={...} onVerify={...} />` from `react-turnstile`
- On successful challenge, Turnstile calls `onVerify` with a short-lived token
- The token is included in the form submission payload as `turnstileToken`
- The submit button stays disabled until a valid token is present

**Server side** (`lib/turnstile.js`):
- Called by `/api/suggestions` and `/api/improvements` before processing the request
- POSTs the token + secret key to `https://challenges.cloudflare.com/turnstile/v0/siteverify`
- Returns `true` if Cloudflare confirms the token is valid, `false` otherwise
- If verification fails, the API returns `403 Bot verification failed`
- Verification is skipped entirely when `NODE_ENV=development`

---

## Troubleshooting

**Widget doesn't appear** — `NEXT_PUBLIC_TURNSTILE_SITE_KEY` is missing or empty. Check your environment variables and redeploy.

**Form submits but returns 403** — `TURNSTILE_SECRET_KEY` is wrong or the token expired (tokens are single-use and expire after ~5 minutes). Confirm the secret key matches the widget's secret key in the Cloudflare dashboard.

**Widget renders but never verifies** — Your domain isn't added to the widget's allowed domains list. Go to **Turnstile → your widget → Settings** and add the domain.

**"Bot verification failed" in local testing** — You're running with `NODE_ENV=production` locally. Switch to `NODE_ENV=development` or add `localhost` to your widget's allowed domains.
