# API Routes Reference

All API routes live under `app/api/`. They are Next.js Route Handlers (App Router). Every route that writes data uses the Supabase **service role** client to bypass Row Level Security; the browser never has direct database access.

---

## Table of Contents

- [GET /api/votes](#get-apivotes)
- [POST /api/votes](#post-apivotes)
- [GET /api/versus-votes](#get-apiversus-votes)
- [POST /api/versus-votes](#post-apiversus-votes)
- [GET /api/scores](#get-apiscores)
- [POST /api/scores](#post-apiscores)
- [GET /api/post-reactions](#get-apipost-reactions)
- [POST /api/post-reactions](#post-apipost-reactions)
- [POST /api/improvements](#post-apiimprovements)
- [POST /api/suggestions](#post-apisuggestions)
- [POST /api/stripe/checkout](#post-apistripe-checkout)
- [GET /api/verify-payment](#get-apiverify-payment)
- [POST /api/stripe/webhook](#post-apistripe-webhook)
- [GET /api/app-log](#get-apiapp-log)

---

## GET /api/votes

Fetch all votes for one app, or vote counts for many apps at once.

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `appId` | string | Single app ID (`YYYY/MM/DD/slug`) |
| `appIds` | string | Comma-separated list of app IDs |

Exactly one of `appId` or `appIds` must be provided.

**Single response** — array of vote records:

```json
[
  { "vote_type": "up", "created_at": "2026-04-14T12:00:00Z" },
  { "vote_type": "down", "created_at": "2026-04-14T13:00:00Z" }
]
```

**Bulk response** — same shape plus `app_id` field in each record:

```json
[
  { "app_id": "2026/03/05/snake-game", "vote_type": "up", "created_at": "..." }
]
```

**Auth:** None. Supabase RLS allows public read on `app_votes`.

---

## POST /api/votes

Record a new thumbs-up or thumbs-down vote on an app.

**Body**

```json
{ "appId": "2026/03/05/snake-game", "voteType": "up" }
```

| Field | Type | Validation |
| --- | --- | --- |
| `appId` | string | Must match `YYYY/MM/DD/slug` pattern |
| `voteType` | string | Must be `"up"` or `"down"` |

**Response** `201 { "ok": true }`

**Auth:** None — duplicate prevention is handled client-side via localStorage. The API accepts any vote; deduplication is the client's responsibility.

**Notes:** Writes bypass RLS via service role client. If Supabase credentials are missing the route returns `503`.

---

## GET /api/versus-votes

Fetch vote results for one versus competition, or many at once.

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `versusId` | string | Single versus competition ID |
| `versusIds` | string | Comma-separated list of versus IDs |

**Single response** — array of vote records:

```json
[
  { "voted_app_id": "2026/03/05/snake-game", "created_at": "..." }
]
```

**Bulk response** — same shape plus `versus_id` in each record.

**Auth:** None. Supabase RLS allows public read on `versus_votes`.

---

## POST /api/versus-votes

Cast a vote in a versus competition.

**Body**

```json
{ "versusId": "snake-vs-pacman", "votedAppId": "2026/03/05/snake-game" }
```

| Field | Type | Validation |
| --- | --- | --- |
| `versusId` | string | Non-empty string |
| `votedAppId` | string | Non-empty string |

**Response** `201 { "ok": true }`

**Auth:** None — one-vote-per-user enforcement is client-side (localStorage).

---

## GET /api/scores

Fetch the top 10 leaderboard scores for an app.

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `appId` | string | App ID in `YYYY/MM/DD/slug` format |

**Response** `200`

```json
{
  "scores": [
    { "rank": 1, "player_name": "Alice", "score": 9800, "created_at": "..." },
    { "rank": 2, "player_name": "Bob",   "score": 7200, "created_at": "..." }
  ]
}
```

Results are sorted by `score DESC`, then `created_at ASC` (earlier timestamp wins ties).

---

## POST /api/scores

Submit a new high score. Requires Cloudflare Turnstile bot verification in production.

**Body**

```json
{
  "appId": "2026/04/14/missile-command-modern",
  "playerName": "Alice",
  "score": 9800,
  "turnstileToken": "<token-from-widget>"
}
```

**Validation**

| Check | Rule |
| --- | --- |
| `appId` format | Must match `YYYY/MM/DD/slug` |
| App exists | Must be present in `data/apps.json` |
| `score` | Non-negative integer |
| `maxScore` | If `appEntry.maxScore` is set, score must not exceed it |
| `playerName` | 2–20 characters; letters, numbers, spaces, `-`, `_` only |
| Profanity filter | Player name checked against `bad-words` module |
| Turnstile | Token verified server-side (skipped in development) |

**Response** `201` — returns updated top-10 scores (same shape as GET).

**Auth:** Cloudflare Turnstile in production; skipped when `NODE_ENV === 'development'`.

---

## GET /api/post-reactions

Fetch aggregated emoji reaction counts for a blog post.

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `slug` | string | Post slug (matches the post's `slug` frontmatter field) |

**Response** `200`

```json
{ "counts": { "👍": 3, "❤️": 1, "🚀": 7 } }
```

Only reactions with at least one count are included. Missing emojis default to `0` on the client.

**Auth:** None. Supabase RLS allows public read on `post_reactions`.

---

## POST /api/post-reactions

Record a new emoji reaction on a blog post.

**Body**

```json
{ "slug": "welcome-to-the-experiment-log", "reaction": "🚀" }
```

| Field | Type | Validation |
| --- | --- | --- |
| `slug` | string | Non-empty string |
| `reaction` | string | Must be one of `👍`, `❤️`, `🚀`, `🤯` |

**Response** `201 { "ok": true }`

**Auth:** None — duplicate prevention is handled client-side via localStorage (`post-reaction-{slug}-{emoji}`). The API accepts any valid reaction; deduplication is the client's responsibility.

**Notes:** Writes bypass RLS via service role client. If Supabase credentials are missing the route returns `503`.

---

## POST /api/improvements

Submit an improvement suggestion for an existing app. Creates a GitHub issue.

**Requires:** `GITHUB_SUGGESTIONS_TOKEN` and `GITHUB_REPO` environment variables.

**Body**

```json
{
  "appId": "2026/04/14/missile-command-modern",
  "appName": "Missile Command Modern",
  "requestor": "yourusername",
  "description": "Add a difficulty selector on the start screen.",
  "turnstileToken": "<token>"
}
```

**Validation**

| Check | Rule |
| --- | --- |
| `appId` format | Must match `YYYY/MM/DD/slug` |
| `allowImprovements` | Returns `403` if `appEntry.allowImprovements === false` |
| `description` length | 10–1000 characters |
| Turnstile | Required in production |

**Response** `201`

```json
{ "issueNumber": 456, "issueUrl": "https://github.com/owner/repo/issues/456" }
```

Issue is created with labels `improvement` and `status:pending`. Title truncated at 60 characters.

---

## POST /api/suggestions

Submit a general app idea. Creates a GitHub issue.

**Requires:** `GITHUB_SUGGESTIONS_TOKEN` and `GITHUB_REPO` environment variables.

**Body**

```json
{
  "category": "Games",
  "requestor": "yourusername",
  "description": "Build a web-based Tetris clone with modern visuals.",
  "turnstileToken": "<token>"
}
```

**Validation**

| Check | Rule |
| --- | --- |
| `category` | Must be non-empty |
| `description` length | 10–1000 characters |
| Turnstile | Required in production |

**Response** `201`

```json
{ "issueNumber": 457, "issueUrl": "https://github.com/owner/repo/issues/457" }
```

Issue is created with labels `suggestion` and `status:pending`. Title truncated at 72 characters.

---

## POST /api/stripe/checkout

Create a Stripe Checkout session for a tip or donation.

**Requires:** `STRIPE_SECRET_KEY` environment variable.

**Body**

```json
{ "amount": 5, "type": "tip", "issueNumber": 457 }
```

| Field | Type | Rules |
| --- | --- | --- |
| `amount` | integer | $1–$999 |
| `type` | string | `"tip"` or `"donation"` |
| `issueNumber` | integer | Required when `type === "tip"` |

**Response** `200`

```json
{ "checkoutUrl": "https://checkout.stripe.com/..." }
```

Success URL is `/?tipped={type}&session_id={SESSION_ID}`. Cancel URL is `/`.

**Auth:** None.

---

## GET /api/verify-payment

Verify that a Stripe checkout session was paid.

**Requires:** `STRIPE_SECRET_KEY` environment variable.

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `session_id` | string | Stripe session ID (must start with `cs_`) |

**Response** `200`

```json
{ "success": true }
```

`success` is `true` when `session.payment_status === 'paid'`.

---

## POST /api/stripe/webhook

Handle incoming Stripe webhook events. Only `checkout.session.completed` is acted upon.

**Requires:** `STRIPE_WEBHOOK_SECRET` environment variable for signature verification.

On a paid tip (`type === "tip"` with a valid `issueNumber`):
1. Adds the `boosted` label to the GitHub issue
2. Posts a comment: *"💰 This submission received a $X tip — moved to the front of the review queue!"*

GitHub updates happen asynchronously — the route responds `200 { "received": true }` immediately regardless of GitHub API outcome.

**Auth:** Stripe HMAC-SHA256 signature over raw request body. Returns `400` on signature mismatch.

---

## GET /api/app-log

Fetch the JSONL execution log for an app.

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `appId` | string | App ID in `YYYY/MM/DD/slug` format |

**Lookup order:**
1. `public/apps/{appId}/log.jsonl` (direct path)
2. `apps/{appId}/log.jsonl` (source directory)
3. Directory tree walk through `public/apps/` matching the slug
4. Directory tree walk through `apps/` matching the slug

**Response** `200` — array of parsed log objects:

```json
[
  { "runId": "run-...", "step": "BUILD", "status": "completed", "durationMs": 1234 }
]
```

Invalid JSONL lines are silently skipped. Returns `404` if no log file is found.

**Security:** Path traversal protection — resolved paths must stay within the `public/apps/` or `apps/` base directory.

---

## Error Conventions

All routes return JSON error objects on failure:

```json
{ "error": "Human-readable message" }
```

| Status | Meaning |
| --- | --- |
| `400` | Invalid or missing input |
| `403` | Bot verification failed or improvements disabled |
| `404` | Resource not found |
| `422` | Profanity detected in player name |
| `500` | Server / database error |
| `502` | Upstream API (GitHub) error |
| `503` | Supabase or GitHub credentials not configured |

---

## Related Docs

- [Database Schema Reference](Database-Schema-Reference)
- [Environment Variables Reference](Environment-Variables-Reference)
- [Supabase Setup Guide](Supabase-Setup-Guide)
- [Cloudflare Setup Guide](Cloudflare-Setup-Guide)
- [Stripe Setup Guide](Stripe-Setup-Guide)
