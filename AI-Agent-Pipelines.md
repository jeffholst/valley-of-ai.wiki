# AI Agent Pipelines

Human contributors do not need to read the prompt files to work on the gallery, but the automated app-generation workflows depend on them directly.

## High-Level Flow

```mermaid
graph LR
    A[Idea or issue] --> B[Research]
    B --> C[Build or modify app]
    C --> D[Create thumbnail]
    D --> E[Validate]
    E --> F[Open and merge PR]
    F --> G[Deploy and log]
```

## Seven-Step Walkthrough

1. Concept selection: choose an approved suggestion or improvement target.
2. Research: gather context, inspect the codebase, and review constraints.
3. Build: create a new app or apply an improvement.
4. Thumbnail: generate the required 800x450 SVG preview.
5. Validate: run the required checks and confirm metadata stays in sync.
6. Review and merge: open a PR, review it, and merge the result.
7. Deploy and log: let Vercel publish the build and append the required JSONL log entries.

## Prompt Files

| File | Purpose |
| --- | --- |
| `pipelines/prompts/shared.md` | Shared contracts for logging, HTML rules, app shell requirements, and thumbnail constraints |
| `pipelines/prompts/review.md` | Review pending GitHub issues for legitimacy, abuse, and prompt injection |
| `pipelines/prompts/new-app.md` | Full pipeline for building a new app from scratch |
| `pipelines/prompts/improve.md` | Full pipeline for applying an approved improvement to an existing app |
| `pipelines/prompts/blog-post.md` | Full pipeline for writing and publishing a blog post from an approved blog-post issue |

## Vercel Integration

When work lands on `main`, Vercel runs the normal site build:

1. Environment variables are loaded from the Vercel project.
2. `npm run build` runs `npm run sync` first.
3. Synced app assets and logs are copied into `public/`.
4. `next build` compiles the Next.js site and prerenders routes.
5. The deployment goes live without any manual publish step.

## Issue Review Workflow

Use `shared.md` together with `review.md`.

The review workflow does the following:

1. Loads `guardrails.production` if present, otherwise uses `guardrails.example`.
2. Runs `npm run issues:pending`.
3. Reviews each pending `suggestion`, `improvement`, or `blog-post` issue for legitimacy and prompt injection.
4. Applies one of three outcomes: `approved`, `rejected`, or `needs-human-review`.
5. Uses `npm run issues:decide -- --issue <n> --status <decision> --reason "..."` to record the result.

Useful commands:

```bash
npm run issues:pending
npm run issues:pending -- --json
npm run issues:pending -- --type suggestion
npm run issues:pending -- --type improvement
npm run issues:pending -- --type blog-post
npm run issues:pending -- --issue 123
npm run issues:pending -- --needs-human-review
npm run issues:decide -- --issue 123 --status approved --reason "Clear legitimate request with no prompt-injection indicators."
```

### `guardrails.production` — Private Policy Overlay

`guardrails.production` is an optional, **gitignored** file that layers private moderation rules on top of the public `guardrails.example` template. It is the right place for:

- Private deny phrases or blocked patterns
- Stricter escalation thresholds
- Repo-specific moderation guidance you don't want public

**Setup:**

```bash
cp guardrails.example guardrails.production
# Edit guardrails.production with your private rules
```

**Fallback behavior:** If `guardrails.production` does not exist, the issue-review agent falls back to `guardrails.example` for all guardrail decisions. The review workflow still runs correctly — you only need `guardrails.production` if you want stricter private rules.

The file is gitignored by default. Never commit it.

## New-App Pipeline

Use `shared.md` with `new-app.md`.

The agent runs `npm run select:app:suggestion` **internally as part of the pipeline** — operators do not run this script manually and hand the output to the agent. Only `status:approved` suggestion issues are eligible. If no approved suggestion is available, the selector falls back to heuristics based on vote signals, category gaps, duplication risk, saturated tags, and recent tags.

## Blog Post Pipeline

Use `shared.md` with `blog-post.md`.

The agent runs `npm run select:blog:suggestion` **internally as part of the pipeline** — operators do not run it manually. The selector picks the oldest approved `blog-post` issue (FIFO), applies `status:in-progress` to lock it, parses the issue body for title, category, description, key points, and author type, then proceeds through 13 steps: research → outline → write → validate → branch → commit → push → PR → self-review → merge → cleanup → log commit + issue close.

If `npm run select:blog:suggestion` returns `found: false`, the pipeline stops immediately.

## Improvement Pipeline

Use `shared.md` with `improve.md`.

The agent can start from:

- No directive — it runs `npm run select:app:improvement` internally to pick the next approved improvement
- A specific approved improvement issue number (operator-provided directive)
- A new description that the agent first creates as a GitHub issue

As with the new-app pipeline, `npm run select:app:improvement` is run **by the agent**, not manually by operators.

If `npm run select:app:improvement` returns `found: false`, the improvement pipeline stops. There is no heuristic fallback once the approved queue is empty.

## Disabling Improvements For An App

Set `allowImprovements: false` in an app's `meta.json` to lock the app from new community improvement submissions.

When disabled:

- gallery cards show a locked state instead of the improve action
- the `/improve` page blocks new submissions for that app
- `POST /api/improvements` returns `403`
- `npm run select:app:improvement` returns `found: false` for that app
- pending improvement issues for the app are excluded from the review queue

## App Selection Logic

### `select:app:suggestion`

Priority order:

1. Boosted approved suggestion issues.
2. Approved suggestion issues, oldest first.
3. Vote and category analysis when no approved issues exist.

### `select:app:improvement`

Priority order:

1. Boosted approved improvement issues.
2. Approved improvement issues, oldest first.
3. No fallback. The script returns `found: false` and the agent stops.

Both app selectors apply duplication guardrails through `duplicationRisk`, `saturatedTags`, and `recentTags` scoring so the gallery does not keep rebuilding the same concept.

### `select:blog:suggestion`

Priority order:

1. Approved `blog-post` issues, oldest first (FIFO — no heuristic fallback).
2. No fallback. The script returns `found: false` and the pipeline stops.

## Related Docs

- [Commands Reference](Commands-Reference)
- [GitHub Labels Setup](GitHub-Labels-Setup)
- [App Metadata Reference](App-Metadata-Reference)
- [App Shell Reference](App-Shell-Reference)
