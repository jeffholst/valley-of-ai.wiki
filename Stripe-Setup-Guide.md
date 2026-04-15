Stripe handles two payment flows in this project:

- **Tips** — a user pays to boost a specific suggestion/improvement issue to the front of the review queue. On success, the `boosted` label and a comment are added to the GitHub issue automatically.
- **Donations** — a user makes a general contribution to keep the bots running. No issue is affected.

Both flows use Stripe Checkout with dynamic `price_data` — no pre-created products or prices are needed in the Stripe dashboard.

---

## 1. Create a Stripe Account

Go to [stripe.com](https://stripe.com) and sign up or log in.

Keep **test mode** on (toggle in the top-left of the dashboard) until you are ready to go live.

---

## 2. Get Your API Keys

In the Stripe dashboard: **Developers → API keys**

| Key | Where to find it | Env variable |
|-----|-----------------|--------------|
| Publishable key | Starts with `pk_test_...` (test) or `pk_live_...` (live) | `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` |
| Secret key | Starts with `sk_test_...` or `sk_live_...` — click **Reveal** | `STRIPE_SECRET_KEY` |

Add both to your `.env`:

```bash
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
```

---

## 3. Configure the Webhook

The webhook endpoint (`/api/stripe/webhook`) receives `checkout.session.completed` events and applies the `boosted` label to the tipped GitHub issue.

### Local development

Install the [Stripe CLI](https://stripe.com/docs/stripe-cli) and forward events to your dev server:

```bash
# Install (macOS)
brew install stripe/stripe-cli/stripe

# Authenticate
stripe login

# Forward events to your local server — run this alongside npm run dev
stripe listen --forward-to localhost:3000/api/stripe/webhook
```

The CLI prints a webhook signing secret starting with `whsec_`. Add it to `.env`:

```bash
STRIPE_WEBHOOK_SECRET=whsec_...
```

### Production

1. In the Stripe dashboard: **Developers → Webhooks → Add endpoint**
2. Set the endpoint URL to: `https://yourdomain.com/api/stripe/webhook`
3. Under **Events to send**, select: `checkout.session.completed`
4. After saving, click **Reveal** under **Signing secret** and copy the `whsec_...` value
5. Add it to your Vercel environment variables as `STRIPE_WEBHOOK_SECRET`

> The webhook uses raw body verification — do not add any middleware that parses the body before it reaches `/api/stripe/webhook`.

---

## 4. Add Environment Variables to Vercel

In your Vercel project: **Settings → Environment Variables**

| Variable | Environment |
|----------|-------------|
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Production, Preview, Development |
| `STRIPE_SECRET_KEY` | Production, Preview, Development |
| `STRIPE_WEBHOOK_SECRET` | Production, Preview, Development |

Use **test mode** keys (`sk_test_...` / `pk_test_...`) for Preview and Development, and **live mode** keys (`sk_live_...` / `pk_live_...`) for Production.

---

## 5. Verify It Works

### Test a tip locally

1. Start the dev server and the Stripe CLI listener in separate terminals:
   ```bash
   npm run dev
   stripe listen --forward-to localhost:3000/api/stripe/webhook
   ```
2. Open an app in the gallery and click the **Tip** button on a suggestion issue
3. On the Stripe Checkout page use a test card:

| Scenario | Card number | Expiry | CVC | ZIP |
|----------|-------------|--------|-----|-----|
| Successful payment | `4242 4242 4242 4242` | Any future (e.g. `12/34`) | Any 3 digits | Any 5 digits |
| Declined payment | `4000 0000 0000 0002` | Any future | Any 3 digits | Any 5 digits |

4. After a successful payment, check the GitHub issue — it should have the `boosted` label and a comment

### Trigger a synthetic webhook event

To test the webhook handler without going through the browser:

```bash
stripe trigger checkout.session.completed
```

> The synthetic event has no `issueNumber` in metadata, so the GitHub label step will no-op. Use the test card flow for full end-to-end testing.

---

## How It Works

**Checkout** (`/api/stripe/checkout`):
- Accepts `amount` (USD, $1–$999), `type` (`tip` or `donation`), and optionally `issueNumber`
- Creates a Stripe Checkout session with dynamic `price_data` — no products need to be pre-configured
- Returns a `checkoutUrl` that the client redirects to

**Webhook** (`/api/stripe/webhook`):
- Verifies the Stripe signature using `STRIPE_WEBHOOK_SECRET`
- On `checkout.session.completed`: reads `type`, `issueNumber`, and `amount` from session metadata
- If `type === 'tip'` and `issueNumber` is present: adds the `boosted` label and a comment to the GitHub issue via `GITHUB_SUGGESTIONS_TOKEN`

---

## Troubleshooting

**"Payments unavailable" (503)** — `STRIPE_SECRET_KEY` is missing or empty. Check your `.env`.

**"Webhook unavailable" (503)** — `STRIPE_SECRET_KEY` or `STRIPE_WEBHOOK_SECRET` is missing. Check your `.env`.

**"Invalid signature" (400)** — The webhook secret doesn't match. Make sure you're using the CLI-printed `whsec_` for local dev, not the dashboard webhook secret. They are different.

**`boosted` label not appearing** — Check that `GITHUB_SUGGESTIONS_TOKEN` has Issues write permission and that `GITHUB_REPO` is set correctly (format: `owner/repo`).

**Payments work locally but not in production** — Confirm you switched to live mode keys in Vercel and that the production webhook endpoint is registered in the Stripe dashboard under live mode (not test mode).
