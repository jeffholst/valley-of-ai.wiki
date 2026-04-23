# App Shell Reference

Every app in the gallery includes a shared shell that injects a consistent header, footer, theme toggle, voting buttons, and leaderboard UI — without the app needing to implement any of it. The shell is a single self-contained IIFE:

```
apps/shared/app-shell.js
```

Configuration is loaded at runtime from:

```
apps/shared/shell-config.json   ← placeholders replaced at build time by sync-public-content.mjs
```

---

## What the Shell Injects

When `app-shell.js` loads, it:

1. Reads configuration from `shell-config.json` and the page's `<meta>` tags
2. Injects a **header** with: home link, theme toggle button, "Learn" link, "Improve" button, leaderboard button (when leaderboard support is enabled for the app), and vote buttons
3. Injects a **footer** with social links (GitHub, X, Facebook, Instagram, Discord)
4. Applies the saved theme (`localStorage` key `theme`) or falls back to the system preference
5. Exposes global APIs on `window` for apps to call

The shell is loaded via a `<script defer>` tag that every app must include. See the [Required HTML Tags](#required-html-tags) section for the full contract.

---

## Required HTML Tags

Every app's `index.html` must include these tags in `<head>`. They provide the shell with app identity and branding without hard-coding URLs.

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=__GA_MEASUREMENT_ID__"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag() { dataLayer.push(arguments); }
  gtag('js', new Date());
  gtag('config', '__GA_MEASUREMENT_ID__');
</script>

<!-- Site branding (replaced at build time) -->
<meta name="voa-main-site-url"      content="__MAIN_SITE_URL__" />
<meta name="voa-main-site-name"     content="__MAIN_SITE_NAME__" />
<meta name="voa-github-url"         content="__GITHUB_URL__" />
<meta name="voa-social-x-url"       content="__SOCIAL_X_URL__" />
<meta name="voa-social-facebook-url" content="__SOCIAL_FACEBOOK_URL__" />
<meta name="voa-social-instagram-url" content="__SOCIAL_INSTAGRAM_URL__" />

<!-- App identity (set the real path — not a placeholder) -->
<meta name="application-name" content="My App Name" />
<meta name="voa-app-id"       content="YYYY/MM/DD/my-app-id" />

<!-- Shell script -->
<script src="/apps/shared/app-shell.js" defer></script>
```

**Rules:**
- `__PLACEHOLDER__` values stay as-is — `sync-public-content.mjs` replaces them at build/sync time
- `voa-app-id` must be the actual path (e.g. `2026/04/14/missile-command-modern`), not a placeholder
- `application-name` must match the app's title (used in share dialogs and leaderboard headers)

---

## shell-config.json

This file lives alongside `app-shell.js` and is fetched at runtime by every app. It contains the same branding values as the meta tags, but serves as a fallback when meta tags are missing or haven't been replaced yet (e.g. during local development without a full sync).

**Source file** (`apps/shared/shell-config.json`):

```json
{
  "mainSiteUrl":       "__MAIN_SITE_URL__",
  "mainSiteName":      "__MAIN_SITE_NAME__",
  "socialXUrl":        "__SOCIAL_X_URL__",
  "socialFacebookUrl": "__SOCIAL_FACEBOOK_URL__",
  "socialInstagramUrl":"__SOCIAL_INSTAGRAM_URL__",
  "socialDiscordUrl":  "__SOCIAL_DISCORD_URL__",
  "turnstileSiteKey":  "__TURNSTILE_SITE_KEY__",
  "storagePrefix":     "__STORAGE_PREFIX__"
}
```

**Placeholder → environment variable mapping** (replaced by `sync-public-content.mjs`):

| Placeholder | Environment variable |
| --- | --- |
| `__MAIN_SITE_URL__` | `NEXT_PUBLIC_MAIN_SITE_URL` |
| `__MAIN_SITE_NAME__` | `NEXT_PUBLIC_SITE_NAME` |
| `__SOCIAL_X_URL__` | `NEXT_PUBLIC_SOCIAL_X_URL` |
| `__SOCIAL_FACEBOOK_URL__` | `NEXT_PUBLIC_SOCIAL_FACEBOOK_URL` |
| `__SOCIAL_INSTAGRAM_URL__` | `NEXT_PUBLIC_SOCIAL_INSTAGRAM_URL` |
| `__SOCIAL_DISCORD_URL__` | `NEXT_PUBLIC_SOCIAL_DISCORD_URL` |
| `__TURNSTILE_SITE_KEY__` | `NEXT_PUBLIC_TURNSTILE_SITE_KEY` |
| `__STORAGE_PREFIX__` | `NEXT_PUBLIC_STORAGE_PREFIX` |

The sync runs automatically before `npm run dev` and `npm run build`. You can also run it manually with `npm run sync`.

---

## Config Resolution Priority

The shell resolves values in this order, taking the first non-placeholder value:

1. HTML `<meta>` tag on the page (e.g. `voa-main-site-url`)
2. `shell-config.json` field
3. Hard-coded default (empty string)

This means: if an app's `<meta>` tags haven't been replaced by sync (e.g. in a raw `apps/` source view), the shell falls back to `shell-config.json`. In a fully synced deployment both sources are replaced and agree.

---

## Global Window APIs

The shell exposes three APIs that game and app authors can call from their own JavaScript.

---

### `window.voaShare(options?)`

Opens the share modal for the current app. Displays a copyable URL and social share links.

```js
// Call with no arguments — uses the current page URL
window.voaShare();

// Or pass a custom URL and title
window.voaShare({ url: 'https://example.com', title: 'My App' });
```

The modal includes a "Copy link" button and social share links (X, Facebook). The shell resolves the correct share URL from the `voa-app-id` meta tag.

---

### `window.voaLeaderboard`

An object with two methods for leaderboard-enabled apps.

#### `.submit(score)`

Opens the leaderboard submission modal pre-filled with the player's final score.

```js
// Call this at game-over
if (window.voaLeaderboard) {
  window.voaLeaderboard.submit(finalScore);
}
```

**Prerequisites:**
- The app's `meta.json` should have `"leaderboard": true` (synced automatically by `npm run generate:apps` based on `index.html` leaderboard usage)
- The app must be in a production environment with Supabase and Turnstile configured

The modal asks the player for their name, verifies with Cloudflare Turnstile (in production), submits the score to `/api/scores`, and displays the updated top-10 leaderboard.

**Always guard with `if (window.voaLeaderboard)`** — the object is only present when the shell has fully loaded.

### Leaderboard Button Visibility

The shell decides whether to show the 🏆 header button in this order:

1. `<html data-voa-has-leaderboard="true|false">` override, if present
2. `<meta name="voa-app-leaderboard" content="true|false">` override, if present
3. The app's sibling `meta.json` `leaderboard` boolean
4. Legacy fallback: inline script detection of `window.voaLeaderboard.submit(...)`/`.show(...)`

`maxScore` still controls score validation in `POST /api/scores`, but it no longer controls whether the header trophy button appears.

#### `.show()`

Opens the leaderboard viewer modal without submitting a score (read-only).

```js
window.voaLeaderboard.show();
```

Useful for a "View Leaderboard" button in the game UI.

---

### `window.toggleTheme()`

Toggles between dark and light mode. Persists the preference to `localStorage` under the key `theme`.

```js
window.toggleTheme();
```

The shell injects a theme toggle button in the header that calls this automatically. Apps can call it directly if they want an in-app toggle.

---

## Theme CSS Variables

The shell injects these CSS custom properties into every app. Use them in your app's CSS instead of hard-coded colours to support both dark and light modes:

```css
:root {
  --bg:      #0f172a;
  --text:    #f9fafb;
  --surface: #1e293b;
}
[data-theme='light'] {
  --bg:      #ffffff;
  --text:    #1f2937;
  --surface: #f3f4f6;
}
```

The `data-theme` attribute is set on `<html>` by the shell and updated when `toggleTheme()` is called.

---

## localStorage Keys

The shell uses prefixed localStorage keys to avoid collisions when multiple instances run on the same domain. The prefix is set by `NEXT_PUBLIC_STORAGE_PREFIX` (default: `app`).

| Key | Purpose |
| --- | --- |
| `{prefix}_votes_v2` | JSON object mapping `appId → { type, ts }` |
| `{prefix}_voted_apps` | Legacy upvote-only map (migrated automatically) |
| `{prefix}_versus_votes` | JSON object mapping `versusId → votedAppId` |
| `theme` | `"light"` or `"dark"` (no prefix) |

---

## Related Docs

- [Build and Deployment](Build-and-Deployment)
- [Environment Variables Reference](Environment-Variables-Reference)
- [App Metadata Reference](App-Metadata-Reference)
- [API Routes Reference](API-Routes-Reference)
