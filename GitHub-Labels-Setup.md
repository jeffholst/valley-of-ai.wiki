# GitHub Labels Setup

These labels drive the issue review and pipeline-selection workflows. Create them once in your repository before you start using the suggestion, improvement, or blog-post pipelines.

## Required Labels

| Label | Color | Purpose |
| --- | --- | --- |
| `suggestion` | `#8b5cf6` | User-submitted app suggestion |
| `improvement` | `#3b82f6` | User-submitted app improvement request |
| `blog-post` | `#0075ca` | Request for a new Experiment Blog post |
| `status:pending` | `#f59e0b` | Awaiting maintainer or agent review |
| `status:approved` | `#10b981` | Cleared for agent processing |
| `status:in-progress` | `#0ea5e9` | Actively being worked on by an agent pipeline run |
| `status:rejected` | `#ef4444` | Reviewed and not selected |
| `status:needs-human-review` | `#f97316` | Automation stopped and requires a human decision |
| `status:implemented` | `#6b7280` | Suggestion or improvement has been completed |
| `boosted` | `#f59e0b` | Submission received a paid boost and should be prioritized |

## Why These Labels Exist

- `suggestion`, `improvement`, and `blog-post` identify the type of request and route it to the correct pipeline.
- `status:*` labels let the review agent move issues through a controlled queue instead of relying on issue state alone.
- `boosted` lets the selection scripts rank tipped requests ahead of otherwise similar candidates.

## Create Everything with GitHub CLI

Run this from a shell with `gh auth login` already completed:

```bash
gh label create "suggestion"                --description "User-submitted app suggestion"                     --color "8b5cf6"
gh label create "improvement"               --description "User-submitted app improvement request"            --color "3b82f6"
gh label create "blog-post"                 --description "Request for a new Experiment Blog post"            --color "0075ca"
gh label create "status:pending"            --description "Awaiting maintainer review"                        --color "f59e0b"
gh label create "status:approved"           --description "Approved for agent processing"                     --color "10b981"
gh label create "status:in-progress"        --description "Actively being worked on by an agent pipeline run" --color "0ea5e9"
gh label create "status:rejected"           --description "Not selected for implementation"                   --color "ef4444"
gh label create "status:needs-human-review" --description "Requires human review before any final decision"   --color "f97316"
gh label create "status:implemented"        --description "App has been generated or improvement applied"     --color "6b7280"
gh label create "boosted"                   --description "Submission received a tip and should be reviewed first" --color "f59e0b"
```

## Alternative: Create Them in the GitHub UI

Open your repository, go to Issues -> Labels, and add the same label names, colors, and descriptions manually.

## Related Docs

- [Environment Variables Reference](Environment-Variables-Reference)
- [AI Agent Pipelines](AI-Agent-Pipelines)
- [Fork & Deploy Your Own Instance](Fork-&-Deploy-Your-Own-Instance)
