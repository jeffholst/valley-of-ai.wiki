# Build and Deployment

This project commits its generated registries on purpose. The build is only safe when those committed data files are up to date.

## Registry Workflow

`data/apps.json` is a committed registry, not a throwaway build artifact. Whenever any app `meta.json` file changes, regenerate the registry and commit the updated JSON in the same PR.

If you add or edit versus competitions, do the same for `data/versus-registry.json`.

## Build Pipeline

```mermaid
flowchart LR
  A[npm run build] --> B[npm run sync]
  B --> C[Copy apps/ and logs/ into public/]
  C --> D[Replace app-shell placeholders]
  D --> E[next build]
  E --> F[Static routes and app output ready for deploy]
```

`npm run build` always runs the sync step first. That keeps the generated app assets and logs aligned with what Next.js will serve.

## Recommended Local Verification

Run these commands after adding or changing an app:

```bash
npm run generate:apps
npm run validate:apps
npm run build
```

For a full local smoke test before pushing:

```bash
npm run lint
npm test
npm run build
npm run start
```

## Vercel Deployment

1. Push the repository to GitHub.
2. Import the repository into Vercel.
3. Add the required environment variables from [Environment Variables Reference](Environment-Variables-Reference.md).
4. Let Vercel run the default build command: `npm run build`.
5. Redeploy after any environment-variable change.

The repo is already structured for the root directory to be auto-detected. No custom build pipeline is required beyond the environment variables.

## Skip-Deploy Convention

The repository uses a Vercel `ignoreCommand` convention to skip unnecessary deploys when the commit message contains `[skip deploy]`.

Example:

```bash
git commit -m "docs: update wiki cross-links [skip deploy]"
```

That pattern is useful for documentation-only changes and for app-generation commits that should not trigger a site deploy yet.

## Sync Pipeline & Placeholder Replacement

The sync step (`scripts/sync-public-content.mjs`) is what transforms raw app source files into deployable assets. It runs automatically as part of `npm run dev` and `npm run build`, and can be run manually with `npm run sync`.

**What sync does:**

1. Deletes `public/apps/` and `public/logs/` (clean slate)
2. Recursively copies `apps/` → `public/apps/` and `logs/` → `public/logs/`
3. For every `.html` file and `shell-config.json`, replaces `__PLACEHOLDER__` tokens with real values from the environment

**File types processed:**

| File type | Placeholder replacement | Behavior |
| --- | --- | --- |
| `.html` | Yes | Read, replace, write |
| `shell-config.json` | Yes | Read, replace, write |
| All other files (`meta.json`, `thumbnail.svg`, `log.jsonl`, etc.) | No | Copied as-is |

**Placeholder → environment variable mapping:**

| Placeholder | Environment variable |
| --- | --- |
| `__GA_MEASUREMENT_ID__` | `NEXT_PUBLIC_GA_MEASUREMENT_ID` |
| `__MAIN_SITE_URL__` | `NEXT_PUBLIC_MAIN_SITE_URL` |
| `__MAIN_SITE_NAME__` | `NEXT_PUBLIC_SITE_NAME` |
| `__GITHUB_URL__` | `NEXT_PUBLIC_GITHUB_URL` |
| `__SOCIAL_X_URL__` | `NEXT_PUBLIC_SOCIAL_X_URL` |
| `__SOCIAL_FACEBOOK_URL__` | `NEXT_PUBLIC_SOCIAL_FACEBOOK_URL` |
| `__SOCIAL_INSTAGRAM_URL__` | `NEXT_PUBLIC_SOCIAL_INSTAGRAM_URL` |
| `__SOCIAL_DISCORD_URL__` | `NEXT_PUBLIC_SOCIAL_DISCORD_URL` |
| `__TURNSTILE_SITE_KEY__` | `NEXT_PUBLIC_TURNSTILE_SITE_KEY` |
| `__STORAGE_PREFIX__` | `NEXT_PUBLIC_STORAGE_PREFIX` |

If an environment variable is unset (empty string), the placeholder is replaced with an empty string. This is safe for optional values (social links, analytics) — the app shell handles missing values gracefully.

**Important:** The sync step reads environment values **at the time it runs**. If you change an environment variable, you must re-run `npm run sync` (or `npm run build`) for the change to appear in app HTML.

## Related Files

- `vercel.json`
- `scripts/ignore-build.sh`
- `scripts/sync-public-content.mjs`
- `scripts/generate-apps.mjs`
- `scripts/generate-versus.mjs`

## Related Docs

- [Commands Reference](Commands-Reference.md)
- [Environment Variables Reference](Environment-Variables-Reference.md)
- [Fork & Deploy Your Own Instance](Fork-&-Deploy-Your-Own-Instance.md)
- [App Shell Reference](App-Shell-Reference.md)
