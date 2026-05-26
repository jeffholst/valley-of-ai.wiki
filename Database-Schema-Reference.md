# Database Schema Reference

Valley of AI uses [Supabase](https://supabase.com) (PostgreSQL) for votes, versus competition results, leaderboard scores, and blog post reactions. The baseline schema is defined in:

```
supabase/migrations/20260416000000_baseline.sql
```

The blog reactions table is added in a separate migration:

```
supabase/migrations/20260526000000_post_reactions.sql
```

---

## Security Model

All three tables use **Row Level Security (RLS)**:

- **Public read** — anyone can `SELECT` from any table (vote counts, scores, and versus results are intentionally public)
- **No insert policy** — there is no RLS policy that allows public inserts

All writes go through the Next.js API routes (`/api/votes`, `/api/versus-votes`, `/api/scores`) using the Supabase **service role key** (`SUPABASE_SECRET_KEY`), which bypasses RLS entirely. The browser never has the service role key.

This means:
- A user cannot vote or submit scores by calling Supabase directly — they must go through the API routes
- The API routes perform all input validation, profanity filtering, bot protection, and `maxScore` enforcement before writing
- The `SUPABASE_SECRET_KEY` must **never** be exposed to the browser or committed to the repo

---

## Tables

### `public.app_votes`

Stores individual thumbs-up/thumbs-down votes on gallery apps.

| Column | Type | Constraints |
| --- | --- | --- |
| `id` | `bigint` | Primary key, auto-generated (`GENERATED ALWAYS AS IDENTITY`) |
| `app_id` | `text` | `NOT NULL` — app ID in `YYYY/MM/DD/slug` format |
| `vote_type` | `text` | `NOT NULL`, `CHECK (vote_type IN ('up', 'down'))` |
| `created_at` | `timestamptz` | `NOT NULL`, default `now()` |

**Indexes**

| Index | Columns | Purpose |
| --- | --- | --- |
| `app_votes_app_id_idx` | `app_id` | Fast lookup of all votes for a given app |

**RLS policies**

| Policy | Operation | Rule |
| --- | --- | --- |
| `app_votes: public read` | `SELECT` | `USING (true)` — all rows readable |

**Written by:** `POST /api/votes`  
**Read by:** `GET /api/votes`

---

### `public.versus_votes`

Stores "pick the winner" votes in head-to-head versus competitions.

| Column | Type | Constraints |
| --- | --- | --- |
| `id` | `bigint` | Primary key, auto-generated |
| `versus_id` | `text` | `NOT NULL` — competition ID from `data/versus.json` |
| `voted_app_id` | `text` | `NOT NULL` — app ID the user voted for |
| `created_at` | `timestamptz` | `NOT NULL`, default `now()` |

**Indexes**

| Index | Columns | Purpose |
| --- | --- | --- |
| `versus_votes_versus_id_idx` | `versus_id` | Fast lookup of all votes for a given competition |

**RLS policies**

| Policy | Operation | Rule |
| --- | --- | --- |
| `versus_votes: public read` | `SELECT` | `USING (true)` — all rows readable |

**Written by:** `POST /api/versus-votes`  
**Read by:** `GET /api/versus-votes`

---

### `public.leaderboard_scores`

Stores high scores submitted by players in game apps.

| Column | Type | Constraints |
| --- | --- | --- |
| `id` | `bigint` | Primary key, auto-generated |
| `app_id` | `text` | `NOT NULL` — app ID in `YYYY/MM/DD/slug` format |
| `player_name` | `text` | `NOT NULL` — 2–20 chars, validated by API |
| `score` | `bigint` | `NOT NULL`, `CHECK (score >= 0)` |
| `created_at` | `timestamptz` | `NOT NULL`, default `now()` |

**Indexes**

| Index | Columns | Purpose |
| --- | --- | --- |
| `leaderboard_scores_app_id_score_idx` | `(app_id, score DESC)` | Efficient top-N ranking queries |
| `leaderboard_scores_app_id_created_at_idx` | `(app_id, created_at DESC)` | Time-based leaderboard queries |

**RLS policies**

| Policy | Operation | Rule |
| --- | --- | --- |
| `leaderboard_scores: public read` | `SELECT` | `USING (true)` — all rows readable |

**Written by:** `POST /api/scores` (after validating format, profanity, and `maxScore`)  
**Read by:** `GET /api/scores`

---

### `public.post_reactions`

Stores emoji reactions on blog posts.

| Column | Type | Constraints |
| --- | --- | --- |
| `id` | `bigint` | Primary key, auto-generated (`GENERATED ALWAYS AS IDENTITY`) |
| `post_slug` | `text` | `NOT NULL` — the post's URL slug |
| `reaction` | `text` | `NOT NULL`, `CHECK (reaction IN ('👍', '❤️', '🚀', '🤯'))` |
| `created_at` | `timestamptz` | `NOT NULL`, default `now()` |

**Indexes**

| Index | Columns | Purpose |
| --- | --- | --- |
| `post_reactions_post_slug_idx` | `post_slug` | Fast lookup of all reactions for a post |
| `post_reactions_post_slug_reaction_idx` | `(post_slug, reaction)` | Efficient per-emoji count queries |

**RLS policies**

| Policy | Operation | Rule |
| --- | --- | --- |
| `post_reactions: public read` | `SELECT` | `USING (true)` — all rows readable |

Writes bypass RLS via the service role client. Duplicate-reaction prevention is client-side via localStorage.

**Written by:** `POST /api/post-reactions`  
**Read by:** `GET /api/post-reactions`

---

## Applying the Schema

The baseline migration is applied with the Supabase CLI:

```bash
supabase link --project-ref <your-project-ref>
npm run db:push
```

`npm run db:push` runs `supabase db push`, which applies any unapplied migrations in `supabase/migrations/` in order.

See [Supabase Setup Guide](Supabase-Setup-Guide) for the full walkthrough.

---

## Adding Migrations

If you need to alter the schema (add a column, new table, etc.):

```bash
supabase migration new <description>
# Edit supabase/migrations/<timestamp>_<description>.sql
npm run db:push
```

Commit the migration file to version control so all environments stay in sync.

---

## Related Docs

- [API Routes Reference](API-Routes-Reference)
- [Supabase Setup Guide](Supabase-Setup-Guide)
- [Environment Variables Reference](Environment-Variables-Reference)
