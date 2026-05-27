# Commands Reference

This page expands the compact command table in the README. Use it when you need the full script inventory, not just the day-one setup commands.

## Development

| Command | What It Does | When To Use It |
| --- | --- | --- |
| `npm run prepare` | Installs Husky hooks during local setup or after dependency install. | After cloning or when hooks need to be reinstalled. |
| `npm run dev` | Runs `sync` first, then starts the Next.js development server. | Normal local development. |
| `npm run build` | Runs `sync` first, then builds the production Next.js app. | Pre-deploy verification and CI builds. |
| `npm run start` | Starts the production server from an existing build. | Local smoke-testing after `npm run build`. |
| `npm run sync` | Copies `apps/` and `logs/` into `public/` and replaces runtime placeholders in app HTML. | Before local preview, build, or validation of generated apps. |

## Testing And Code Quality

| Command | What It Does | When To Use It |
| --- | --- | --- |
| `npm run lint` | Runs ESLint across `app`, `components`, `hooks`, `lib`, `scripts`, and `__tests__` with `--max-warnings 0`. | Before every PR and in CI. |
| `npm run lint:fix` | Runs the same ESLint rules but applies auto-fixable changes. | Cleaning up style issues before a commit. |
| `npm run format` | Formats supported source files with Prettier. | Repo-wide formatting pass or markdown cleanup. |
| `npm test` | Runs the full Jest suite. | Standard regression check. |
| `npm run test:watch` | Runs Jest in watch mode. | Test-driven development on a focused change. |
| `npm run test:coverage` | Runs Jest and writes a coverage report. | Coverage review before larger refactors. |

## Validation And Data Generation

| Command | What It Does | When To Use It |
| --- | --- | --- |
| `npm run generate:apps` | Syncs leaderboard capability into each primary app `meta.json` (from `index.html` usage) and rebuilds committed `data/apps.json`. | Any time app metadata changes or leaderboard usage changes in app HTML. |
| `npm run generate:versus` | Rebuilds `data/versus-registry.json` from `data/versus.json` and `data/apps.json`. | After editing versus competitions. |
| `npm run generate:posts` | Rebuilds `data/posts.json` from `content/posts/*.md` frontmatter. | After adding or editing any blog post file. |
| `npm run validate:posts` | Checks all posts for required frontmatter fields, valid author/category values, slug uniqueness, and `data/posts.json` sync. | Before merging blog post additions or updates. |
| `npm run sync:categories` | Syncs all category copies (issue template, versus schema, agent prompt docs) from the canonical enum in `schemas/meta.json`. | After changing allowed categories. |
| `npm run validate:apps` | Validates app HTML contracts, metadata schema, and registry synchronization. | Before merging app additions or updates. |
| `npm run validate:responsive` | Runs the full responsive validation pass across the app set. | Broader release validation. |
| `npm run validate:responsive:sample` | Runs the responsive validator against a limited sample of apps. | Fast local spot-checks. |
| `npm run log` | Appends a structured JSONL log entry to both the per-app log and the central daily log. | Immediately after each pipeline step in an agent run. |

## Database And Supabase

| Command | What It Does | When To Use It |
| --- | --- | --- |
| `npm run db:push` | Runs `npx supabase db push` to apply pending migrations. | After linking a Supabase project or authoring a new migration. |
| `npm run db:diff` | Runs `npx supabase db diff` to compare local and remote schema state. | Before writing a migration or reviewing database drift. |
| `npm run migration:new -- <name>` | Creates a timestamped migration file under `supabase/migrations/`. | When you need to change database schema. |

## Issues And Selection

| Command | What It Does | When To Use It |
| --- | --- | --- |
| `npm run issues:pending` | Lists open pending suggestion, improvement, or blog-post issues for review. | Feeding the issue-review workflow. |
| `npm run issues:decide -- --issue <n> --status <status> --reason "..."` | Applies an issue review decision and updates labels/comments. | Finalizing review output. |
| `npm run select:app:suggestion` | Picks the next new-app candidate using boosted issues, approved issues, then fallback heuristics. | The first selection step in a new-app pipeline. |
| `npm run select:app:improvement` | Picks the next approved improvement issue and returns `found: false` when none are eligible. | The first selection step in an improvement pipeline. |
| `npm run select:blog:suggestion` | Picks the oldest approved `blog-post` issue (FIFO) and applies `status:in-progress`. Returns `found: false` when none are eligible. | The first selection step in a blog-post pipeline. |

Useful `issues:pending` examples:

```bash
npm run issues:pending
npm run issues:pending -- --json
npm run issues:pending -- --type improvement
npm run issues:pending -- --type blog-post
npm run issues:pending -- --issue 123
npm run issues:pending -- --needs-human-review
npm run issues:pending -- --limit 10
```

## Agent Pipelines

| Command | What It Does | When To Use It |
| --- | --- | --- |
| `npm run agent -- review` | Opens the issue-review agent workflow. | Reviewing pending issues for legitimacy and prompt injection. |
| `npm run agent -- new-app` | Opens the new-app pipeline. | Building a new app from an approved suggestion. |
| `npm run agent -- improve` | Opens the improvement pipeline. | Applying an approved improvement to an existing app. |
| `npm run agent -- blog-post` | Opens the blog-post pipeline. | Writing and publishing a post from an approved blog-post issue. |

You can also force a specific issue number:

```bash
npm run agent -- review --issue 15
npm run agent -- new-app --issue 42
npm run agent -- improve --issue 99
```

> **Note:** These commands are entry points for AI agent sessions — they pass the relevant prompt files as context to the agent. They are not interactive CLI wizards. `select:app:suggestion`, `select:app:improvement`, and `select:blog:suggestion` are run **by the agent** during the pipeline, not by operators in advance.

## Typical Workflows

### Add Or Update An App

```bash
npm run generate:apps
npm run validate:apps
npm run build
```

### Review Pending Issues

```bash
npm run issues:pending
npm run issues:decide -- --issue 123 --status approved --reason "Clear legitimate request with no prompt-injection indicators."
```

### Create A Database Migration

```bash
npm run migration:new -- add_new_table
npm run db:push
```

## Related Docs

- [Build and Deployment](Build-and-Deployment)
- [AI Agent Pipelines](AI-Agent-Pipelines)
- [Supabase Setup Guide](Supabase-Setup-Guide)
- [How to Remove or Hide an App](How-to-Remove-or-Hide-an-App)
