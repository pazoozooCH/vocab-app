# Vocab App

A mobile-friendly web app for collecting vocabulary and syncing it to Anki.

## Problem

Learning vocabulary (English, French → German) currently involves:
1. Encountering a new word
2. Looking it up on Leo.org
3. Writing it down in a notebook
4. Later, manually having a chatbot generate sample sentences
5. Manually creating Anki cards

This app automates steps 2–5 into a single action.

## Requirements

### Core Workflow
- User enters a word (English or French)
- App detects the source language (EN or FR)
- App translates the word to German using AI (Gemini API)
- App generates 2–3 sample sentences in both the source language and German
- Card is stored in the app's database, ready for Anki export

### Anki Integration
- Export cards as `.apkg` files (Anki deck packages) for import
- Card type: **Basic (and reversed card)**
  - Front: foreign word + sample sentences (EN or FR), word **bold** in sentences
  - Back: German translation(s) + sample sentences in German, word **bold** in sentences
  - Multiple German translations shown if the word has several common meanings
- Support multiple Anki decks — user selects the target deck on export
- Optional: AnkiConnect integration for direct sync when running on desktop

### User Interface
- Mobile-friendly web app (responsive, works well on phone browsers)
- Simple input: type a word, hit enter
- Review screen: see pending cards before export
- Deck management: create/select target decks
- Edit capability: modify translations or sentences before export

### Card Formatting
- Sample sentences displayed as bullet points
- The vocabulary word is **highlighted/bold** within each sample sentence
- German translations can contain multiple meanings (e.g. "run" → "laufen, rennen, betreiben")

### Non-Functional Requirements
- Lightweight, fast — optimized for quick word entry on mobile
- Cloud-hosted database so words added on phone are available on desktop for Anki export
- Data persists between sessions

## Tech Stack

| Layer       | Technology                          |
|-------------|-------------------------------------|
| Frontend    | React + TypeScript (Vite) + TanStack Query |
| Backend     | None — Supabase client SDK for DB/auth, single Vercel serverless function for Gemini API |
| Database    | Supabase (PostgreSQL, free tier)    |
| Auth        | Supabase Auth with Google OAuth     |
| Hosting     | Vercel (free tier)                  |
| AI          | Gemini API via Vercel serverless function (free tier, keeps API key server-side) |
| Anki Export | `anki-apkg-export` or custom SQLite-based `.apkg` generator |
| Dev Tooling | MCP servers (see below)             |

> **Why Gemini over Claude API?** Both produce excellent translations. Gemini was chosen because it offers a free tier, while the Anthropic API has no free tier and charges per token.
>
> **Keep the Gemini project on the free tier: do not link it to a billing account.** The app makes a handful of calls a day, far below the free limits (see [AI Studio → Rate limits](https://aistudio.google.com/rate-limit)), and both models below are free of charge on the free tier. Since 2026-03-23, linking a project to billing moves it to the paid Tier 1, which runs on **prepaid credits held by the billing account** and shared by every project on it. Credits expire 12 months after purchase. When the balance reaches $0, every key on every project of that billing account fails with HTTP 402, and the app shows "Gemini API credits are depleted". That is what broke translation in November 2026 (issue #1). The fix was to unlink the project from billing (Cloud Console → Billing → My projects), which takes effect immediately and needs no redeploy. Free-tier prompts may be used by Google to improve its products, which is harmless for vocabulary words.
>
> **Models**: `/api/translate` tries `gemini-3.5-flash` with minimal thinking first: its German is as good as the retired `gemini-2.5-flash`, but its speed varies, so it gets 8 s. It falls back to `gemini-3.5-flash-lite` (about 1 s, somewhat weaker German) on a timeout, an unusable answer, overload (503), rate limiting (429), or a retired model (404). Both get a response schema, without which the lite model sometimes returns invalid JSON. The list is `TRANSLATION_MODELS` in `api/_translate-handler.ts`; `api_usage` records each fallback with its reason, so you can see how often the first model is too slow. `vercel.json` gives the function 60 s, above the sum of the time limits.

### MCP Servers

The following MCP servers are used during development with Claude Code:

| MCP Server       | Purpose                                                       |
|------------------|---------------------------------------------------------------|
| **Supabase MCP** | Manage database schema, tables, RLS policies, and auth config directly from the CLI |
| **Playwright MCP** | Run and debug Playwright e2e tests interactively             |
| **Context7**     | Pull up-to-date documentation for React, TypeScript, Supabase, etc. into context |

### Architecture
- **No dedicated backend** — the React app talks directly to Supabase for auth and CRUD operations
- **One serverless function** (`/api/translate`) — receives a word, calls Gemini API, returns translation + sentences. This is the only server-side code, needed to keep the API key secret.
- **Supabase RLS** ensures users can only access their own data without backend middleware
- **Supabase** free tier: 500 MB database, 50,000 monthly active users
- **Vercel** free tier: generous for personal use, zero config deployment
- Both are free for a single-user personal app

### Project Structure (Clean Architecture + DDD)

The codebase follows Clean Architecture with Domain-Driven Design. Inner layers have no dependencies on outer layers — all dependencies point inward.

```
src/
├── domain/              # Inner layer — pure business logic, no external dependencies
│   ├── entities/        # Word, Deck — core objects with identity and behavior
│   └── values/          # Language (EN|FR), WordStatus (pending|exported) — immutable types
│
├── application/         # Use cases — orchestrate domain objects to fulfill user actions
│   ├── usecases/        # addWord (translate + save), exportDeck (mark exported + return)
│   └── ports/           # Interfaces that the outer layers must implement
│                        #   WordRepository, DeckRepository, TranslationService
│
├── infrastructure/      # Outer layer — implements ports with real services
│   └── supabase/        # Supabase implementations of repository interfaces
│
└── ui/                  # React components, pages, hooks — calls use cases, never infra directly
```

**Key ideas:**
- **Entities** (`Word`, `Deck`) are immutable and created via factory methods (`Word.create()`). Mutations return new instances (e.g. `word.markExported()`).
- **Value objects** (`Language`, `WordStatus`) are simple constrained types with no identity.
- **Ports** define what the application needs (e.g. "save a word", "translate a word") without knowing how.
- **Use cases** are plain functions that take input + dependencies (ports) and return results. Easy to test with mocks.
- **Infrastructure** is the only layer that knows about Supabase, the Gemini API, etc.

### Authentication & Access Control
- Google OAuth login via Supabase Auth
- **Email whitelist**: only pre-approved email addresses can use the app
  - Whitelist stored as an `allowed_users` table in Supabase (or environment variable)
  - Supabase RLS policies check the user's email against the whitelist on every query
  - The `/api/translate` serverless function also validates the user's JWT and checks the whitelist before calling Gemini API
- Non-whitelisted users see a "not authorized" message after login — no data access, no API costs
- Session persists via Supabase client library (auto-refresh tokens)

## Data Model

### Word
| Field            | Type     | Description                        |
|------------------|----------|------------------------------------|
| id               | UUID     | Primary key                        |
| user_id          | UUID     | Foreign key → Supabase auth.users  |
| word             | string   | The foreign word                   |
| language         | enum     | `EN` or `FR`                       |
| translations     | string[] | German translations (multiple meanings) |
| sentences_source | string[] | Sample sentences in source language |
| sentences_german | string[] | Sample sentences in German         |
| deck             | string   | Target Anki deck name              |
| status           | enum     | `pending` / `exported`             |
| created_at       | datetime | When the word was added            |
| exported_at      | datetime | When last exported to Anki         |

### Deck
| Field    | Type   | Description                                |
|----------|--------|--------------------------------------------|
| id       | UUID   | Primary key                                |
| user_id  | UUID   | Foreign key → Supabase auth.users          |
| name     | string | Deck name (Anki hierarchical, e.g. `English::Verbs`) |
| language | enum   | `EN` or `FR` — decks are per language      |

## API

### Serverless Function (Vercel)
```
POST /api/translate   — Receives { word, language }, calls Gemini API, returns translations + sentences
```

### Direct Supabase Access (from frontend via SDK)
- Words: CRUD via `supabase.from('words').select/insert/update/delete()`
- Decks: CRUD via `supabase.from('decks').select/insert/update/delete()`
- Auth: `supabase.auth.signInWithOAuth({ provider: 'google' })`
- Export: `.apkg` generation runs client-side in the browser

## Screens

1. **Add Word** (home screen)
   - Text input + deck selector
   - Shows translation + sentences immediately after submission

2. **Word List**
   - Browse all saved words, filter by deck and status
   - Tap to edit or delete

3. **Export**
   - Select a deck, preview pending words, download `.apkg`

## Features

- **Google OAuth** login via Supabase Auth
- **AI-powered translation** — enter a word (EN/FR), get German translations + sample sentences via Gemini API (free tier, with automatic model fallback)
- **Domain classifiers** — translations tagged with context like _[Law]_, _[Med]_, _[Coll]_ where appropriate
- **Context refinement** — refine a translation with a hint (e.g. "for sitting" for "bank") to narrow the meaning
- **Batch add** — add multiple words at once, comma-separated
- **Deck management** — create and delete decks, per language, with Anki hierarchical naming (`English::Verbs`)
- **Duplicate detection** — warns when adding a word that already exists, shows potential duplicates
- **Word list** — compact expandable rows, filter by language/deck/status
- **Anki export** — generate `.apkg` files with "Basic (and reversed card)" note type, hierarchical decks, bold vocabulary words in HTML. Export history with confirm/fail/delete workflow.
- **Dark mode** — automatic via `prefers-color-scheme`
- **PWA** — installable on mobile with custom icon
- **Responsive** — mobile-first, works on phone and desktop
- **Persistent UI state** — language, deck, and mode selections saved across sessions
- **Email whitelist** — only pre-approved emails can access the app, enforced via RLS and API checks

### Anki Compatibility

- Tested with Anki 25.09.2 (3890e12c), Python 3.14.3, Qt 6.10.2
- Export format: `.apkg` (Anki Deck Package) with `collection.anki2` SQLite database
- Note type: "Vocab (reversed)" — custom note type with 3 fields: Front, Back, and VocabID (hidden, stores the word's UUID for future sync/correlation with the app)
- Deck hierarchy: `English::Verbs` creates nested decks automatically using `::` separator in the JSON decks format
- **Deck name casing matters**: `English::Test` and `English::test` are treated as the same deck during export (case-insensitive dedup), but to avoid confusion, use consistent casing when naming decks — especially if you want words to land in existing Anki decks on import
- Cards: each word creates 2 cards (source→German and German→source)
- Formatting: bold vocabulary words (`<b>`), italic classifiers (`<i>`) in HTML
- Sample export file for reference: `samples/Export.apkg`

## Pending Features

- **Word editing** — modify translations, sentences, or deck assignment after adding
- **AnkiConnect sync** — direct sync to Anki desktop via AnkiConnect
- **Offline support** — service worker caching for offline use
- **Word history / statistics** — track learning progress

## Getting Started

```bash
# Prerequisites: Node.js 20+, npm, Docker

# Install dependencies
npm install

# Set up environment
cp .env.example .env
# Fill in your keys (see .env.example for descriptions)

# Start local Supabase (requires Docker)
# Reads GOOGLE_CLIENT_ID and GOOGLE_CLIENT_SECRET from .env for local OAuth
npx supabase start
# Copy the printed Publishable key into .env as VITE_SUPABASE_ANON_KEY

# Set up MCP servers for Claude Code
source .env
claude mcp add supabase \
  -e SUPABASE_ACCESS_TOKEN=$SUPABASE_ACCESS_TOKEN \
  -e SUPABASE_PROJECT_REF=$SUPABASE_PROJECT_REF \
  -- npx -y @supabase/mcp-server-supabase@latest

# Start development
npm run dev
```

### Environments

| Environment | Database | URL | Purpose |
|-------------|----------|-----|---------|
| Local | Local Supabase (Docker) | `http://127.0.0.1:54321` | Development and testing |
| Production | Supabase Cloud | `https://<project-ref>.supabase.co` | Live app |

- **Local**: started with `npx supabase start`, stopped with `npx supabase stop`. Data can be reset with `npx supabase db reset`.
- **Production**: cloud project, migrations applied with `npm run db:push`, which runs
  `npx supabase db push --remote`. Since Supabase CLI v3 a bare `npx supabase db push` targets the
  **local** stack and leaves production untouched; with `--remote` it asks before it changes
  production.
- Migrations live in `supabase/migrations/` and are developed locally first, then pushed to production.
- Local emails (sign-up, magic links) are caught by Mailpit at `http://127.0.0.1:54324`, configured
  as `[local_smtp]` in `supabase/config.toml`.

#### Local database from before Supabase CLI v3

A local database first started with CLI v2 has the `pg_net` extension, which v2 installed on its
own; no migration of this app uses it. v3 leaves database webhooks off and tries to drop `pg_net` on
start, as `postgres`, but `supabase_admin` owns it, so `npx supabase start` fails with
`must be owner of extension pg_net (SQLSTATE 42501)`. Fix it once per machine, without losing data:

```bash
npx supabase stop        # keeps the data volume
docker run -d --rm --name vocab-pgnet-fix --network none \
  -v supabase_db_vocab-app:/var/lib/postgresql/data -e POSTGRES_PASSWORD=postgres \
  public.ecr.aws/supabase/postgres:17.12.0.006 \
  postgres -c config_file=/etc/postgresql/postgresql.conf
docker exec vocab-pgnet-fix psql -U supabase_admin -h localhost -d postgres -c 'drop extension pg_net;'
docker stop vocab-pgnet-fix
npx supabase start
```

The image tag is the one the failed `npx supabase start` pulled (`docker images | grep supabase/postgres`).
This concerns local stacks only. Production is a hosted project, where Supabase manages the
extensions, and `db push` applies only our migrations.

### Testing Strategy

Both local development and integration tests share the same local Supabase instance. Data isolation is achieved by user ID — the same way RLS works in production:

- **Dev/manual testing** uses your real authenticated user ID. Data persists between sessions.
- **Integration tests** (`npm test`) use a dedicated test user ID. Tests clean up their own rows in `beforeEach`/`afterAll`, so dev data is never touched.
- **E2e tests** (`npm run test:e2e`) use a separate e2e user with email/password auth. A global setup creates the user, signs in server-side, and injects the session into the browser's localStorage — bypassing Google OAuth entirely.

All three use different user IDs, so they never interfere with each other. `npx supabase start` must be running for both integration and e2e tests.

### Test Data

To load 100 sample words across 4 decks (English::Vocabulary, English::Idioms, French::Vocabulaire, French::Expressions) into the local database:

1. Sign in to the local app first (Google OAuth) to create your auth user
2. Run:
```bash
docker exec -i supabase_db_vocab-app psql -U postgres -d postgres < supabase/testdata.sql
```

The script auto-detects your user from `auth.users` and creates decks + words with a mix of pending/exported statuses. Run `npm run db:reset` first if you want a clean slate.

### Commands

```bash
npm run dev          # Start Vite dev server (http://127.0.0.1:5173)
npm test             # Run unit + integration tests (Vitest)
npm run test:watch   # Run tests in watch mode
npm run test:e2e     # Run Playwright e2e tests (headless)
npm run lint         # ESLint + type-check
npm run build        # Production build
npm run format       # Prettier format all files
npm run check        # Fail-fast CI: lint → test → build → e2e (stops on first failure)
npm run check:all    # Full CI: runs all checks, reports all failures

npm run db:start     # Start local Supabase (Docker)
npm run db:stop      # Stop local Supabase
npm run db:restart   # Restart local Supabase (picks up config changes)
npm run db:reset     # Reset local DB and re-run all migrations
npm run db:push      # Push migrations to cloud Supabase (production)
```

#### Check timings

Checks run in two parallel phases for speed:

| Phase | Steps (parallel)       | Duration |
|-------|------------------------|----------|
| 1     | lint (~10s) + test (~5s) | ~10s   |
| 2     | build (~5s) + e2e (~37s) | ~37s   |
| **total** | `npm run check`    | **~48s** |

To see the browser during e2e tests: `npx playwright test --headed`
For interactive step-through mode: `npx playwright test --ui`

On failure, Playwright saves screenshots, video, and a full trace to `test-results/`. Inspect a trace with: `npx playwright show-trace test-results/<test-name>/trace.zip`

## Deployment

### One-time setup

1. **Supabase** (already done if you followed Getting Started)
   - Create a Supabase project at https://supabase.com (free tier)
   - Enable the **Data API** and **automatic RLS**
   - Enable **Google OAuth**, disable **Email auth**

2. **Google OAuth** (already done if you followed Getting Started)
   - Create OAuth Client ID at [Google Cloud Console](https://console.cloud.google.com/)
   - Add authorized redirect URIs:
     - Production: `https://<project-ref>.supabase.co/auth/v1/callback`
     - Local: `http://127.0.0.1:54321/auth/v1/callback`
   - Add the **Client ID** and **Client Secret** to both cloud Supabase and local `.env`

3. **Vercel**
   - Go to [vercel.com/new](https://vercel.com/new) and import the GitHub repo (`pazoozooCH/vocab-app`)
   - Framework preset: **Vite**
   - Set environment variables in Vercel project settings:
     - `VITE_SUPABASE_URL` — your cloud Supabase URL (`https://<project-ref>.supabase.co`)
     - `VITE_SUPABASE_ANON_KEY` — your cloud Supabase anon/publishable key
     - `GEMINI_API_KEY` — your Gemini API key
   - Deploy

4. **Post-deploy**
   - Copy the Vercel production URL (e.g. `https://vocab-app-taupe.vercel.app`)
   - Add it to Supabase → Authentication → URL Configuration → Site URL
   - Add it to Supabase → Authentication → URL Configuration → Redirect URLs
   - Add `https://vocab-app-taupe.vercel.app` as an authorized JavaScript origin in Google Cloud Console
   - Add your email to the `allowed_users` table in Supabase (SQL Editor or dashboard):
     ```sql
     INSERT INTO allowed_users (email) VALUES ('your@email.com');
     ```

### Continuous deployment

Vercel auto-deploys on every push to `main` via GitHub integration. No manual steps needed.

GitHub Actions (`.github/workflows/ci.yaml`) runs the checks of `npm run check:all` on every PR and
push to `main`: lint, unit and integration tests, build, and the Playwright e2e tests, against a
local Supabase started in the runner. It needs no secrets: the keys come from `supabase status`, and
the e2e tests mock the translation API.

Database migrations are **not** auto-deployed. After adding a new migration, push it manually:
```bash
npm run db:push
```
It runs `npx supabase db push --remote`: without `--remote`, Supabase CLI v3 pushes to the local
stack only. It asks for confirmation before it changes production.

### Database migration safety

**The production database contains real user data. All migrations must be non-destructive.**

- Never `DROP TABLE`, `DROP COLUMN`, or `TRUNCATE` tables with production data
- Add new columns as nullable or with a default value
- For renames: add new column → copy data → drop old column (across separate migrations if needed)
- Test migrations locally with `npm run db:reset` before pushing to production
- Always review the migration SQL before running `npm run db:push`

## Dependency updates (Renovate)

The [Mend Renovate app](https://github.com/apps/renovate) keeps the dependencies current with
`renovate.json`: npm and the GitHub Actions with their runner labels.

- Every Monday, Europe/Zurich, it updates one PR, `renovate/all-minor-patch`, with all minor
  and patch updates, and merges it on its own once CI is green. Vercel then deploys it. With no
  checks, or a red one, it does not merge.
- Also every Monday, one PR, `renovate/lock-file-maintenance`, rebuilds `package-lock.json` within
  the ranges `package.json` allows, and merges the same way. It brings the fixes of indirect
  dependencies, which the minor and patch PR never moves.
- Each major gets a PR of its own, to be merged by hand. GitHub Actions majors are the exception:
  they merge on their own once CI is green, and one that breaks something CI doesn't run is fixed
  afterwards. Runner labels such as `ubuntu-24.04` stay manual.
- A PR is rebased only when it conflicts with the base branch (`rebaseWhen: conflicted`), not each
  time the base branch moves on: merging several PRs in a row then starts no new PR build for each
  of the others. A PR whose build ran on an older base can still merge; the build of the base branch
  checks the result.
- A release must be three days old before Renovate offers it. At most five majors are open at once,
  and two new ones an hour; the minor and patch PR has no limit, so open majors never hold it back.
- The **Dependency Dashboard** issue shows what is open or waiting, and lets you start or rebase a PR.
  It carries the label `dependency-dashboard`, so issue searches can leave it out.
- Closing a PR without merging it ignores that update: for a major, the whole major.
- To keep a package back, add a rule to `renovate.json`, such as
  `{ "matchPackageNames": ["some-package"], "enabled": false }`.
- TypeScript is held below 7 by such a rule, until typescript-eslint supports TypeScript 7. Lift
  it once typescript-eslint names 7 in its peer range.
- Dependabot alerts are on (Settings → Code security) and only report known vulnerabilities.
  Renovate reads them: a minor or patch fix joins the weekly PR, without the three days' wait, and a
  major one gets a PR of its own. Tick the weekly PR on the dashboard for an urgent fix. Dependabot's
  own PRs stay off, so that only Renovate opens PRs: it also updates runner labels and automerges,
  which Dependabot cannot.
- The Supabase CLI is a devDependency, so that CI and `npx supabase` use the version this
  `supabase/config.toml` works with: v3, with `[local_smtp]` where v2 had `[inbucket]`.
