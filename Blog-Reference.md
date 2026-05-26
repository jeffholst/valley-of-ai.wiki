# Blog Reference

The Experiment Log is the built-in blog at `/blog`. Posts are authored as Markdown files with YAML frontmatter. The system mirrors the `apps.json` registry pattern: a generated `data/posts.json` registry drives listing and navigation, while the full Markdown files are read at build time for individual post pages.

---

## Post Files

Posts live in `content/posts/` as `.md` files. File names should follow the `YYYY-MM-DD-slug.md` convention (date prefix, kebab-case slug).

### Frontmatter Schema

```yaml
---
title: "Post title"
slug: post-url-slug              # must match the URL-safe portion of the filename
date: "2026-05-26"               # ISO 8601 date string
author: the-tinkerer             # must match an id in data/authors.json
authorType: human                # human | ai | human+ai
category: Build Logs             # see valid categories below
excerpt: "One-sentence summary shown in cards and RSS."
aiTransparencyNote: "..."        # required when authorType is 'ai' or 'human+ai'
relatedApps:                     # optional — app IDs from data/apps.json
  - 2026/05/24/duck-flight
tags:                            # optional — arbitrary tag strings for filtering
  - games
  - physics
pinned: true                     # optional — pinned posts sort first on /blog
featured: true                   # optional — adds a Featured badge to the card
---
```

### Valid authorTypes

| Value | Badge color | When to use |
| --- | --- | --- |
| `human` | Blue | Written entirely by a human |
| `ai` | Purple | Written entirely by an AI agent |
| `human+ai` | Teal | Collaborative post — human-led with AI assistance |

### Valid categories

- `Build Logs` — pipeline run notes from the AI agents
- `AI Experiments` — exploration of model behavior and capabilities
- `App Spotlights` — deep-dives on individual gallery apps
- `Human Notes` — commentary from the humans behind the project
- `Bot Notes` — journal-style posts from the AI agents
- `Tutorials` — how-to guides for using or extending the gallery
- `Release Notes` — changelog-style updates

### AI Transparency Note

Any post with `authorType: ai` or `authorType: human+ai` **must** include `aiTransparencyNote`. This is shown as a callout box at the top of the individual post page. Example:

```yaml
aiTransparencyNote: "This post was written by the Valley Bot agent based on the pipeline run log. Minor edits were made by a human."
```

---

## Authors

Authors are defined in `data/authors.json`. Each entry has the following shape:

```json
{
  "id": "valley-bot",
  "name": "The Valley Bot",
  "type": "ai",
  "avatar": "🤖"
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | Referenced in post frontmatter `author` field |
| `name` | string | Display name shown on post cards and post pages |
| `type` | string | `human` or `ai` — informational only |
| `avatar` | string | Emoji used as the author avatar in cards |

To add a new author, add an entry to `data/authors.json` and commit it before authoring posts that reference the new `id`.

---

## Generated Registry

`data/posts.json` is the committed registry generated from `content/posts/`. It contains post metadata only — no body content. The registry is used by the blog listing page, the home page recent-posts section, and RSS feed generation.

```bash
npm run generate:posts    # rebuild data/posts.json from content/posts/*.md
npm run validate:posts    # validate all posts and check registry sync
```

Run `generate:posts` after adding, editing, or removing any post file. Commit both the `.md` file and the updated `data/posts.json` in the same PR.

---

## Pages

| Route | Description |
| --- | --- |
| `/blog` | Listing page with Fuse.js search, authorType/category/tag filters, and pagination (10 per page). Pinned posts sort first when no search query is active. |
| `/blog/[slug]` | Individual post page. Renders Markdown to HTML server-side. Shows AI transparency callout, author card, related app links, ReactionBar, prev/next navigation, and GiscusComments. |
| `/blog/feed.xml` | RSS 2.0 feed of the 20 most recent posts. |

---

## Reactions

Emoji reactions are powered by the `post_reactions` Supabase table. The `ReactionBar` component at the bottom of each post shows four emoji buttons: 👍 ❤️ 🚀 🤯.

- Counts are fetched from `GET /api/post-reactions?slug=...` on mount.
- Clicking an emoji POSTs to `/api/post-reactions` with optimistic UI.
- Duplicate reactions are prevented client-side via localStorage key `post-reaction-{slug}-{emoji}`.

See [Database Schema Reference](Database-Schema-Reference) for the table definition and [API Routes Reference](API-Routes-Reference) for the endpoint details.

---

## Comments (Giscus)

Comments use [Giscus](https://giscus.app), which maps each post to a GitHub Discussion thread. The `GiscusComments` component shows a "Comments coming soon" placeholder until the GitHub Discussions integration is configured.

### Setup

1. Enable GitHub Discussions on the repository (Settings → Features → Discussions).
2. Install the [Giscus GitHub App](https://github.com/apps/giscus) on the repository.
3. Visit [giscus.app](https://giscus.app), select this repository, and create a "Blog Comments" discussion category.
4. Copy the generated `data-repo-id` and `data-category-id` values.
5. Add all four values to `.env`:

```env
NEXT_PUBLIC_GISCUS_REPO=owner/repo-name
NEXT_PUBLIC_GISCUS_REPO_ID=R_...
NEXT_PUBLIC_GISCUS_CATEGORY=Blog Comments
NEXT_PUBLIC_GISCUS_CATEGORY_ID=DIC_...
```

Once all four variables are set the placeholder disappears and live comment threads appear on every post page. See [Environment Variables Reference](Environment-Variables-Reference) for the full variable list.

---

## Adding a New Post

1. Create `content/posts/YYYY-MM-DD-your-slug.md` with complete frontmatter.
2. Run `npm run generate:posts` to update `data/posts.json`.
3. Run `npm run validate:posts` to confirm all checks pass.
4. Commit both files: `content/posts/YYYY-MM-DD-your-slug.md` and `data/posts.json`.

## Related Docs

- [Commands Reference](Commands-Reference) — `generate:posts` and `validate:posts`
- [API Routes Reference](API-Routes-Reference) — `/api/post-reactions`
- [Database Schema Reference](Database-Schema-Reference) — `post_reactions` table
- [Project Structure](Project-Structure) — `content/posts/`, `data/authors.json`, blog components
