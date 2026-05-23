# App Metadata Reference

Every generated app ships with a `meta.json` file. This metadata feeds the gallery, app detail pages, versus registry generation, logging context, and improvement history.

## Example

```json
{
  "id": "memory-match",
  "name": "Memory Match",
  "shortDescription": "Card matching game with 3D animations",
  "category": "Games",
  "tags": ["game", "memory", "animation"],
  "thumbnail": "thumbnail.svg",
  "homepagePath": "index.html",
  "inputMode": "responsive",
  "createdAt": "2026-03-06T21:30:00Z",
  "status": "active",
  "visible": true,
  "allowImprovements": true,
  "leaderboard": true,
  "maxScore": 999999,
  "suggestion": {
    "issueNumber": 42,
    "issueUrl": "https://github.com/owner/valley-of-ai/issues/42",
    "prompt": "A card memory matching game with smooth flip animations.",
    "requestor": "@jane"
  },
  "generation": {
    "agentName": "Claude Code",
    "llmModel": "claude-sonnet-4-6",
    "startTime": "2026-03-06T21:30:00Z",
    "endTime": "2026-03-06T21:35:00Z",
    "totalTokensIn": 6000,
    "totalTokensOut": 4500,
    "runId": "run-20260306T213000Z-a1b2c3",
    "notes": "Classic memory card game with CSS 3D animations."
  },
  "improvements": [
    {
      "issueNumber": 99,
      "issueUrl": "https://github.com/owner/valley-of-ai/issues/99",
      "description": "Added hard difficulty mode with shorter flip time",
      "requestor": "@bob",
      "implementedAt": "2026-03-20T10:00:00Z",
      "agentName": "Claude Code",
      "llmModel": "claude-sonnet-4-6"
    }
  ]
}
```

## Field Guide

| Field | Meaning |
| --- | --- |
| `id` | Stable app slug used in generated paths and registries |
| `name` | Human-readable app name shown in the gallery |
| `shortDescription` | Compact summary shown in cards and metadata |
| `category` | High-level grouping used by filters and discovery pages |
| `tags` | Lower-level descriptors used for search and selection heuristics |
| `thumbnail` | Relative path to the SVG preview image |
| `homepagePath` | Relative path to the self-contained app entry point |
| `inputMode` | Primary interaction mode, such as `mouse`, `keyboard`, or touch-oriented controls |
| `createdAt` | ISO timestamp for when the app was generated |
| `status` | Current app status in the registry |
| `visible` | Optional flag that hides the app from the gallery when set to `false` |
| `allowImprovements` | Optional flag that locks new improvement submissions when set to `false` |
| `leaderboard` | Whether the app supports leaderboard UI/features in the shared shell |
| `maxScore` | Optional score ceiling used by the leaderboard API for games |
| `suggestion` | Optional record of the GitHub issue that led to the app |
| `generation` | Agent, model, timing, token, and note metadata for the build run |
| `improvements` | Optional list of approved improvements applied after the original build |

## Notes

- Votes are stored in Supabase, not in `meta.json`.
- `suggestion` is only present when the app came from a community issue.
- `visible` defaults to `true`; use `false` to hide an app without deleting it.
- `allowImprovements` defaults to `true`; use `false` to lock the app from new improvement requests.
- `leaderboard` defaults to `false` in schema, then is auto-synced by `npm run generate:apps` by scanning each app's `index.html`.

## The `improvements` Array

`improvements` is an append-only history of all approved improvements applied after the original build.

**It is populated automatically** by the improvement pipeline (`pipelines/prompts/improve.md`) — the AI agent adds a new entry after implementing a change. You do not need to edit this array manually during a normal improvement run.

Manual edits are valid (e.g. to correct a typo or backfill a missing entry), but the entry must conform to the schema: `issueNumber`, `issueUrl`, `description`, `requestor`, `implementedAt` (ISO 8601), `agentName`, and `llmModel` are all required.

The `requestor` field is a display string. By convention it is the GitHub username of the person who submitted the improvement request, but the API does not validate or enforce this — any non-empty string is accepted.

## The `maxScore` Field

`maxScore` sets the ceiling for leaderboard score submissions. It enforces the following chain:

1. Set `maxScore` in the app's `meta.json`
2. Run `npm run generate:apps` — this copies `maxScore` into `data/apps.json`
3. `POST /api/scores` reads `appEntry.maxScore` from `apps.json` at request time and rejects any submission where `score > maxScore` with a `400` error

Without `maxScore`, the API accepts any non-negative integer score.

After changing `maxScore`, always run `npm run generate:apps` and commit the updated `data/apps.json`.

## The `leaderboard` Field

`leaderboard` controls leaderboard capability presentation in shared surfaces (for example, whether the app-shell 🏆 header button appears).

You generally should not hand-edit this field. The source of truth is leaderboard usage in `index.html`, and `npm run generate:apps` syncs `meta.json` + `data/apps.json` accordingly.

## Related Docs

- [AI Agent Pipelines](AI-Agent-Pipelines)
- [App Shell Reference](App-Shell-Reference)
- [API Routes Reference](API-Routes-Reference)
- [Build and Deployment](Build-and-Deployment)
- [Commands Reference](Commands-Reference)
- [How to Remove or Hide an App](How-to-Remove-or-Hide-an-App)
