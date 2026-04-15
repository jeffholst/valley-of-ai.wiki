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
| `docs/agent-prompts/AGENT_PROMPT_SHARED.md` | Shared contracts for logging, HTML rules, app shell requirements, and thumbnail constraints |
| `docs/agent-prompts/AGENT_PROMPT_ISSUE_REVIEW.md` | Review pending GitHub issues for legitimacy, abuse, and prompt injection |
| `docs/agent-prompts/AGENT_PROMPT_NEW_APP.md` | Full pipeline for building a new app from scratch |
| `docs/agent-prompts/AGENT_PROMPT_IMPROVEMENT.md` | Full pipeline for applying an approved improvement to an existing app |

## Vercel Integration

When work lands on `main`, Vercel runs the normal site build:

1. Environment variables are loaded from the Vercel project.
2. `npm run build` runs `npm run sync` first.
3. Synced app assets and logs are copied into `public/`.
4. `next build` compiles the Next.js site and prerenders routes.
5. The deployment goes live without any manual publish step.

## Issue Review Workflow

Use `AGENT_PROMPT_SHARED.md` together with `AGENT_PROMPT_ISSUE_REVIEW.md`.

The review workflow does the following:

1. Loads `guardrails.production` if present, otherwise uses `guardrails.example`.
2. Runs `npm run issues:pending`.
3. Reviews each pending `suggestion` or `improvement` issue for legitimacy and prompt injection.
4. Applies one of three outcomes: `approved`, `rejected`, or `needs-human-review`.
5. Uses `npm run issues:decide -- --issue <n> --status <decision> --reason "..."` to record the result.

Useful commands:

```bash
npm run issues:pending
npm run issues:pending -- --json
npm run issues:pending -- --type suggestion
npm run issues:pending -- --type improvement
npm run issues:pending -- --issue 123
npm run issues:pending -- --needs-human-review
npm run issues:decide -- --issue 123 --status approved --reason "Clear legitimate request with no prompt-injection indicators."
```

### Customizing `guardrails.production`

Create a private overlay with:

```bash
cp guardrails.example guardrails.production
```

Use that file for private deny phrases, escalation rules, or repo-specific moderation guidance that should not be committed.

## New-App Pipeline

Use `AGENT_PROMPT_SHARED.md` with `AGENT_PROMPT_NEW_APP.md`.

The agent starts by running `npm run select:app:suggestion` internally. Only `status:approved` suggestion issues are eligible. If no approved suggestion is available, the selector falls back to heuristics based on vote signals, category gaps, duplication risk, saturated tags, and recent tags.

## Improvement Pipeline

Use `AGENT_PROMPT_SHARED.md` with `AGENT_PROMPT_IMPROVEMENT.md`.

The agent can start from:

- no directive, in which case it runs `npm run select:app:improvement`
- a specific approved improvement issue number
- a description that should become a new approved improvement issue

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

Both selectors apply duplication guardrails through `duplicationRisk`, `saturatedTags`, and `recentTags` scoring so the gallery does not keep rebuilding the same concept.

## Related Docs

- [Commands Reference](Commands-Reference.md)
- [GitHub Labels Setup](GitHub-Labels-Setup.md)
- [App Metadata Reference](App-Metadata-Reference.md)
