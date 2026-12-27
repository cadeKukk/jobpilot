# JobPilot

Cade Kukk's personal job-search copilot: multi-source job discovery (US +
remote + Estonia), Fable 5 fit analysis and tailored documents via the Cursor
SDK, and an application tracker — all in a monochrome editorial UI matching
[cadekukk.vercel.app](https://cadekukk.vercel.app/).

Single-user by design: no accounts, no login. The app boots straight into
the owner's workspace.

![Job matches ranked by Fable 5 fit analysis](docs/screenshots/jobs.png)

## Features

- **Multi-source job discovery** — every search phrase is run against
  Remotive (remote, keyless), **RemoteOK** (remote, keyless), **cv.ee**
  (Estonia, keyless), **Arbeitnow** (EU, keyless), Adzuna (US on-site, free
  keys), and **JSearch** (Google for Jobs — LinkedIn / Indeed / Glassdoor
  postings, free RapidAPI key). Deduped, stored, and filterable by
  Remote / Estonia / Past week
- **Fable 5 fit analysis** — the model reads the base résumé and each
  posting, then returns an *absolute* 0–100 fit score, a blunt one-line
  verdict, strengths, and gaps. Cached per job, batch-analyzed on demand
- **Tailoring workspace** — APPLY on a job auto-drafts a tailored résumé +
  cover letter, then lets you iterate: freeform instructions to Fable
  ("rephrase this bullet", "cut that section"), direct manual editing, live
  keyword coverage against the posting, and full version history — strict
  no-fabrication throughout, with print-to-PDF and the company site one
  click away
- **Pilot copilot** — chat grounded in the résumé and (optionally) a specific
  posting: interview prep, gap advice, Estonia relocation strategy
- **Application tracker** — saved → applied → interviewing → offer pipeline
  with activity log, notes, and contacts
- **Chrome extension** — [JobPilot Autofill](extension/README.md) fills
  application forms on Greenhouse, Lever, Workday, Ashby, and more from the
  base résumé
- **Editorial monochrome UI** — bracketed section markers, uppercase mono
  metadata, numbered lists, hairline rules; black on paper, no accent colors

## Tour

**1 · Discover** *(pictured above)*. Every search phrase runs against all
six job sources. Analyzed postings carry an absolute Fable 5 fit score
and a one-line verdict; the feed sorts by fit.

**2 · Inspect.** A job page shows the full posting with the fit breakdown —
score, verdict, strengths, and gaps — plus keyword overlap with the base
résumé.

![Job detail with Fable 5 fit analysis](docs/screenshots/job-detail.png)

**3 · Tailor.** APPLY opens the tailoring workspace: Fable auto-drafts a
tailored résumé + cover letter, live keyword coverage tracks the posting's
terms as you edit, freeform instructions revise the draft, and every
version is kept. APPLY WITH TAILORED RÉSUMÉ arms the Chrome extension and
opens the company site.

![Tailoring workspace with live keyword coverage and version history](docs/screenshots/workspace.png)

**4 · Export.** The document preview is an exact Letter page — four
selectable style guides, guaranteed one page, ATS-safe text — and the PDF
downloads in one click, pixel-identical to the preview.

![One-page ATS résumé preview with style guides](docs/screenshots/document.png)

**5 · Track.** The tracker holds the whole pipeline (saved → applied →
interviewing → offer) with an activity log per application.

![Application tracker pipeline](docs/screenshots/tracker.png)

**6 · Ask.** Pilot is a copilot chat grounded in the résumé, preferences,
and any specific posting — interview prep, gap analysis, relocation
strategy.

![Pilot copilot chat](docs/screenshots/pilot.png)

**7 · Autofill.** The [Chrome extension](extension/README.md) fills
application forms from the base résumé, using the tailored résumé and
cover letter when a job has been handed off from the workspace. Pictured
on a sample form with a demo profile.

![Chrome extension autofilling a sample application form](docs/screenshots/extension-autofill.png)

## Stack

| Layer | Tech |
| --- | --- |
| Framework | Next.js (App Router) + TypeScript + Tailwind CSS |
| Database | Postgres + Drizzle ORM (embedded PGlite locally, hosted Postgres via `DATABASE_URL`) |
| AI | Cursor SDK (`@cursor/sdk`) running Anthropic **Fable 5** — fit analysis, tailoring, Pilot |
| Parsing | unpdf for résumé PDF text extraction |
| Job sources | Remotive · RemoteOK · cv.ee · Arbeitnow · Adzuna (optional keys) · JSearch/Google for Jobs (optional key — LinkedIn, Indeed, Glassdoor) |

## Getting started

```bash
npm install
cp .env.example .env   # then paste your CURSOR_API_KEY
npm run dev            # starts the local database and the app
```

With `npm run dev` still running, create the tables from a second terminal:

```bash
npm run db:push
```

Open [http://localhost:3000](http://localhost:3000) — the owner user is
created automatically. Add your base résumé at `/onboarding`, set search
phrases on `/profile`, and matches populate on `/jobs`.

No database setup is required locally: `npm run dev` starts an embedded
Postgres (PGlite) behind the Postgres wire protocol on `127.0.0.1:5433`,
persisted to `./.pglite`.

## AI setup (Cursor key + Fable 5)

All generation runs through the **Cursor SDK** with your own Cursor
subscription:

1. Create an API key at [cursor.com/dashboard → Integrations](https://cursor.com/dashboard/integrations)
2. Put it in `.env` as `CURSOR_API_KEY=cursor_...`

The app queries your account's model list at runtime and picks the Fable 5
model automatically (override with `CURSOR_MODEL` if you want a specific ID).
Agent runs count against your Cursor usage.

Without the key the app still works: retrieval and keyword overlap keep
running; fit analysis, tailoring, and Pilot show setup instructions instead.

### Other optional keys (in `.env`)

| Key | Unlocks |
| --- | --- |
| `ADZUNA_APP_ID` + `ADZUNA_APP_KEY` | US on-site/hybrid jobs (free at developer.adzuna.com) |
| `RAPIDAPI_KEY` | JSearch — LinkedIn/Indeed/Glassdoor postings via Google for Jobs |
| `OWNER_NAME` / `OWNER_EMAIL` | Owner identity (defaults to Cade Kukk) |
| `SITE_PASSWORD` | Access gate for public deployments (visit `/?key=<password>` once) |

## Deploying (Vercel + Neon)

The live build runs on Vercel with a Neon Postgres (both free tier):

```bash
vercel link
vercel install neon          # provisions Postgres, sets DATABASE_URL
DATABASE_URL=<neon url> npx drizzle-kit push     # create tables
DATABASE_URL=<neon url> node scripts/sync-to-prod.mjs  # copy local data up
vercel env add CURSOR_API_KEY production
vercel env add SITE_PASSWORD production          # optional access gate
vercel deploy --prod
```

Serverless notes, already handled in the repo: every page is
`force-dynamic` (no DB access at build time), and the PDF route swaps
full Puppeteer for `puppeteer-core` + `@sparticuz/chromium-min` on Vercel
(downloads a Chromium pack to `/tmp` on cold start). Because the app has
no login, `SITE_PASSWORD` gates the whole site behind a shareable
`/?key=...` link — without it, anyone with the URL can run AI actions on
your Cursor key.

`sync-to-prod.mjs` copies rows the live database doesn't have yet and never
changes rows already there. On a re-run:

- New applications, notes, contacts and document versions go up. Edits to
  existing rows don't: a status change, a new fit score or new search phrases
  stay local, though the status change still shows in the live activity log.
- Adding a new base résumé locally leaves two rows marked as the base résumé
  on the live site, and either one may be used. Clear `is_master` on the old
  one there.
- It stops with a foreign key error at `applications` if both databases
  fetched the same posting separately and you have a local application for it,
  because the posting has a different `id` in each.

## How it fits together

```mermaid
flowchart LR
  subgraph Browser
    UI["Next.js pages<br/>jobs · tailor · tracker · Pilot"]
    EXT["Chrome extension<br/>JobPilot Autofill"]
  end
  subgraph Server["Next.js server"]
    ACT["Server actions<br/>src/lib/*-actions.ts"]
    API["/api/extension/*<br/>/api/documents/[id]/pdf"]
    AI["src/lib/cursor-ai.ts"]
    JOBS["src/lib/jobs.ts"]
  end
  DB[("Postgres<br/>PGlite locally, Neon on Vercel")]
  SRC["Job boards<br/>Remotive · RemoteOK · cv.ee<br/>Arbeitnow · Adzuna · JSearch"]
  CUR["Cursor SDK<br/>Fable 5"]
  PDF["Headless Chromium"]

  UI --> ACT
  EXT --> API
  ACT --> DB
  API --> DB
  ACT --> JOBS --> SRC
  ACT --> AI --> CUR
  API --> PDF -->|"loads /documents/[id]"| UI
```

Pages call server actions, which read and write Postgres through Drizzle.
Job searches fan out to the boards in `src/lib/jobs.ts`; fit analysis,
tailoring and Pilot go through `src/lib/cursor-ai.ts`. The Chrome extension
talks to the local app at `localhost:3000` through `/api/extension/*`
(step by step in the [extension README](extension/README.md#message-flow)),
and the PDF route opens the document preview page in headless Chromium and
prints it.

## Data model

Eight tables, defined in `src/db/schema.ts`. The diagram shows the keys and
the columns that carry the workflow, not every column.

```mermaid
erDiagram
  users ||--o{ resumes : has
  users ||--o| user_preferences : has
  users ||--o{ applications : tracks
  jobs |o--o{ applications : "source posting"
  applications ||--o{ application_events : logs
  applications ||--o{ contacts : has
  applications ||--o{ generated_documents : versions

  users {
    text id PK "always owner"
  }
  resumes {
    uuid id PK
    text user_id FK
    text content
    boolean is_master "the base resume"
  }
  user_preferences {
    text user_id PK, FK
    jsonb search_queries
    text active_application_id "extension handoff"
    timestamptz jobs_refreshed_at "feed cache"
  }
  jobs {
    uuid id PK
    text source UK "unique with external_id"
    text external_id UK
    integer fit_score
    timestamptz fit_analyzed_at
  }
  applications {
    uuid id PK
    text user_id FK
    uuid job_id FK "null if added by hand"
    enum status
    text job_description
  }
  application_events {
    uuid id PK
    uuid application_id FK
    text type "created, status_change, note"
  }
  contacts {
    uuid id PK
    uuid application_id FK
    text name
  }
  generated_documents {
    uuid id PK
    uuid application_id FK
    text kind "resume, cover_letter"
    text content
    text model "manual for hand edits"
  }
```

- An application copies the posting's title, company, link and description
  when it's created, so it still reads correctly if the job row goes away.
- Each generated draft, revision and saved edit is a new
  `generated_documents` row. The newest of each kind is the current one.
- Deleting an application deletes its events, contacts and documents.

## How matching works

1. **Retrieval** — each search phrase (Profile page, one per line) is run
   against all sources; results are deduped and stored.
2. **Ranking** — analyzed jobs sort by their absolute Fable 5 fit score;
   unanalyzed ones by keyword overlap with the résumé.
3. **Analysis** — "Run fit analysis" sends the best unanalyzed candidates to
   Fable 5 in batches of 5. Scores are absolute (85+ apply now, <40 skip),
   judged on seniority, hard requirements, and transferable strengths —
   results are cached on the job row forever. Changing your base résumé
   doesn't re-score jobs already analyzed; to score one again, set its
   `fit_analyzed_at` to null (`npm run db:studio`).

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server (+ local database) |
| `npm run db:server` | Start only the local PGlite database on `127.0.0.1:5433` |
| `npm run db:push` | Apply the Drizzle schema to the database |
| `npm run db:seed` | Create the owner user |
| `npm run db:studio` | Browse the database in Drizzle Studio |
| `npm run build` / `npm start` | Production build and server |
| `npm run lint` | Run ESLint |

## Roadmap

- [x] Application tracker (CRUD, status pipeline, timeline, contacts)
- [x] Base résumé onboarding (PDF upload/parse, LinkedIn paste)
- [x] Multi-source matching engine (Remotive/RemoteOK/cv.ee/Arbeitnow/Adzuna/JSearch + Fable 5 fit analysis)
- [x] Résumé & cover letter tailoring (Cursor SDK, print-to-PDF)
- [x] Pilot copilot, Chrome autofill extension
- [x] Single-user personal build, editorial monochrome redesign
- [ ] Email assistant (draft-only follow-ups, auto status detection)
