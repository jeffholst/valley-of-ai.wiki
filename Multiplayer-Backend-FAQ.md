# Multiplayer Backend FAQ

Valley of AI ships a **shared, app-agnostic multiplayer backend** that any static app can use to run host-led sessions (lobby → playing → ended). This page explains what it is, how to use it, and the authorization model.

## Is the multiplayer backend reusable across apps?

Yes. There is one Supabase table, one RPC, six shared API routes (plus status), and one reusable join page — all generic. An app only needs to pass its `appId`, `appName`, and `appPath` at session creation, and read/write its own game state inside opaque JSONB columns.

No app-specific API routes, tables, or migrations are required. **Do not add any.**

## What components make up the backend?

| Component | Location | Role |
| --- | --- | --- |
| Session table | [supabase/migrations/20260418213000_multiplayer_sessions.sql](../supabase/migrations/20260418213000_multiplayer_sessions.sql) | One row per game |
| Atomic player-join RPC | [supabase/migrations/20260419120000_multiplayer_sessions_fixes.sql](../supabase/migrations/20260419120000_multiplayer_sessions_fixes.sql) | `add_multiplayer_player(code, playerId, player)` — merges a single player into `players` in one statement |
| Status probe | [app/api/multiplayer/status/route.js](../app/api/multiplayer/status/route.js) | `GET` — tells clients whether the site is Supabase-configured |
| Create session | [app/api/multiplayer/sessions/route.js](../app/api/multiplayer/sessions/route.js) | `POST` — moderator creates a session |
| Read / patch session | [app/api/multiplayer/sessions/[code]/route.js](../app/api/multiplayer/sessions/[code]/route.js) | `GET` public snapshot · `PATCH` moderator-authorized JSONB patch |
| Join session | [app/api/multiplayer/sessions/[code]/players/route.js](../app/api/multiplayer/sessions/[code]/players/route.js) | `POST` — any visitor adds themselves as a player |
| Player answer/response submit | [app/api/multiplayer/sessions/[code]/answers/route.js](../app/api/multiplayer/sessions/[code]/answers/route.js) | `POST` — player submits response/answer for supported shared modes |
| Player action patch | [app/api/multiplayer/sessions/[code]/players/[playerId]/route.js](../app/api/multiplayer/sessions/[code]/players/[playerId]/route.js) | `PATCH` — player action endpoint (`submitStatements`, `vote`, `requestHint`) |
| Reusable join page | [app/join/[code]/page.jsx](../app/join/[code]/page.jsx) | Renders a name form, POSTs the player, redirects into the app with hash params |
| Code generator | [lib/multiplayer/sessionCodes.js](../lib/multiplayer/sessionCodes.js) | 6-character, unambiguous alphabet (`A-HJ-NP-Z2-9`) |

## What does the `multiplayer_sessions` row look like?

| Column | Type | Owner | Purpose |
| --- | --- | --- | --- |
| `code` | `text` (PK) | Client-generated | 4–10 uppercase code, constrained by `^[A-HJ-NP-Z2-9]{4,10}$` |
| `app_id` | `text` | App | Matches `meta.json.id` — identifies which app this session belongs to |
| `app_name` | `text` | App | Display name (used by `/join/[code]` headers) |
| `app_path` | `text` | App | `YYYY/MM/DD/<slug>` — used to redirect joiners into `/apps/<path>/index.html` |
| `moderator_id` | `text` | Moderator | Random secret held by the moderator's browser — bearer token for PATCH |
| `status` | `text` | Moderator | `lobby` · `playing` · `ended` |
| `settings` | `jsonb` | App | Free-form — whatever your lobby settings shape looks like |
| `game` | `jsonb` | App | Free-form — whatever your in-game state shape looks like |
| `players` | `jsonb` | Backend + App | Map of `playerId → { id, name, joinedAt, online, ...app-specific fields }` |
| `created_at`, `updated_at` | `timestamptz` | Database | Auto-maintained |

The backend does not inspect the contents of `settings`, `game`, or `players.*` beyond the required base fields. Every app can model its game state however it likes.

## How do I create a session from an app?

The moderator's browser issues `POST /api/multiplayer/sessions` with:

```json
{
  "code": "GENERATED_CODE",
  "appId": "2026/04/18/team-taboo",
  "appName": "Team Taboo",
  "appPath": "2026/04/18/team-taboo",
  "moderatorId": "random-client-generated-secret",
  "settings": { "roundsTotal": 4, "roundLength": 60 }
}
```

Generate `code` with `generateSessionCode()` from [lib/multiplayer/sessionCodes.js](../lib/multiplayer/sessionCodes.js). If the server returns `409 Code already exists`, retry with a new code. On `201`, persist the `moderatorId` in `localStorage` so a refresh reconnects as the moderator.

## How do players join?

Two stages.

1. **The join page.** The moderator shares `https://<site>/join/<CODE>`. [app/join/[code]/page.jsx](../app/join/[code]/page.jsx) fetches the session, shows a name form, POSTs `{ name }` to `/api/multiplayer/sessions/:code/players`, stores the returned `playerId` in localStorage, and redirects to `/apps/<appPath>/index.html#code=<code>&pid=<playerId>&role=player`.
2. **The app.** Your app reads its `window.location.hash`, finds `role=player` + `code` + `pid`, and begins polling `/api/multiplayer/sessions/:code` as a player.

The `/join/[code]` page is fully reusable — you don't have to build a join UI for each app.

## How do moderators mutate game state?

Send `PATCH /api/multiplayer/sessions/:code` with:

```json
{
  "moderatorId": "the-secret-you-saved-at-create-time",
  "status": "playing",
  "patch": {
    "game/roundState": "playing",
    "game/currentCard": { "target": "...", "taboo": [] },
    "scores/A": 3
  }
}
```

Patch keys are slash-delimited paths rooted at `settings`, `game`, or `players`. The handler only rewrites the JSONB columns that the patch actually touches, so an in-flight player join is not overwritten by a moderator game mutation.

Valid `status` transitions: `lobby`, `playing`, `ended` (any other value is ignored).

## How do players submit gameplay actions?

Use the shared player endpoints instead of inventing app-specific routes:

- `POST /api/multiplayer/sessions/:code/answers` with `{ playerId, guess }`
  - Used by shared answer/response flows.
  - Returns structured acceptance state (`accepted`, `alreadySubmitted`, `reason`).
- `PATCH /api/multiplayer/sessions/:code/players/:playerId` with `{ action, ...payload }`
  - Supported actions currently include:
    - `submitStatements` (three statements + lie index)
    - `vote` (round-scoped choice)
    - `requestHint` (quiz-vote mode)

These are intentionally scoped player-write endpoints. Canonical session/game transitions still go through moderator `PATCH /sessions/:code`.

## How is authorization enforced?

There is no per-user authentication. Authorization is by shared secrets:

- **Code** — knowing the session code grants read access (`GET`) and access to player-facing writes (`POST .../players`, `POST .../answers`, `PATCH .../players/:playerId`). Treat codes as semi-private; don't publish them outside your game room.
- **`moderatorId`** — the moderator secret returned at create time. Every `PATCH` must include it and the server rejects mismatches with `403`. Keep it in localStorage and never expose it in the URL.
- **Service role** — all API routes talk to Supabase via `SUPABASE_SECRET_KEY`. There is no public-read RLS policy on `multiplayer_sessions`; the browser cannot reach the table directly.

## Is there realtime sync?

No. Clients poll `GET /api/multiplayer/sessions/:code` on a ~1 Hz cadence and diff locally. This is intentional — it keeps the backend stateless and lets every client survive network blips without resubscribing. Tune the poll interval per app if you need it (Team Taboo polls ~1 Hz).

## What's the player shape?

The join endpoint writes:

```json
{
  "id": "uuid",
  "name": "Alice",
  "joinedAt": "2026-04-19T12:34:56Z",
  "online": true
}
```

Apps can add more fields (e.g. `team: 'A'`) by PATCHing `players/<id>/team` as the moderator.

## How do I keep moderator UI off a shared screen?

The backend doesn't care how the moderator's UI is structured, but the reference app (Team Taboo) uses a popup window opened with `window.open()` to hold private controls (card content, Correct/Skip/Violation buttons). Same-origin popups can reach each other's DOM directly, so popup buttons wire straight back to the moderator's mutation helpers in the opener window.

If you're building a multiplayer app where the host will screen-share, adopt the same pattern: keep every bit of private information (words, answers, correct responses) in a popup and leave the main window screen-share-safe.

## How do I reset / start over?

Two options:

- **Play again** — issue a `PATCH` that replaces `game` with a fresh initial object and resets `status` to `playing`. Players keep their records but teams/scores reset.
- **End game** — `PATCH` with `status: 'ended'` and a `game/winner` field. The join page shows "This game has already finished" and blocks new joiners.

To fully delete the session, truncate the row out-of-band (there is no public `DELETE` endpoint — by design).

## Can I use this for non-game apps?

Yes, provided the app has a host-led, session-based workflow — icebreakers, group polls, shared whiteboards, etc. The `status` enum is `lobby | playing | ended`, which is deliberately generic.

If your app needs per-player auth, long-lived accounts, or cross-session history, this backend is the wrong fit. It's designed for ephemeral rooms keyed by a share code.

## What must I not do?

- Do not add new API routes or Supabase tables for multiplayer. Use what's here.
- Do not bypass the `moderatorId` PATCH gate.
- Do not publish `moderatorId` in URLs, share text, or the `players` map.
- Do not assume realtime push — always poll.
- Do not hand-roll session codes. Use `generateSessionCode()` so codes stay unambiguous in chat.

## Reference implementation

[apps/2026/04/18/team-taboo/index.html](../apps/2026/04/18/team-taboo/index.html) is the canonical consumer. It shows the full flow: moderator create → share `/join/<code>` link → players join → moderator starts round → timed play → summary → end. Its client-side code wraps the core session endpoints in a small `get/set/update/onValue` shim that polls on an interval, keeping the rest of the app synchronous-looking.

## Related docs

- [API Routes Reference](API-Routes-Reference)
- [Database Schema Reference](Database-Schema-Reference)
- [App Shell Reference](App-Shell-Reference)
- [Supabase Setup Guide](Supabase-Setup-Guide)
