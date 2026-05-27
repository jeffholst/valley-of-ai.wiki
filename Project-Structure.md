# Project Structure

This page expands the short project map in CONTRIBUTING.md and replaces the oversized tree that used to live in the README.

## Top-Level Layout

```text
valley-of-ai/
├── app/                         # Next.js App Router pages, layouts, and API routes
│   ├── layout.jsx               # Root layout and global metadata wiring
│   ├── page.jsx                 # Home page with gallery data loading
│   ├── not-found.jsx            # Custom 404 page
│   ├── robots.js                # Generated robots.txt
│   ├── sitemap.js               # Generated sitemap entries
│   ├── api/                     # Server-side API routes
│   │   ├── apps/                # App data endpoints
│   │   ├── improve/             # Improvement submission endpoints
│   │   ├── leaderboard/         # Score submission and leaderboard reads
│   │   ├── logs/                # Log viewing endpoints
│   │   ├── blog-ideas/          # Blog idea submission (creates blog-post GitHub issue)
│   │   ├── post-reactions/      # Blog post emoji reaction GET + POST
│   │   ├── scores/              # Game score moderation / scoring helpers
│   │   ├── stripe/              # Checkout and webhook handlers
│   │   ├── suggest/             # Suggestion submission endpoints
│   │   └── versus/              # Versus voting endpoints
│   ├── apps/                    # App detail routes
│   ├── blog/                    # Blog routes
│   │   ├── page.jsx             # Blog listing page (/blog)
│   │   ├── [slug]/page.jsx      # Individual post page (/blog/[slug])
│   │   ├── submit/page.jsx      # Blog idea submission form (/blog/submit)
│   │   └── feed.xml/route.js    # RSS 2.0 feed (/blog/feed.xml)
│   ├── improve/                 # Improvement form pages
│   ├── leaderboard/             # Shared leaderboard UI route
│   ├── logs/                    # Log browser UI route
│   ├── showcase/                # Showcase and discovery pages
│   ├── suggest/                 # Suggestion form page
│   └── versus/                  # Versus listing and detail routes
├── apps/                        # Source files for generated mini-apps
│   ├── 2026/                    # Date-based app directories
│   │   └── MM/DD/<app-id>/      # Individual app folders
│   │       ├── index.html       # Self-contained app
│   │       ├── meta.json        # App metadata and generation details
│   │       ├── thumbnail.svg    # 800x450 app preview image
│   │       └── log.jsonl        # Per-app pipeline log
│   └── shared/                  # Shared runtime assets injected into apps
│       └── app-shell.js         # Common shell, footer, theme, analytics hooks
├── components/                  # Reusable React UI pieces
│   ├── AppCard.jsx              # Gallery card for a single app
│   ├── AppLog.jsx               # Log viewer and grouping UI
│   ├── BlogIndex.jsx            # Client-side blog listing with Fuse.js search and filters
│   ├── BlogPostCard.jsx         # Card component for a single blog post
│   ├── DonateModal.jsx          # Stripe donation entry point
│   ├── GalleryFilters.jsx       # Search, sort, and category filtering
│   ├── GalleryGrid.jsx          # Main gallery grid layout
│   ├── GalleryPagination.jsx    # Paginated gallery navigation
│   ├── GiscusComments.jsx       # GitHub Discussions-backed comments widget
│   ├── Header.jsx               # Main navigation and entry points
│   ├── LayoutShell.jsx          # Site-wide page shell
│   ├── OptionsDrawer.jsx        # Drawer UI for filters and controls
│   ├── PaymentSuccessModal.jsx  # Donation success feedback
│   ├── PterodactylSky.jsx       # Decorative homepage animation
│   ├── ReactionBar.jsx          # Emoji reaction buttons for blog posts (Supabase-backed)
│   ├── ShareButton.jsx          # Share helpers for app and versus pages
│   ├── SubmissionSuccessModal.jsx # Suggest/improve confirmation UI
│   ├── ThemeToggle.jsx          # Theme switching control
│   ├── TipSection.jsx           # Tip / boost UI for issues and apps
│   ├── TrendingRow.jsx          # Highlighted apps row on the homepage
│   ├── VersusCard.jsx           # Versus listing card
│   ├── VersusComparisonTable.jsx # Side-by-side model comparison table
│   ├── VersusEntryCard.jsx      # Detail card for a versus entry
│   ├── VersusVoteBar.jsx        # Aggregated versus vote display
│   ├── VersusVoteButton.jsx     # Cast-a-vote action
│   └── VoteButtons.jsx          # Thumbs up / thumbs down controls
├── coverage/                    # Jest coverage output
│   ├── lcov-report/             # HTML coverage site
│   ├── coverage-final.json      # Raw coverage JSON
│   ├── clover.xml               # CI-friendly coverage format
│   └── lcov.info                # LCOV report
├── content/                     # Markdown content for the blog
│   └── posts/                   # One .md file per post with YAML frontmatter
│       └── logs/                # Per-post pipeline logs written by blog-post pipeline
├── data/                        # Committed registries and versus source data
│   ├── apps.json                # Generated app registry from app metadata
│   ├── authors.json             # Blog author definitions (id, name, type, avatar)
│   ├── posts.json               # Generated blog post registry from content/posts/
│   ├── versus.json              # Hand-authored versus competition definitions
│   └── versus-registry.json     # Generated enriched versus registry
├── docs/                        # Internal planning docs
│   └── plans/                   # Internal implementation plans
├── hooks/                       # Reusable client-side hooks
│   ├── useFocusTrap.js          # Focus management for modals and drawers
│   ├── usePterodactyls.js       # Decorative animation state
│   ├── useVersusVotes.js        # Versus vote state and local persistence
│   └── useVotes.js              # Gallery vote state and local persistence
├── lib/                         # Shared utilities and runtime config
│   ├── formatDuration.js        # Human-readable duration formatting
│   ├── markdown.js              # Markdown parsing / rendering helpers
│   ├── similarApps.js           # Similarity helpers for suggestions and UI
│   ├── siteConfig.js            # Central env-driven site configuration
│   ├── supabaseAdmin.js         # Supabase service-role client
│   ├── trendingScore.js         # Trending calculations
│   └── turnstile.js             # Turnstile verification helpers
├── logs/                        # Daily pipeline logs in JSONL format
│   └── YYYY/MM/DD.jsonl         # One central file per day
├── pipelines/                   # Runtime pipeline configuration
│   └── prompts/                 # AI agent prompt files read at runtime
│       ├── shared.md
│       ├── review.md
│       ├── new-app.md
│       ├── improve.md
│       └── blog-post.md
├── public/                      # Static public assets served by Next.js
│   ├── apps/                    # Synced copy of generated apps
│   ├── logs/                    # Synced copy of JSONL logs
│   ├── CNAME                    # Optional custom-domain file
│   └── valley-hero.svg          # Hero asset used by the site and README
├── schemas/                     # JSON schema definitions loaded by validation scripts
│   ├── meta.json                # App metadata schema (also canonical category enum)
│   └── versus.json              # Versus competition schema
├── scripts/                     # CLI scripts for generation, validation, and automation
│   ├── agent.mjs                # Entry point for launching agent pipelines
│   ├── apps-registry.mjs        # Registry helpers
│   ├── copy-logs-to-apps.mjs    # Copies central logs into app folders when needed
│   ├── generate-apps.mjs        # Builds data/apps.json from app metadata
│   ├── generate-posts.mjs       # Builds data/posts.json from content/posts/ frontmatter
│   ├── generate-versus.mjs      # Builds data/versus-registry.json
│   ├── ignore-build.sh          # Vercel ignoreCommand helper
│   ├── logger.mjs               # Structured logging CLI
│   ├── sync-public-content.mjs  # Syncs apps/logs into public output
│   ├── validate-apps.mjs        # Validates app HTML and metadata contracts
│   ├── validate-posts.mjs       # Validates blog post frontmatter and registry sync
│   ├── validate-responsive.mjs  # Responsive browser validation
│   ├── versus-registry.mjs      # Shared versus-registry helpers
│   └── issues/                  # GitHub issue workflow scripts
│       ├── decide-issue.mjs                 # Applies review decisions
│       ├── retrieve-pending-issues.mjs      # Lists pending issues for review
│       ├── select-app-improvement.mjs       # Chooses next improvement candidate
│       ├── select-app-suggestion.mjs        # Chooses next new-app candidate
│       ├── select-blog-suggestion.mjs       # Chooses next blog-post candidate (FIFO)
│       └── lib/
│           ├── issue-github-client.mjs      # Shared GitHub API helpers
│           └── issue-selection-heuristics.mjs # Pure ranking and duplication helpers
├── styles/                      # Global stylesheets
│   └── globals.css              # Tailwind imports and site-level CSS
├── supabase/                    # Supabase local configuration and migrations
│   ├── config.toml              # Supabase project config
│   └── migrations/              # Timestamped SQL migrations
├── wiki/                        # Contributor documentation and setup guides
│   ├── Home.md                  # Wiki landing page
│   ├── Cloudflare-Setup-Guide.md
│   ├── Commands-Reference.md
│   ├── Environment-Variables-Reference.md
│   ├── GitHub-Labels-Setup.md
│   └── ...                      # Additional setup, workflow, and reference pages
├── __tests__/                   # Jest tests mirroring source structure
│   ├── api/                     # API route tests
│   ├── components/              # React component tests
│   ├── scripts/                 # CLI and heuristic tests
│   ├── env.test.js              # Environment validation tests
│   └── ...
├── CLAUDE.md                    # Repo-specific agent instructions
├── CONTRIBUTING.md              # Human contributor quick-start guide
├── README.md                    # Public project overview and quick start
├── eslint.config.mjs            # ESLint flat config
├── jest.config.mjs              # Jest config
├── next.config.mjs              # Next.js config
├── package.json                 # Scripts, dependencies, and metadata
├── postcss.config.cjs           # PostCSS config
├── tailwind.config.mjs          # Tailwind theme config
└── vercel.json                  # Vercel deployment config
```

## Reading The Tree

- `app/` contains both page routes and API routes because the project uses the Next.js App Router.
- `apps/` is source of truth for generated mini-apps; `public/apps/` is the synced output served to browsers.
- `data/` files are committed and must stay in sync with `apps/` and `data/versus.json`.
- `scripts/` owns the operational workflow: generation, validation, logging, issue selection, and deployment helpers.
- `wiki/` is where setup and reference documentation now lives instead of the README.

## Related Docs

- [Commands Reference](Commands-Reference)
- [Build and Deployment](Build-and-Deployment)
- [AI Agent Pipelines](AI-Agent-Pipelines)
