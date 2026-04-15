Supabase is used for three things: **app voting** (thumbs up/down on gallery cards),
**versus voting** (pick-the-winner on model comparison pages), and **leaderboard scores**
(high scores for games).

---

## 1. Create a Supabase Project

1. Go to [supabase.com](https://supabase.com) and sign in
2. Click **New project**
3. Choose a name, region, and database password (save this — you'll need it in Step 3)
4. Wait ~2 minutes for the project to provision
5. Note your **Project Ref** from the project URL: `https://supabase.com/dashboard/project/<ref>`

---

## 2. Install the Supabase CLI

```bash
# macOS
brew install supabase/tap/supabase

# npm (cross-platform)
npm install -g supabase
```

The `npm run db:*` scripts in this repo already use `npx supabase`, so a global install is optional if you only plan to use the project scripts.

Authenticate with your Supabase account:

```bash
supabase login
```

---

## 3. Link and Apply the Baseline Migration

From the project root:

```bash
supabase link --project-ref <your-project-ref>
npm run db:push
```

`supabase link` will prompt for the database password you set in Step 1.
`db:push` applies `supabase/migrations/20260416000000_baseline.sql`, which creates:

| Table               | Purpose                                                    |
| ------------------- | ---------------------------------------------------------- |
| `app_votes`         | Thumbs-up / thumbs-down votes for gallery apps             |
| `versus_votes`      | Pick-the-winner votes for model comparison competitions    |
| `leaderboard_scores`| High scores submitted from in-app game leaderboards        |

All tables have Row Level Security enabled with public read + insert policies (anonymous
voting and scoring tracked client-side via localStorage / sessionStorage).

---

## 4. Get Your API Keys

In your Supabase dashboard: **Settings → API**

| Key                  | Where to copy it                                          |
| -------------------- | --------------------------------------------------------- |
| **Project URL**      | `https://your-project-ref.supabase.co`                    |
| **service_role key** | Under "Project API keys" — the `service_role` (secret) key |

> Use the `service_role` key, **not** the `anon` key — all Supabase calls go through
> Next.js API routes (server-side only) and never reach the browser.

---

## 5. Add Keys to Your Environment

In `.env` (local dev):

```env
SUPABASE_URL=https://your-project-ref.supabase.co
SUPABASE_SECRET_KEY=your-service-role-key-here
```

In **Vercel** (production): Settings → Environment Variables → add both keys.
See [Vercel Environment Setup](https://github.com/jeffholst/valley-of-ai/wiki/Vercel-Environment-Setup) for step-by-step instructions.

---

## 6. Verify It Works

Start the dev server and open the gallery. Click a thumbs-up on any app — the count
should increment. In Supabase, go to **Table Editor → app_votes** and confirm a row was inserted.

For versus voting, open any `/versus/<id>` page and cast a vote — check **Table Editor → versus_votes**.

For leaderboard scores, complete a game and submit a score — check **Table Editor → leaderboard_scores**.

---

## Adding Future Migrations

```bash
npm run migration:new <name>   # creates supabase/migrations/<timestamp>_<name>.sql
# edit the file, then:
npm run db:push
```

| Command                 | Description                                     |
| ----------------------- | ----------------------------------------------- |
| `npm run db:push`       | Apply pending migrations to the remote database |
| `npm run db:diff`       | Show schema diff between local and remote       |
| `npm run migration:new` | Scaffold a new timestamped migration file       |

---

## Notes

- **No auth required** — voting and scoring are anonymous. The app uses `localStorage` /
  `sessionStorage` to prevent duplicate submissions from the same browser; the database
  itself does not enforce per-user uniqueness.
- The `.supabase/` directory created by `supabase link` is git-ignored — it holds local
  connection metadata only.
- If you need to reset data, truncate the tables:
  ```sql
  truncate public.app_votes;
  truncate public.versus_votes;
  truncate public.leaderboard_scores;
  ```
