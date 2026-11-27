# Specification: the Accountable MVP

This spec translates `docs/intent.md` into the requirements and the design that will build it. It reads alongside `docs/BRAND.md` (look and feel) and `docs/TECH_STACK.md` (how it's built). Where this spec and the intent disagree, the intent wins.

## Concerns

Before design, a short list of things to flag:

- **No "brand" skill found.** Searched the available-skills list and the project's `.claude/` folder — nothing. Applying `docs/BRAND.md` directly through the visual design below. If a brand skill was meant to exist, tell me which one and I'll redo the look-and-feel pass.
- **Pipeline order needs its own field.** "A card stays where it was dropped, including higher or lower in its own column" cannot be derived from `stage` and `updated_at`. Deals need a `column_position` (float) so drag-sort survives a refresh. Design below.
- **"Late deal" visual treatment left to designer.** The intent says a late deal stands out in the table and on the pipeline card, but not how. Proposing a Raspberry left-stripe on the card and Raspberry date text in the table — happy to change.
- **Sample data sparsity on the pipeline board.** 15 deals across 6 columns averages 2–3 per column. Active columns may look thin and the Won column will carry most of the historical weight. Acceptable but worth knowing.
- **`npm run seed` is destructive.** It wipes the SQLite file and re-seeds. Proposing: prompt to confirm by default, `--force` flag to skip the prompt (for tests and CI). Separate test database so `npm test` never touches your data.
- **Line chart needs history.** A line chart of monthly revenue needs ≥3 months of data to look like a chart. The seed needs to spread Won deals across the last 6+ months.
- **CORS between Vite and FastAPI in dev.** Simpler to proxy than to allowlist: Vite forwards `/api/*` to `http://localhost:8000`. No CORS config in dev. One config line, no surprises.
- **Six stages, five brand colors.** Brand gives Sea Green / Marigold / Coral (three side by side), then Cerulean fourth and Raspberry fifth. Pipeline has six stages. Proposed mapping below uses the semantic meaning of Won (success → Sea Green) and Lost (alert → Raspberry) so the four active stages take four distinct colors without a sixth.

## Scope recap

A single-user, local-only sales CRM for one salesperson. Five sections — Dashboard, Organizations, Contacts, Deals, Pipeline — over four record types — Organization, Contact, Deal, Activity. Everything in `docs/intent.md § Proposed outcome` is in scope; everything in `§ Constraints → Not in the MVP` is out.

---

## Requirements

### Functional — by section

**Dashboard.** Landing page. Shows at a glance:
- KPI strip: Open pipeline value · Open pipeline expected revenue · Deals won this month · Revenue won this month.
- Line chart: deals won and revenue won, by month, last 12 months.
- Bar chart: open-pipeline value by stage (New → Negotiation).
- Funnel visual: value reaching each stage, New → Won.
- Follow-ups panel: tasks due today or overdue, newest first, each marked done inline (disappears from the list immediately on done; the activity itself stays on its contact/deal timeline).
- Recent activity list: the 10 most recent entries across the system, newest first. Stage-change entries appear here too.

**Organizations / Contacts / Deals (tables).** Each shows a sortable, searchable table of its records, with an "Add" button, inline Edit/Delete per row. Contacts additionally has a status filter (lead / qualified / customer / all). Opening a row goes to its detail page.

**Detail pages.** Two columns: record fields on the left, timeline on the right (newest first). "Log activity" button over the timeline opens a form with note / call / email, description, when, and optional follow-up date. The organization detail page also lists its contacts and its deals as inline sub-tables.

**Pipeline.** Six columns, one per stage: New, Qualified, Proposal, Negotiation, Won, Lost. Won and Lost at the end, visually distinct (muted header, narrower, no "+ Add"). Each active column has a header (stage, column value total, column expected total, "+ Add"). Drag within a column to reorder, drag across columns to change stage. New cards go to the top of the chosen column. Board header shows Total pipeline value and Total expected revenue, both updating live.

### Functional — behaviors that cut across

- **Search.** Instant filter as you type. Client-side (table sizes are small). Scopes per table:
  - Organizations: name, industry.
  - Contacts: name, email, linked organization name.
  - Deals: name, linked organization name, linked contact name.
- **Sort.** Click a column heading to sort ascending; click again for descending; a third click clears sorting. Default sort on each table is sensible (name A→Z for orgs/contacts; expected close ascending for deals).
- **Delete.** Always confirms. The dialog names what will happen to linked records:
  - Deleting an **organization** keeps its contacts and deals but removes the link (they become organization-less).
  - Deleting a **contact** or a **deal** removes it outright. If the contact is a main contact on any deal, the dialog names those deals and blocks the delete until they are reassigned (prevents a deal with no main contact — see data rules).
  - Deleting an **activity** removes the entry from the timeline and from the dashboard.
- **Stage change (manual or by drag).** On every stage change the system:
  1. Inserts an Activity of type `stage_change`, description `Moved from <old> to <new>`, `happened_at = now`, linked to the deal (and to its main contact).
  2. If the deal's probability was not set by hand, updates `probability_pct` to the new stage's default (10 / 25 / 50 / 75 / 100 / 0).
  3. If the new stage is Won or Lost, sets `actual_close_date` to today.
- **Follow-up done.** Toggling `done = true` on an activity hides it from the dashboard follow-ups panel. The activity (with its done state) stays on the contact/deal timeline. Un-toggling restores it.
- **Persistence.** Everything is kept across refresh and restart (SQLite file on disk). `npm run seed` resets the file to sample data after a confirmation prompt; `--force` skips the prompt.

### Data — records and rules

Field lists are the fields a user sees or sets; `id`, `created_at`, `updated_at` apply to every record.

**Organization.** Name (required) · Website · Industry · Notes.

**Contact.** Name (required) · Email · Phone · Job title · Organization (optional) · Status (lead / qualified / customer, required). A lead is a contact whose status is lead — there is no separate record type.

**Deal.** Name (required) · Organization (required) · Main contact (required) · Stage (New / Qualified / Proposal / Negotiation / Won / Lost, required) · Value in USD (required, stored in cents) · Probability of close (0–100) · Expected close date (required) · Actual close date (set by the system when stage = Won or Lost) · Column position (system-managed; see Pipeline behavior).

**Activity.** Type (note / call / email / stage_change) · Linked contact and/or deal (at least one required) · Description · Happened at (datetime, required) · Follow-up date (optional) · Done (bool, follow-ups only).

Default stage probabilities: New 10 · Qualified 25 · Proposal 50 · Negotiation 75 · Won 100 · Lost 0. A deal carries `probability_user_set` under the hood so a hand-set probability survives subsequent stage moves until the next move changes stage again, at which point it inherits the new stage's default unless re-set by hand. (The user-facing rule from intent.md stays the same; this field just makes the rule enforceable.)

### Non-functional

- Runs offline. No network calls at runtime. Fonts (Instrument Sans, Instrument Serif, JetBrains Mono) are self-hosted from `frontend/public/fonts/` so a fresh install has no Google Fonts round-trip.
- Local-first. SQLite file at `backend/data/accountable.db`. Tests use a separate `backend/data/test.db` created fresh per run.
- Platforms: Mac, Linux, Windows. `npm run dev`, `npm test`, `npm run seed` behave identically.
- Viewport: laptop/desktop, ≥1200 px. Light mode only.
- Browsers: current Chrome, Edge, Firefox, Safari.

---

## Design

### Information architecture

```
Shell
├── Sidebar (left, 240px)
│   ├── Accountable mark
│   ├── Dashboard         /
│   ├── Organizations     /organizations
│   ├── Contacts          /contacts
│   ├── Deals             /deals
│   └── Pipeline          /pipeline
└── Main
    ├── Topbar (56px): section title · primary action (e.g. "Add deal")
    └── Content area
```

Detail pages live under their section (`/organizations/:id`, `/contacts/:id`, `/deals/:id`) and show the section highlighted in the sidebar. The topbar's primary action is contextual: "Add organization" on `/organizations`, "Log activity" on a contact detail page, and so on.

### Visual design (from `docs/BRAND.md`)

- **Background** `#F0F4F5`. **Panels** white, rounded (12 px), no outline, soft shadow for lift. No single-line borders at the top of the page; no one-edge borders on panels.
- **Fonts.** Instrument Sans for everything except: numbers, IDs and monetary amounts in JetBrains Mono (16/20 for inline figures, 36/40 for KPI numbers); a single accent line per screen may use Instrument Serif where tone fits (sparingly).
- **Colors.**
  - Primary action buttons: Sea Green with Midnight text, darkened on hover.
  - Secondary buttons: Marigold outline / white fill with Midnight text.
  - Danger (delete): Raspberry with white text.
  - Text on light panels: Midnight `#073B4C` for body; a 70 % tint for secondary text.
  - Sea Green and Marigold are darkened for small text and headings over white; brand swatches stay bright only in chart marks, pills and stage headers.
- **Stage palette (pipeline columns, deal-stage pills, funnel bars).**
  - New: Cerulean `#118AB2`
  - Qualified: Coral `#F78C6B`
  - Proposal: Marigold `#FFC145`
  - Negotiation: Sea Green `#06D6A0`
  - Won: Sea Green darkened (success) + check icon
  - Lost: Raspberry `#EF476F`
- **Charts.** Series cycle Sea Green → Marigold → Coral → Cerulean → Raspberry, in that order (matches the brand guidance for 3+ side-by-side).
- **Tone.** Plain business English. Short labels, no jargon, no exclamation marks. Money always shown with `$` and thousands separators (`$12,450`). Dates as `Mar 14, 2026`.

### Page layouts

**Dashboard** (12-col grid, 24 px gutters):

```
┌─ KPI x 4 ────────────────────────────────────────────────┐
├─ Line chart (won by month)       ─┬─ Follow-ups panel ──┤
│   8 col                             4 col                 │
├─ Bar chart (open by stage) ─┬─ Funnel ────────────────── ┤
│   6 col                       6 col                       │
├─ Recent activity (10 entries, newest first) ───────────── ┤
│   12 col                                                  │
└───────────────────────────────────────────────────────────┘
```

**Table pages** (orgs / contacts / deals):

```
Topbar:  [Section name]                   [Add +]  [Search ─────── 🔍]
Filters (contacts only): [All] [Lead] [Qualified] [Customer]
Panel:
  Table rows with sortable headers, row-hover actions: [Edit] [Delete]
```

No pagination in MVP. Vertical scroll inside the panel.

**Detail pages** (two-col, 8/4):

```
Left (fields panel)                       Right (timeline panel)
┌──────────────────────────┐              ┌─────────────────────┐
│ Name · Website · Industry│              │ [Log activity +]    │
│ Notes                    │              │ ─ Activity entry    │
│ [Edit]                   │              │ ─ Stage change      │
└──────────────────────────┘              │ ─ ...               │
(Organization detail only:)               └─────────────────────┘
┌─ Contacts sub-table ─────┐
└──────────────────────────┘
┌─ Deals sub-table ────────┐
└──────────────────────────┘
```

**Pipeline**:

```
Topbar:  Pipeline              Total: $142,300     Expected: $68,420   [Add deal +]
┌─ New ────┬─ Qualified ─┬─ Proposal ─┬─ Negotiation ─┬─ Won ─┬─ Lost ─┐
│ $23k     │ $18k        │ $47k       │ $54k          │  ─    │  ─     │ ← totals
│ Exp $2.3k│ Exp $4.5k   │ Exp $23.5k │ Exp $40.5k    │  ─    │  ─     │ ← expected
│ [+ Add]  │ [+ Add]     │ [+ Add]    │ [+ Add]       │       │        │
│ ── card  │ ── card     │ ── card    │ ── card       │ card  │ card   │
│ ── card  │             │ ── card    │               │       │        │
└──────────┴─────────────┴────────────┴───────────────┴───────┴────────┘
```

Won and Lost columns are narrower (≈ 70 % width of active columns), muted header text, no "+ Add". Card:

```
┌────────────────────────────┐
│ ▎Deal name                 │  ← left stripe: stage color (Raspberry if late)
│  Organization              │
│  Main contact              │
│  $12,450     Mar 14, 2026  │  ← date in Raspberry if past and not Won/Lost
└────────────────────────────┘
```

### Interaction patterns

- **Add / Edit.** Modal dialogs (keeps you on the current page). React Hook Form + Zod for validation. Required fields marked, errors inline. Cancel + Save in the footer, Save is Sea Green primary.
- **Delete.** Modal confirm dialog with explicit copy: *"Delete Acme Corp? Its 3 contacts and 2 deals will stay but lose the link to this organization."* Delete button is Raspberry.
- **Drag and drop (pipeline).** `@dnd-kit/sortable`. Visual placeholder shows the drop position; totals above the column recompute as the card is held over the column (preview), and commit on drop. On drop, one API call updates `stage` and/or `column_position` atomically.
- **Sort toggle.** Click once asc, twice desc, three times clears to default. Indicator chevron in the header cell.
- **Keyboard.** Esc closes any modal; Enter in a form field submits.

---

## Technical design

### Data model (SQLAlchemy Core tables)

- `organizations(id, name, website, industry, notes, created_at, updated_at)`
- `contacts(id, organization_id → organizations.id NULLABLE ON DELETE SET NULL, name, email, phone, job_title, status, created_at, updated_at)`
- `deals(id, organization_id → organizations.id NULLABLE ON DELETE SET NULL, main_contact_id → contacts.id NULLABLE ON DELETE RESTRICT, name, stage, value_cents, probability_pct, probability_user_set, expected_close_date, actual_close_date, column_position, created_at, updated_at)`
- `activities(id, contact_id → contacts.id NULLABLE ON DELETE CASCADE, deal_id → deals.id NULLABLE ON DELETE CASCADE, type, description, happened_at, follow_up_date, done, created_at, updated_at)`

ON DELETE SET NULL on `organization_id` columns implements the "org delete unlinks" rule. ON DELETE RESTRICT on `main_contact_id` enforces the "can't delete a contact who is a deal's main contact" rule, which the UI surfaces in the confirm dialog.

`column_position` is a float. New card at top of column = `min(column_position where stage = X) - 1.0`. Moved between neighbors A and B = `(A.position + B.position) / 2`. Re-sequence on write only if we detect precision degradation — unlikely at this scale.

### API

Base: `/api`. All responses JSON, snake_case keys, ISO 8601 for dates.

Standard REST per resource — organizations, contacts, deals, activities:

- `GET /api/<resource>?search=&sort=&status=`
- `POST /api/<resource>`
- `GET /api/<resource>/{id}` — detail; organizations also include `contacts` and `deals`.
- `PATCH /api/<resource>/{id}`
- `DELETE /api/<resource>/{id}` — returns 409 with a structured body if blocked (e.g. contact is a deal's main contact).

Custom:

- `POST /api/deals/{id}/move` body `{ stage?: string, position: "top" | "bottom" | { before_deal_id?: int, after_deal_id?: int } }` — atomic stage + position update; triggers stage-change side effects on the server.
- `POST /api/activities/{id}/done` body `{ done: bool }`.
- `GET /api/dashboard` — a single shaped payload:
  ```jsonc
  {
    "kpis": { "open_value_cents": …, "open_expected_cents": …, "won_this_month_count": …, "won_this_month_cents": … },
    "won_by_month": [{ "month": "2026-11", "count": …, "revenue_cents": … }, …],
    "open_by_stage": [{ "stage": "new", "value_cents": …, "count": … }, …],
    "funnel": [{ "stage": "new", "value_cents": …, "count": … }, …],
    "recent_activity": [ … up to 10 activities, newest first … ],
    "follow_ups": [ … activities with follow_up_date <= today AND NOT done, newest first … ]
  }
  ```

### Frontend architecture

- **React 18 + Vite + TypeScript** (per tech stack).
- **Routing**: `react-router-dom` v6.
- **Data fetching**: TanStack Query. Query keys per resource; mutations invalidate relevant queries so dashboard figures and pipeline totals refresh after a change.
- **Table**: `@tanstack/react-table`.
- **Charts**: Recharts.
- **Drag-and-drop**: `@dnd-kit/core` + `@dnd-kit/sortable`.
- **Forms**: React Hook Form + Zod.
- **Styling**: Tailwind CSS with the brand palette extended in `tailwind.config.ts`. Instrument Sans, Instrument Serif, JetBrains Mono loaded via `@font-face` from `frontend/public/fonts/`.
- **HTTP**: a thin `apiClient` wrapper over `fetch` living in `frontend/src/lib/api.ts`.

Folder shape (indicative):

```
frontend/src/
├── app/            # router, root layout, providers
├── pages/          # dashboard, organizations, contacts, deals, pipeline + detail pages
├── components/     # shared (Table, Modal, ConfirmDialog, Pill, Timeline, Kpi, Card)
├── features/       # per-resource hooks, forms, schemas
├── lib/            # api client, date/money formatters
└── styles/         # tailwind entry, fonts
```

### Backend architecture

- **FastAPI**, routers per resource (`backend/app/routes/{organizations,contacts,deals,activities,dashboard}.py`).
- **SQLAlchemy Core** queries (no ORM; per tech stack). Table definitions in `backend/app/db/tables.py`. A single session dependency.
- **Pydantic v2** request/response models in `backend/app/schemas/`.
- **Services**: `deals_service.move_deal(...)` encapsulates the stage/position/activity/probability/close-date logic.
- **Seeding**: `backend/app/seed.py`. `npm run seed` invokes `uv run python -m app.seed`. Prompts unless `--force`.
- **Dev run**: `uv run uvicorn app.main:app --port 8000 --reload`. Frontend Vite dev server on 5173 with a proxy forwarding `/api` to `:8000`.

### Testing (per tech stack)

- **Backend unit tests (pytest)**: CRUD per resource, org-delete unlink behavior, contact-delete-with-main-contact RESTRICT, `deals_service.move_deal` side effects (activity, probability, close date), `dashboard` aggregates.
- **Frontend unit tests (Vitest)**: money and date formatters, Zod schemas, pipeline sort math, chart data shaping.
- **E2E (Playwright)**: one golden-path test per success criterion in intent.md (dashboard loads with sample data; add/search/sort/edit/delete a contact; drag a deal across stages; log a follow-up and see it on the dashboard). Playwright starts the full app itself and uses a separate test database so running tests never changes your data.

### Sample data (seeded fresh on `npm run seed`)

- 8 organizations across industries (SaaS, manufacturing, retail, logistics, healthcare, media, finance, non-profit).
- 20 contacts: 5 leads, 5 qualified, 10 customers; most linked to an org, 1–2 as organization-less leads.
- 15 deals: 2 New, 2 Qualified, 3 Proposal, 2 Negotiation, 4 Won (spread across the last 6 months), 2 Lost. 2–3 of the open deals have an expected close date already past, so late-deal styling is visible on first run.
- 40 activities mixed across notes / calls / emails / stage changes, with ~10 open follow-ups (some due today, some overdue, some in the next week to prove that only today/overdue show on the dashboard) and ~10 done follow-ups to populate the timelines.
