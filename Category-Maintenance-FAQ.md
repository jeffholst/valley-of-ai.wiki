# Category Maintenance FAQ

This FAQ explains how to add, remove, rename, and validate app categories with the current single-source workflow.

## What is the source of truth for categories?

Use [docs/json-schema/meta.json](../docs/json-schema/meta.json). The enum at properties.category.enum is canonical.

## Which files are derived from that source?

These files are synchronized from the canonical enum:

- [docs/json-schema/versus.json](../docs/json-schema/versus.json)
- [.github/ISSUE_TEMPLATE/app_suggestion.yml](../.github/ISSUE_TEMPLATE/app_suggestion.yml)
- [docs/agent-prompts/AGENT_PROMPT_SHARED.md](../docs/agent-prompts/AGENT_PROMPT_SHARED.md)

## How do I change categories safely?

1. Edit category values in [docs/json-schema/meta.json](../docs/json-schema/meta.json).
2. Run npm run sync:categories.
3. Run npm run validate:apps.

If you renamed a category, also update affected app metadata under the apps tree and then regenerate the apps registry with npm run generate:apps.

## What does npm run sync:categories do?

It reads the canonical category enum and rewrites all derived locations so they match in value and order.

## What does npm run validate:apps check for categories?

It now verifies that all category lists in schemas, prompt docs, and issue templates are in sync with [docs/json-schema/meta.json](../docs/json-schema/meta.json). If anything drifts, validation fails with an instruction to run npm run sync:categories.

## Why did the suggestion form category list change?

The suggestion form now mirrors the canonical enum exactly. If a value appears in the form, it should also be valid in schema checks and downstream automation.

## Should category order matter?

Yes. The sync and validation flow treats order as intentional to avoid churn and ambiguity. Keep the canonical order in [docs/json-schema/meta.json](../docs/json-schema/meta.json).

## Do gallery filters need manual updates when categories change?

No. Filter options are derived from app data, not from a hardcoded category array.

## What if I need to temporarily test a new category?

Add it to the canonical enum first, run sync, and validate. This prevents introducing a category in one place that fails in another.

## Related docs

- [Commands-Reference](Commands-Reference)
- [App-Metadata-Reference](App-Metadata-Reference)
- [Build-and-Deployment](Build-and-Deployment)
