# Specification: the Accountable MVP

This spec turns `docs/intent.md` into the requirements and the design that will build it. It reads alongside `.claude/skills/brand/SKILL.md` (look and feel) and `docs/TECH_STACK.md` (how it's built). Where this spec and the intent disagree, the intent wins.

## Concerns

Before design, a short list of things worth flagging:

- **Pipeline initial sort vs. drag-sort needs a nullable field.** The intent says cards sort by deal value on first load, then "once the user drags a card, that column's order is kept exactly as it was dropped." Deals need a nullable `column_position` (float): null means "never been dragged, use the value sort"; a number means "this is where it was dropped." Design below.
- **Activities on deleted parents are kept but unlinked, not cascaded.** `activities.contact_id` and `activities.deal_id` need `ON DELETE SET NULL` so the row survives, with the "at least one required" rule enforced only at creation time. An orphan activity stops appearing on any timeline but still shows briefly on the dashboard's recent list until newer entries push it off.
- **Contact status auto-promotes from deals, with a manual override.** A `status_locked` flag mirrors the pattern already used for deal probability: auto-promotion only applies when `status_locked = false`. The flag flips to true the moment the user changes status by hand in the edit form.
- **Won/Lost close date is a prompt, not a silent default.** Moving a deal to Won or Lost opens a modal with today prefilled; the drag finishes only after the user confirms. If they cancel, the drag reverts.
- **Sample data sparsity on the pipeline board.** 15 deals across 6 columns averages 2-3 per column. Active columns may look thin and Won will carry most of the historical weight. Acceptable but worth knowing.
- **`npm run seed` is destructive.** It wipes the SQLite file and re-seeds. The intent requires a confirmation prompt; `--force` skips it for tests and CI. The test suite uses a separate database file so `npm test` never touches your data.
- **Line chart needs history.** A line chart of monthly revenue needs at least three months of data to look like a chart. The seed spreads Won deals across the last six-plus months.
- **CORS between Vite and FastAPI in dev.** Simpler to proxy than to allowlist: Vite forwards `/api/*` to `http://localhost:8000`. No CORS config in dev. One config line, no surprises.

## Scope recap

A single-user, local-only sales CRM for one salesperson. Five sections — Dashboard, Organizations, Contacts, Deals, Pipeline — over four record types — Organization, Contact, Deal, Activity. Everything in `docs/intent.md § Proposed outcome` is in scope; everything in `§ Constraints → Not in the MVP` is out.

---

## Requirements

### Functional — by section

**Dashboard.** Landing page. Shows at a glance, over a rolling last-twelve-months window:

- KPI strip: open pipeline value · open pipeline expected revenue · deals won this month · revenue won this month.
- Line chart: deals won and revenue won, by month, last twelve months.
- Bar chart: open pipeline value by stage (New → Negotiation).
- Funnel visual: value reaching each stage, New → Won.
- Follow-ups panel: tasks due today or overdue, newest first, each marked done inline (disappears from the list immediately on done; the activity itself stays on its contact or deal timeline).
- Recent activity list: the ten most recent entries across the system, newest first, with notes, calls, emails and stage-change entries mixed into one list.
- Empty state: with no records in the system, the charts render empty and a short hint points to adding data or running the reset command.

**Organizations / Contacts / Deals (tables).** Each shows a sortable, searchable table of its records, with an "Add" button and inline Edit / Delete per row. Contacts additionally has a status filter (All / Lead / Qualified / Customer). Opening a row goes to its detail page.

**Detail pages.** Two columns: record fields on the left, timeline on the right (newest first). A "Log activity" button over the timeline opens a form with note / call / email, description, when it happened, and an optional follow-up date. The organization detail page also lists its contacts and its deals as inline sub-tables.

**Pipeline.** Six columns, one per stage: New, Qualified, Proposal, Negotiation, Won, Lost. Won and Lost at the end, muted and visually distinct so the active pipeline dominates. Each active column has a header (stage name, column value total, column expected total, "+ Add"). Drag within a column to reorder, drag across columns to change stage. New cards go to the top of the chosen column. On first load, cards in each column are sorted by deal value, highest first; once the user drags any card in a column, that column is kept in the order it was dropped. The board header shows total pipeline value and total expected revenue, both updating live as cards move.

### Functional — behaviors that cut across

- **Search.** Instant filter as the user types. Client-side (table sizes are small). Scopes per table:
  - Organizations: name, industry.
  - Contacts: name, email, linked organization name.
  - Deals: name, linked organization name, linked main contact name.
- **Sort.** Click a column heading to sort ascending; click again for descending; a third click clears sorting. Default sort on each table is sensible (name A→Z for orgs and contacts; expected close ascending for deals).
- **Delete.** Always confirms. The dialog names what will happen to linked records:
  - Deleting an **organization** keeps its contacts and deals but removes the link (they become organization-less).
  - Deleting a **contact** or a **deal** removes it outright. Activities logged against it are kept but become unlinked, and will scroll off the dashboard's recent list as newer entries arrive.
  - Deleting a **contact who is the main contact on any deal** is blocked: the dialog names those deals and explains they must be reassigned or deleted first.
  - Deleting an **activity** removes the entry from its timeline and from the dashboard outright.
- **Stage change (manual edit or drag).** On every stage change, the system:
  1. Inserts an Activity of type `stage_change`, description `Moved from <old> to <new>`, `happened_at = now`, linked to the deal and to its main contact.
  2. If the deal's probability was not set by hand, updates `probability_pct` to the new stage's default (10 / 25 / 50 / 75 / 100 / 0).
  3. If the new stage is Won or Lost, prompts for the actual close date (defaults to today, user can change before confirming); the move is committed only on confirm. If cancelled from the pipeline, the card snaps back; if cancelled from the edit form, the stage change is not saved.
  4. If the new stage is Qualified or later, recomputes the main contact's status (lead → qualified); if Won, recomputes to customer. Both subject to the status lock (see below).
- **Follow-up done.** Toggling `done = true` on an activity hides it from the dashboard follow-ups panel. The activity, with its done state, stays on the contact's or deal's timeline. Un-toggling restores it.
- **Activity dates.** "When it happened" is today or any past date — future datetimes are rejected at the form and at the API. Future work goes on an existing activity as a follow-up date, which has no such restriction.
- **Contact status auto-promotion.** When a deal's stage changes, the main contact's status is recomputed unless the user has locked it:
  - Any of the contact's deals at Won → customer.
  - Otherwise, any at Qualified, Proposal, Negotiation or Won → qualified.
  - Otherwise → lead.
  Setting the status by hand from the contact's edit form locks it (`status_locked = true`), so auto-promotion stops for that contact. Clearing the override (choosing "Auto" in the status field) unlocks it.
- **Persistence.** Everything is kept across refresh and restart in a single SQLite file at `backend/data/accountable.db`. Copying the file backs up or moves the data to another machine. `npm run seed` resets the file to the sample data after a confirmation prompt; `--force` skips the prompt for tests and CI.

### Data — records and rules

Field lists below are the fields a user sees or sets; `id`, `created_at`, `updated_at` apply to every record.

**Organization.** Name (required) · Website · Industry · Notes.

**Contact.** Name (required) · Email · Phone · Job title · Organization (optional) · Status (lead / qualified / customer, required) · Status locked (bool, system-managed from the edit-form override). A lead is a contact whose status is lead — there is no separate record type.

**Deal.** Name (required) · Organization (required) · Main contact (required) · Stage (New / Qualified / Proposal / Negotiation / Won / Lost, required) · Value in USD (required, stored in cents) · Probability of close (0-100) · Probability locked (bool, system-managed) · Expected close date (required) · Actual close date (set at the Won/Lost prompt) · Column position (float, nullable; null until the card is first dragged).

**Activity.** Type (note / call / email / stage_change) · Linked contact (nullable) · Linked deal (nullable) · Description · Happened at (datetime, required, ≤ now) · Follow-up date (optional) · Done (bool, follow-ups only). At creation, at least one of contact or deal is required; once either parent is deleted that link is cleared, and an activity may legitimately end up with neither.

Default stage probabilities: New 10 · Qualified 25 · Proposal 50 · Negotiation 75 · Won 100 · Lost 0. When the stage moves, probability inherits the new stage's default unless `probability_locked = true`. Setting probability by hand in the edit form flips the lock on; selecting "Use stage default" clears it.

### Non-functional

- Runs offline. No network calls at runtime. Instrument Sans, Instrument Serif and JetBrains Mono are self-hosted from `frontend/public/fonts/` so a fresh install has no Google Fonts round-trip.
- Local-first. SQLite file at `backend/data/accountable.db`. Tests use a separate `backend/data/test.db` created fresh per run.
- Platforms: Mac, Linux, Windows. `npm run dev`, `npm test`, `npm run seed` behave identically everywhere.
- Viewport: laptop / desktop, ≥ 1200 px. Light mode only.
- Browsers: current Chrome, Edge, Firefox, Safari.

---

## Design

### Information architecture

```
Shell
├── Sidebar (left, 240 px)
│   ├── Accountable mark
│   ├── Dashboard         /
│   ├── Organizations     /organizations
│   ├── Contacts          /contacts
│   ├── Deals             /deals
│   └── Pipeline          /pipeline
└── Main
    ├── Topbar (56 px): section title · primary action (e.g. "Add deal")
    └── Content area
```

Detail pages live under their section (`/organizations/:id`, `/contacts/:id`, `/deals/:id`) with the section highlighted in the sidebar. The topbar's primary action is contextual: "Add organization" on `/organizations`, "Log activity" on a contact detail page, and so on.

### Visual design (from `.claude/skills/brand/SKILL.md`)

- **Background** `#F0F4F5`. **Panels** white, rounded (12 px), no outline and no edge borders. Depth comes from a soft shadow, never a line. No one-edge borders, no single-line borders at the top of the page.
- **Fonts.**
  - **Instrument Sans** for headings and body.
  - **Instrument Serif** for occasional accent lines — the dashboard's tagline / greeting, a pull-quote in an empty state. Used sparingly.
  - **JetBrains Mono** for figures, dates, deal values and identifiers: 16 / 20 inline, 36 / 40 for KPI numbers.
- **Colors.**
  - Primary action buttons: Sea Green with Midnight text, darkened on hover.
  - Secondary buttons: Marigold outline with Midnight text.
  - Danger (delete): Raspberry with white text.
  - Body text on white: Midnight `#073B4C`; secondary text at 70 % opacity.
  - Sea Green and Marigold are too bright for small text on white, so they are darkened for headings and body; the brand swatches stay bright only in chart marks, stage pills and column headers.
- **Pipeline column palette.** From the brand's "three side by side, then Cerulean fourth":
  - New: Sea Green `#06D6A0`
  - Qualified: Marigold `#FFC145`
  - Proposal: Coral `#F78C6B`
  - Negotiation: Cerulean `#118AB2`
  - Won: muted, Sea Mist `#CDD8DB` panel with a darkened Sea Green check mark in the column header.
  - Lost: muted, Sea Mist panel with Midnight text, no accent mark.
  Won and Lost headers are at 60 % opacity text, narrower (≈ 70 % the width of the four active columns), with no "+ Add" button, so the eye reads the active pipeline first.
- **Raspberry is the overdue signal.** `#EF476F` is used for overdue deals and overdue follow-ups wherever they appear:
  - Pipeline card: Raspberry left stripe (replaces the stage-color stripe) and Raspberry close date.
  - Deals table: the expected close date cell reads in Raspberry.
  - Dashboard follow-ups panel: the due-date pill reads in Raspberry.
- **Charts.** Series cycle Sea Green → Marigold → Coral → Cerulean → Raspberry, in that order. The line chart's "deals won count" and "revenue won" series use Sea Green and Marigold. The bar chart maps bars to the stage palette directly (New / Qualified / Proposal / Negotiation). The funnel uses the same stage colors stepping down to a Sea Green Won.
- **Tone.** Plain business English. Short labels, no jargon, no exclamation marks. No "It's not X. It's Y." phrasing. Money always shown with its currency and thousands separators (`$12,500`). Dates as `Nov 27, 2026`.

### Page layouts

**Dashboard** (12-col grid, 24 px gutters):

```
┌─ KPI x 4 ────────────────────────────────────────────────┐
├─ Line chart (won by month, 12-month rolling)─┬─ Follow-ups panel ──┤
│   8 col                                        4 col                │
├─ Bar chart (open by stage) ─┬─ Funnel ────────────────── ┤
│   6 col                       6 col                       │
├─ Recent activity (10 entries, newest first) ───────────── ┤
│   12 col                                                  │
└───────────────────────────────────────────────────────────┘
```

When the database holds no records, charts render in their empty shells and a single centered line — set in Instrument Serif over `#F0F4F5` — reads: *"Add a deal to see this come alive, or run `npm run seed`."* The reference to the seed command is plain text, not a button.

**Table pages** (organizations / contacts / deals):

```
Topbar:  [Section name]                   [Add +]  [Search ─────── 🔍]
Filters (contacts only): [All] [Lead] [Qualified] [Customer]
Panel:
  Table rows with sortable headers, row-hover actions: [Edit] [Delete]
```

No pagination in the MVP. Vertical scroll inside the panel. Status pills in the contacts table use Cerulean for lead, Marigold for qualified, Sea Green for customer. Overdue dates in the deals table read Raspberry.

**Detail pages** (two-col, 8/4):

```
Left (fields panel)                       Right (timeline panel)
┌──────────────────────────┐              ┌─────────────────────┐
│ Name · Website · Industry│              │ [Log activity +]    │
│ Notes                    │              │ ─ Activity entry    │
│ [Edit]                   │              │ ─ Stage change      │
└──────────────────────────┘              │ ─ …                 │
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

Card:

```
┌────────────────────────────┐
│ ▎Deal name                 │  ← left stripe: stage color, Raspberry if overdue
│  Organization              │
│  Main contact              │
│  $12,500     Nov 27, 2026  │  ← date in Raspberry if past and not Won/Lost
└────────────────────────────┘
```

### Interaction patterns

- **Add / Edit.** Modal dialogs (keeps the user on the current page). React Hook Form + Zod for validation. Required fields marked, errors inline. Cancel + Save in the footer, Save is Sea Green primary.
- **Delete.** Modal confirm dialog with explicit copy, for example: *"Delete Acme Corp. Its 3 contacts and 2 deals will stay but lose the link to this organization."* The delete button is Raspberry. When the delete is blocked (contact who is a main contact on a deal), the dialog lists the blocking deals with inline links and no delete button.
- **Won/Lost close date prompt.** A compact modal with "Close date for this deal" and a date input defaulting to today. "Confirm" commits the move; "Cancel" reverts the pipeline drag or discards the edit-form stage change.
- **Drag and drop (pipeline).** `@dnd-kit/sortable`. A visual placeholder shows the drop position; column totals recompute in a preview as the card is held over a column, and commit on drop. On drop, one API call updates `stage` and `column_position` atomically. If the drop target is Won or Lost, the close-date modal opens before the API call.
- **Sort toggle.** Click once asc, twice desc, three times clears to default. Indicator chevron in the header cell.
- **Keyboard.** Esc closes any modal. Enter in a form field submits.

---

## Technical design

### Data model (SQLAlchemy Core tables)

- `organizations(id, name, website, industry, notes, created_at, updated_at)`
- `contacts(id, organization_id → organizations.id NULLABLE ON DELETE SET NULL, name, email, phone, job_title, status, status_locked, created_at, updated_at)`
- `deals(id, organization_id → organizations.id NULLABLE ON DELETE SET NULL, main_contact_id → contacts.id NULLABLE ON DELETE RESTRICT, name, stage, value_cents, probability_pct, probability_locked, expected_close_date, actual_close_date, column_position, created_at, updated_at)`
- `activities(id, contact_id → contacts.id NULLABLE ON DELETE SET NULL, deal_id → deals.id NULLABLE ON DELETE SET NULL, type, description, happened_at, follow_up_date, done, created_at, updated_at)`

The ON DELETE SET NULL on `organization_id` implements the "org delete unlinks" rule. ON DELETE SET NULL on the activity FKs implements "kept but no longer linked." ON DELETE RESTRICT on `main_contact_id` implements the "can't delete a contact who is a deal's main contact" rule, which the UI surfaces in the confirm dialog.

`column_position` is a nullable float.
- `NULL` means the card has never been dragged in its current column; it sorts by `value_cents DESC`.
- Once set, the column is sorted by `column_position ASC`, so the top of the column is the smallest number.
- New card into a column = `min(column_position where stage = X) - 1.0` across cards whose `column_position IS NOT NULL`; if the column has none set, the new card's position starts at `0.0` and the remaining cards keep sorting by value until one of them is dragged.
- Dropped between neighbors A and B = `(A.position + B.position) / 2`. Re-sequence on write only if precision degrades (unlikely at this scale).
- Moving a card to a new stage clears any value-sort tie-break: its new column keeps whatever rule was in effect (null-sort or position-sort) and the card slots in using the normal drop-position math.

### API

Base `/api`. All responses JSON, snake_case keys, ISO 8601 for dates.

Standard REST per resource — organizations, contacts, deals, activities:

- `GET /api/<resource>?search=&sort=&status=`
- `POST /api/<resource>`
- `GET /api/<resource>/{id}` — detail; organizations also include `contacts` and `deals`; contacts and deals also include their timeline.
- `PATCH /api/<resource>/{id}` — sets `status_locked` on contacts when the status changes; sets `probability_locked` on deals when the probability changes.
- `DELETE /api/<resource>/{id}` — returns 409 with a structured body if blocked (contact is a deal's main contact; dial names the deals).

Custom endpoints:

- `POST /api/deals/{id}/move` body:
  ```jsonc
  {
    "stage": "won",                      // optional; absent means same stage, position-only move
    "position": "top" | "bottom"
             | { "before_deal_id": 42 }
             | { "after_deal_id": 17 },
    "actual_close_date": "2026-11-27"    // required when stage ∈ {won, lost}
  }
  ```
  Atomic: updates `stage`, `column_position`, `probability_pct` (if not locked), `actual_close_date` (on Won/Lost), inserts the `stage_change` activity, and recomputes the main contact's status (if not locked). Returns the updated deal and the inserted activity.
- `POST /api/activities/{id}/done` body `{ "done": true | false }`.
- `GET /api/dashboard` — a single shaped payload scoped to the last 12 months:
  ```jsonc
  {
    "empty": false,                      // true when zero records exist
    "kpis": {
      "open_value_cents": …,
      "open_expected_cents": …,
      "won_this_month_count": …,
      "won_this_month_cents": …
    },
    "won_by_month": [{ "month": "2026-11", "count": …, "revenue_cents": … }, …],  // 12 entries
    "open_by_stage": [{ "stage": "new", "value_cents": …, "count": … }, …],
    "funnel":       [{ "stage": "new", "value_cents": …, "count": … }, …],
    "recent_activity": [ /* up to 10, newest first, notes/calls/emails/stage_change mixed */ ],
    "follow_ups":      [ /* activities with follow_up_date ≤ today AND NOT done, newest first */ ]
  }
  ```

### Frontend architecture

- **React 18 + Vite + TypeScript** per tech stack.
- **Routing**: `react-router-dom` v6.
- **Data fetching**: TanStack Query. Query keys per resource; mutations invalidate relevant queries so dashboard figures and pipeline totals refresh after a change.
- **Table**: `@tanstack/react-table`.
- **Charts**: Recharts.
- **Drag-and-drop**: `@dnd-kit/core` + `@dnd-kit/sortable`.
- **Forms**: React Hook Form + Zod.
- **Styling**: Tailwind CSS. The brand palette (Sea Green, Marigold, Coral, Cerulean, Raspberry, Midnight, Sea Mist) extended in `tailwind.config.ts` along with `#F0F4F5` as `page`. Instrument Sans, Instrument Serif and JetBrains Mono loaded via `@font-face` from `frontend/public/fonts/` and set as `font-sans`, `font-serif` and `font-mono`.
- **HTTP**: a thin `apiClient` wrapper over `fetch` in `frontend/src/lib/api.ts`.
- **Formatters**: `formatMoney(cents)` → `$12,500`; `formatDate(iso)` → `Nov 27, 2026`; `isOverdue(date)` → bool, used to switch the stripe and date colors.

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

- **FastAPI**, routers per resource at `backend/app/routes/{organizations,contacts,deals,activities,dashboard}.py`.
- **SQLAlchemy Core** queries (no ORM; per tech stack). Table definitions in `backend/app/db/tables.py`. A single session dependency.
- **Pydantic v2** request / response models in `backend/app/schemas/`.
- **Services**:
  - `deals_service.move_deal(...)` — the atomic stage/position/probability/close-date/activity side-effect routine behind `POST /api/deals/{id}/move`.
  - `contact_status_service.recompute(contact_id)` — reads the contact's deals and applies the auto-promotion rules unless `status_locked`.
  - `dashboard_service.build(...)` — assembles the single-payload response; applies the 12-month window and the empty-state flag.
- **Seeding**: `backend/app/seed.py`. `npm run seed` invokes `uv run python -m app.seed`. Prompts for confirmation unless `--force` (for tests and CI).
- **Dev run**: `uv run uvicorn app.main:app --port 8000 --reload`. Vite dev server on 5173 proxies `/api` to `:8000`.

### Testing (per tech stack)

- **Backend unit tests (pytest)**: CRUD per resource; org-delete unlink behavior; activity-parent-delete keeps-and-unlinks behavior; contact-delete-with-main-contact RESTRICT with a 409 response; `deals_service.move_deal` side effects (activity inserted, probability inherits unless locked, actual close date set on Won/Lost); `contact_status_service.recompute` promotion and lock behavior; `dashboard_service.build` aggregates for both populated and empty databases; activity happened_at future-rejection.
- **Frontend unit tests (Vitest)**: money and date formatters; `isOverdue`; Zod schemas (including the activity "at least one link at creation" rule); pipeline sort math (null → value-desc, set → position-asc); chart data shaping.
- **E2E (Playwright)**: one golden-path test per success criterion in `docs/intent.md`:
  1. Fresh start loads the dashboard with sample data on every screen.
  2. Add, search, sort, edit and delete across orgs / contacts / deals, with the delete confirmation copy and the reset confirmation.
  3. Contacts filter by status; detail pages show linked records.
  4. Drag a deal across stages (including into Won and the close-date modal); drop in-column at an exact position and verify it persists; verify overdue cards render in Raspberry; verify Won and Lost styling.
  5. Log an activity and a follow-up, mark follow-up done, verify dashboard disappearance and timeline retention; verify stage-change activities appear from both a drag and an edit-form save.
  6. Dashboard figures match the data over the last 12 months; wipe to an empty database and verify the empty state renders.
  7. Visual check (per-screen screenshots) that brand rules hold.
  8. Full end-to-end user story across every section.
  Playwright starts the full app itself and uses a separate test database so tests never touch your data.

### Sample data (seeded fresh on `npm run seed`)

- 8 organizations across industries (SaaS, manufacturing, retail, logistics, healthcare, media, finance, non-profit).
- 20 contacts: 5 leads, 5 qualified, 10 customers; most linked to an org, 1-2 as organization-less leads. Enough variety so the contacts table shows all three status pills and the status filter is worth using.
- 15 deals: 2 New, 2 Qualified, 3 Proposal, 2 Negotiation, 4 Won (spread across the last six months to give the line chart shape), 2 Lost. 2-3 of the open deals have an expected close date already past so overdue Raspberry styling is visible on first run. All 15 start with `column_position = NULL`, so first-load pipeline order is by value.
- 40 activities mixed across notes, calls, emails and stage changes. Around 10 open follow-ups: some due today, some overdue, some in the next week (to prove only today and overdue show on the dashboard). Around 10 done follow-ups to populate timelines.
