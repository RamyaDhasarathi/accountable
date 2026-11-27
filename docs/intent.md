# Intent: the Accountable MVP

## Problem

A small business keeps track of its customers and sales in spreadsheets, inboxes and people's heads. Nobody can see at a glance which companies we deal with, who our contacts are, what's in the sales pipeline, what happened last with a customer or what needs doing next.

## Proposed outcome

Accountable is a business management system: a sales CRM that will grow into a full Business OS, including ERP. This first version, the MVP, is a complete sales CRM for one person, running on their own computer. Think of it as a private Salesforce that does the everyday CRM essentials really well. It should feel sharp, modern and professional, and be a pleasure to use.

### Five sections

- **Dashboard**, the landing page: how sales are going at a glance. Deals won and revenue won month by month across the last twelve months on a rolling window, the open pipeline and its expected revenue (each deal's value times its probability of close), a sales funnel showing how much value reaches each stage, the ten most recent entries from across all timelines (activities and deal stage changes, mixed into one list newest first), and the follow-ups that are due today or overdue. It should be visually stunning, with at least a line chart, a bar chart and a visual of the pipeline. Which figures each one shows, and how, is the designer's call. With no records in the system, the dashboard renders empty charts and a short hint about adding data or running the reset command.
- **Organizations**: the companies we do business with. Open one to see its contacts and deals.
- **Contacts**: the people we deal with, including leads and customers, with a filter by status. Open one to see their organization and a timeline of everything that has happened with them.
- **Deals**: the potential sales, with each one's stage, value and close date. Open one to see its details and its timeline. A deal still open after its expected close date stands out, in the table and on its pipeline card.
- **Pipeline**: the deals as cards on a board, one column per stage. All six stages have a column, with Won and Lost at the end and styled distinctly so the active pipeline dominates the view. On first load, cards in each column are sorted by deal value, highest first; once the user drags a card, that column's order is kept exactly as it was dropped. Drag a card to another column to change the deal's stage, or within a column to change its place; a card can be dropped anywhere in a column, and it stays where it was dropped. A new deal can be added straight into a column, at that stage, and lands at the top of the column. The board shows the total value and expected revenue of the deals still open, each column shows its own, and the figures change as soon as a card moves.

Every table has a search box, columns you can sort by clicking their headings, a way to add a new record, and edit and delete on each row. That's how we add a new deal, a new lead or a new customer. The search box filters the table as you type, across each table's key identity fields (such as name, email, industry or the linked organization). Deleting asks first, and says what will happen to the records linked to the one being deleted. Deleting an organization keeps its contacts and deals but removes their link to it; deleting a contact or a deal removes it outright. Activities logged against a deleted contact or deal are kept but no longer linked, and will scroll off the dashboard's recent list as newer entries arrive. A contact who is the main contact on any deal can't be deleted directly; the delete dialog explains why and points to the deals that need reassigning or deleting first.

From any contact or deal you can log an activity (a note, call or email) and give it a follow-up date. An activity's "when it happened" date is today or in the past; future work is scheduled by setting a follow-up date on an existing activity. A follow-up shows on the dashboard as a task until it's marked done, at which point it disappears from the dashboard; the activity itself stays on the contact's or deal's timeline. Activities can be edited and deleted too. When a deal moves to another stage, including Won or Lost, an entry such as "Moved from Proposal to Negotiation" appears in its timeline and in the dashboard's recent activity by itself. Stage changes are logged the same way whether the deal was moved by drag-and-drop on the pipeline or by editing the deal from any table. Moving a deal to Won or Lost prompts for the actual close date, which defaults to today and can be changed before confirming.

### Four kinds of record

- **Organization**: a company we do business with. Name, website, industry and notes. An organization has many contacts and many deals.
- **Contact**: a person we deal with. Name, email, phone, job title, the organization they belong to (optional, so an independent lead can be added before an organization is), and a status (lead, qualified or customer). A lead is a contact with the lead status, so there's no separate list of leads. Status auto-promotes from the contact's deals: a lead becomes qualified when any of their deals reaches the Qualified stage or later, and becomes a customer when any of their deals is marked Won. The user can override the status by hand from the contact's edit form.
- **Deal**: a potential sale. Name, the organization and the main contact it is with (both required), its stage (New, Qualified, Proposal, Negotiation, Won or Lost), its value in US dollars, its probability of close, and its expected or actual close date. Each stage has a usual probability of close — New 10%, Qualified 25%, Proposal 50%, Negotiation 75%, Won 100%, Lost 0% — and a deal takes its new stage's probability when it moves; a probability set by hand is kept until the stage changes.
- **Activity**: something that happened, or needs to happen, with a contact or deal. Type (note, call or email), the contact or deal it relates to, a description and when it happened, and optionally a follow-up date and whether it's done.

### Sample data

Accountable comes with realistic sample data, so every screen looks alive the first time it starts: around 8 organizations across several industries, around 20 contacts at every status, around 15 deals at every stage (including deals won and lost over the past months, deals expected to close in the months ahead and a few running late), and around 40 activities with some follow-ups due today and some overdue.

### Look and feel

The look follows Accountable's brand guidelines, which take priority over any general design guidance. The MVP is light mode, designed for a laptop or desktop screen.

A few brand decisions worth setting here so they're not revisited:

- Instrument Sans for headings and body, Instrument Serif for the occasional tagline or quote, JetBrains Mono for figures, dates, deal values and identifiers.
- Panels and cards are white on a `#F0F4F5` page, rounded, with no outlines or edge borders.
- The four active pipeline columns (New, Qualified, Proposal, Negotiation) take Sea Green, Marigold, Coral and Cerulean in that order; Won and Lost sit at the end, muted and distinct so the active pipeline dominates.
- Overdue deals and overdue follow-ups are highlighted in Raspberry wherever they appear (pipeline cards, deals table, dashboard task list).
- Copy is plain business English, short labels, no exclamation marks. Money is always shown with its currency, for example $12,500.

## Affected users and systems

- One salesperson, using Accountable on their own computer every day. The rest of the sales team joins later.
- No other systems are involved yet.

## Constraints

- The technology in `docs/TECH_STACK.md`.
- It runs locally with one documented command that works on Mac, Linux and Windows, and needs no internet connection to use.
- Every change is kept in one SQLite file at a documented location on the user's computer; the file can be copied to back up or move to another machine, and every time the app starts it shows every change made before.
- One documented command resets the data to the sample data, to start again from scratch. The command asks for confirmation before wiping current data.
- Not in the MVP: sign-in, user accounts or several users; a dark mode or a layout for phones; AI features; email, calendar or phone integrations; currencies other than US dollars; reports beyond the dashboard; tags or custom fields; changing the pipeline stages; importing or exporting data.

## Success criteria

1. Someone non-technical can start Accountable with the one documented command, open it in a browser and land on the dashboard, with sample data on every screen.
2. Organizations, contacts (leads, qualified contacts and customers) and deals can each be added, found by searching, sorted, edited and deleted from their tables, and every change is still there after a refresh and after a restart. Deleting asks first and explains what happens to linked records. The reset command asks for confirmation and then brings back the sample data.
3. Contacts can be filtered by status, and each record's page shows the records it's linked to.
4. Dragging a deal to another column on the pipeline changes its stage and its probability of close (to the new stage's usual figure, unless a figure was set by hand), and the deals list shows both. Moving a deal to Won or Lost prompts for the actual close date, which defaults to today. A card dropped anywhere in a column, including higher or lower in its own column, stays there after a refresh. The board's and the columns' totals and expected revenue change as soon as the card moves. A deal added in a column starts at that stage and appears at the top of the column, and overdue deals stand out in Raspberry. Won and Lost have their own columns at the end of the board, styled distinctly.
5. An activity or follow-up logged on a contact or deal appears in its timeline, newest first, and so does an entry for each change of stage — whether the stage was changed from the pipeline or from an edit form. Follow-ups due today or already overdue show on the dashboard as tasks until they're marked done, at which point they disappear from the dashboard.
6. The dashboard's figures match the data over the last twelve months, and they reflect a deal marked won or a new follow-up. With no records in the system, the dashboard renders empty charts and a short hint about adding data or running the reset command.
7. Every screen is sharp, modern and professional, and follows the brand. The dashboard is visually stunning, with a line chart, a bar chart and a visual of the pipeline.
8. Before it's called done, someone has used it end to end in a real browser, the way a salesperson would: every section and every action above, each screen checked by eye, with no errors in the browser's console. Passing tests is necessary, but it isn't enough.

## Open questions

- Sign-in, several people sharing the same data, and a record of who did what are for a later intent.
- Making Accountable available to people beyond the computer it runs on is for later too.
