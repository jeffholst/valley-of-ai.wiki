# How to Remove or Hide an App

There are two ways to take an app out of the gallery: a **soft hide** (reversible, app files stay on disk) or a **hard delete** (permanent, files are removed).

---

## Soft Hide (Recommended)

Set `visible: false` in the app's `meta.json`. The app disappears from the gallery and gets no static detail page, but the files remain on disk and the change is easily reversed.

### When to use

- You want to temporarily pull an app from the gallery
- You may want to restore it later
- You need to keep the files for reference

### Steps

1. Open `apps/YYYY/MM/DD/<app-id>/meta.json` and add or set:

   ```json
   "visible": false
   ```

2. Regenerate the app registry:

   ```bash
   npm run generate:apps
   ```

3. Verify the app no longer appears in the registry output, then validate:

   ```bash
   npm run validate:apps
   ```

4. Commit both changed files:

   ```bash
   git add apps/YYYY/MM/DD/<app-id>/meta.json data/apps.json
   git commit -m "chore: hide <app-id> from gallery"
   ```

### What changes

| Surface | Effect |
| --- | --- |
| Gallery listing | App card removed |
| `/showcase/<id>` detail page | Returns 404 (not included in `generateStaticParams`) |
| "Similar apps" sidebar | App excluded |
| Improvement pipeline | `select:app:improvement` skips the app |
| `apps/` directory on disk | No change — files remain |
| Supabase (votes, scores) | No change — database rows are untouched |

### Reversing a soft hide

Delete the `"visible": false` line (or set it to `true`), run `npm run generate:apps`, validate, and commit.

---

## Hard Delete

Permanently remove the app's files and all registry references.

### When to use

- The app should never appear again
- You want to reclaim disk space or clean up the repo
- The app was created in error

### Steps

1. **Check for versus references** — search `data/versus.json` for the app ID:

   ```bash
   grep "<app-id>" data/versus.json
   ```

   If found, remove the entry (or the entire competition if it only has one entry) from `data/versus.json`.

2. **Delete the app directory:**

   ```bash
   rm -rf apps/YYYY/MM/DD/<app-id>
   ```

3. **Regenerate registries:**

   ```bash
   npm run generate:apps
   ```

   If you edited `data/versus.json` in step 1, also run:

   ```bash
   npm run generate:versus
   ```

4. **Validate:**

   ```bash
   npm run validate:apps
   ```

5. **Commit:**

   ```bash
   git add data/apps.json
   # include data/versus.json and data/versus-registry.json if edited
   git commit -m "chore: remove <app-id>"
   ```

   Note: the deleted `apps/` directory will be picked up by git automatically as a removal — you do not need to stage it separately (git tracks the deletion).

### What changes

| Surface | Effect |
| --- | --- |
| Gallery listing | App card removed |
| `/showcase/<id>` detail page | Returns 404 |
| "Similar apps" sidebar | App excluded |
| `apps/` directory on disk | Files permanently deleted |
| `data/apps.json` | Entry removed |
| `data/versus.json` | Entry removed (if present) |
| `data/versus-registry.json` | Entry removed (if regenerated) |
| Supabase (votes, scores) | **Not removed** — database rows remain |

> **Supabase cleanup (optional):** If you also want to remove votes or scores from the database, delete the relevant rows from `versus_votes` (keyed by `voted_app_id`) and `scores` (keyed by `app_id`) in your Supabase dashboard or via a migration.

---

## Related Docs

- [App Metadata Reference](App-Metadata-Reference)
- [Commands Reference](Commands-Reference)
- [How to Add a Versus Competition](How-to-Add-a-Versus-Competition)
- [Build and Deployment](Build-and-Deployment)
