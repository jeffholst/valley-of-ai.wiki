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
  "inputMode": "mouse",
  "createdAt": "2026-03-06T21:30:00Z",
  "status": "active",
  "visible": true,
  "allowImprovements": true,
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
| `maxScore` | Optional score ceiling used by the leaderboard API for games |
| `suggestion` | Optional record of the GitHub issue that led to the app |
| `generation` | Agent, model, timing, token, and note metadata for the build run |
| `improvements` | Optional list of approved improvements applied after the original build |

## Notes

- Votes are stored in Supabase, not in `meta.json`.
- `suggestion` is only present when the app came from a community issue.
- `improvements` grows over time as approved improvements are implemented.
- `visible` defaults to `true`; use `false` to hide an app without deleting it.
- `allowImprovements` defaults to `true`; use `false` to lock the app from new improvement requests.
- `maxScore` should be set for games that submit leaderboard scores so the API can reject unrealistic values.

## Related Docs

- [AI Agent Pipelines](AI-Agent-Pipelines.md)
- [Build and Deployment](Build-and-Deployment.md)
- [Commands Reference](Commands-Reference.md)
