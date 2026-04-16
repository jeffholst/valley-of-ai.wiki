# Responsive Validation

The project ships a Playwright-based responsive validator that checks every app's HTML across three viewport sizes. It catches layout breaks, missing viewport meta tags, and inaccessible touch targets before they reach production.

---

## Commands

| Command | What it does |
| --- | --- |
| `npm run validate:responsive` | Run full check across all apps |
| `npm run validate:responsive:sample` | Quick spot-check — tests 5 randomly sampled apps |

Both commands start an ephemeral local HTTP server, load each app in a headless Chromium browser, and produce a JSON report.

---

## Prerequisites

Playwright's Chromium browser must be installed once after `npm install`:

```bash
npx playwright install chromium
```

If you skip this step the validator exits immediately with an error like:
`browserType.launch: Executable doesn't exist at ...`

---

## Viewports Tested

| ID | Width × Height | Device type | Touch emulation |
| --- | --- | --- | --- |
| `mobile-portrait` | 390 × 844 | Mobile (iPhone 14 equivalent) | Yes |
| `tablet` | 768 × 1024 | Tablet | Yes |
| `desktop` | 1366 × 768 | Desktop | No |

---

## Checks Per Viewport

For each app × viewport combination, the validator runs these checks in order:

| Check | What it verifies | Failure type |
| --- | --- | --- |
| **Viewport meta** | `<meta name="viewport" content="width=device-width">` is present | Error |
| **Horizontal overflow** | `scrollWidth <= innerWidth + 2px` — content must not overflow horizontally | Error |
| **Visible content** | At least one visible primary container: `main`, `#app`, `canvas`, or `body` | Error |
| **Interactive controls** | At least one clickable element found: `button`, `[role="button"]`, `input`, `a[href]`, `canvas`, `.tile`, `.slot` | Warning |
| **Touch target size** | First interactive element is ≥ 44px tall on mobile/tablet viewports | Warning |
| **Interaction test** | Attempts to click the first interactive control without throwing | Warning |

**Errors** are failures that indicate the app is broken at that viewport. **Warnings** indicate potential usability issues that should be reviewed.

---

## CLI Flags

Both commands accept optional flags:

```bash
# Test only the first 10 apps
npm run validate:responsive -- --limit 10

# Test only apps whose path matches a pattern
npm run validate:responsive -- --only missile-command

# Combine
npm run validate:responsive -- --limit 5 --only game
```

Pass flags after `--` so npm forwards them to the script.

---

## Output Report

The validator writes a JSON report and prints a summary to stdout. Each entry in the report has the shape:

```json
{
  "appId": "2026/04/14/missile-command-modern",
  "viewport": "mobile-portrait",
  "errors": [],
  "warnings": [
    "Touch target height 38px < 44px minimum"
  ]
}
```

A non-zero exit code is returned if any app has at least one **error** (warnings do not fail the run).

---

## When to Run It

- **Before opening a PR** that modifies an app's layout or CSS
- **After adding a new app** as part of the pipeline validation steps
- **After updating `app-shell.js`** — the shell injects the header and footer which affect layout

The `validate:responsive:sample` command is fast enough to run routinely (under 60 seconds). The full `validate:responsive` run scales with the number of apps.

---

## Troubleshooting

**Chromium not found**
```
Error: browserType.launch: Executable doesn't exist
```
Run `npx playwright install chromium` and retry.

**Port conflict**
The validator starts an HTTP server on a random available port. If the server fails to start, check that no other process is binding the same port range, or restart your terminal session.

**False positive overflow warning**
Some canvas-based apps intentionally fill the full viewport and may trigger a false overflow warning. Review the app manually and ignore the warning if the layout is correct.

---

## Related Docs

- [Build and Deployment](Build-and-Deployment.md)
- [Commands Reference](Commands-Reference.md)
- [App Shell Reference](App-Shell-Reference.md)
