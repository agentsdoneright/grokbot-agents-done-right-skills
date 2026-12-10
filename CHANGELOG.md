# Changelog

All notable changes to this skills bundle are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Project version lives in `config/product.yaml`. Each skill has its own `version`
in frontmatter (and the same value at the start of its `description`).

## [Unreleased]

### Docs — skill reference pages

- Skills pack **Introduction** (`docs/introduction.mdx`) as the first Skills nav
  group: Sheets-on-Drive month state (no user database), no programming for
  day-to-day, version-controlled pack, stay-in-the-loop Reconcile then Apply,
  Quick start CTA, connectors, day-to-day vs sub-skills, how to ask, Customizable
  in brief, and next links.
- Nested **Profile and skill templates**
  (`docs/introduction/profile-and-templates.mdx`) for `config/profile.yaml` and
  `{…}` placeholders (moved off the Introduction page).
- New Mintlify skill docs under `docs/`: Bank reconciliation master page,
  detail pages for Reconcile / Apply / Import / Categorise / Match / Find Unpaid,
  and Custom Skills (Repo update check, Private repo copy). Each detail page
  lists copy-paste run phrases and expected output. Nav in `docs/docs.json` and
  root `docs.json` uses nested Skills groups (Guides, Bank reconciliation with
  Sub-skills submenu, Custom Skills).
- Master hubs for **Sub-skills** (`docs/bank-reconciliation/sub-skills.mdx`) and
  **Custom Skills** (`docs/custom-skills.mdx`) as Mintlify group `root` pages so
  those menu items open docs like Bank reconciliation.
- Skill detail pages: **Notes** under Prerequisites (operator-facing behaviour);
  Apply includes **Personal Expense** one-time vs always mapping and **No
  Invoice Needed** notes.
- Prerequisites: Gmail access for live email on **Reconcile Bank Statement** and
  **Match invoices** (aligned with Find Unpaid; not needed for sample/demo).
- Notes enrichment: Match email window (~2 weeks) and full Drive search order;
  Find Unpaid `email_after`, grace 4/10 + Config/skill how-to-change; Import
  template version gate; Categorise Invoice Required / Type defaults; Apply Bank
  SoT and skip-on-ambiguous; Repo update Not-now / merge choices; Private repo
  name clash / no public push.
- Notes intro on each skill detail page links to the skill Markdown on the public
  GitHub repo.
- `scripts/check-docs-links.py`: treat Mintlify group `root` pages as valid
  navigation paths.

### Apply spreadsheet updates — Personal Expense one-time vs always

- **Apply spreadsheet updates (1.4.0):** Summary **Personal Expense** checkbox
  and Bank Category edits to Personal Expense are **one-time** on Bank only by
  default — do **not** silently amend `Counterparty-Category`. After the Bank
  update, ask once per counterparty whether it should **always** be categorized
  as a personal expense; update the mapping only on Yes. Ordinary (non-Personal)
  mapping mismatches keep the existing which-category-wins ask.

### Leave test mode — keep practice Config dates; suggest folder delete

- **Bookkeeping test (1.3.1) / Guided demo (1.5.1):** Leave test mode only
  deactivates the session — **do not** blank Config **Today** on Nov/Dec
  practice sheets. Finale suggests deleting the November and December sample
  Drive month folders and shares real folder links. README / demo docs aligned.

### Import — seed prior unpaid onto new month Summary

- **Import bank CSV (1.3.0):** on **new** month only, after lookup-tab overlay,
  copy open **Unpaid Expense / Unpaid Revenue** data rows from the previous
  month’s Summary into the new sheet (Status formulas on new Config; no Bank /
  Missing / Config copy). Re-import does not re-seed unpaid.
- **Find Unpaid Invoices (1.7.1):** prose — Import may seed prior unpaid; still
  read prior Summary for settlement/clear and rewrite target after settle.
- Tutorial, expected-results Phase 4, guided demo / December test / demo docs
  aligned.

### Guided demo — coach December + auto leave test mode

- **Guided demo (1.5.0 / 1.5.1):** after November Update, required bridge into
  December; Step 3 talks the operator through the December reconcile. Finale
  **automatically** runs Leave test mode (no “are you done?” ask). 1.5.1 keeps
  practice Config dates and suggests deleting Nov/Dec sample Drive folders with
  links (see Leave test mode section above).

### Find Unpaid / Match — prior-month unpaid settlement

- **Find Unpaid Invoices (1.7.0 / 1.7.1):** read previous-month Summary unpaid
  rows; when a payment Debit/Credit matches on another month’s Bank, clear that
  prior unpaid row, **move** the invoice PDF into the payment month’s
  Expenses/Revenue folder, and set the Bank **Invoice** link. 1.7.1 notes Import
  may seed prior unpaid onto the new month.
- **Match invoices (1.4.1):** after Unfiled / current-month folder, also check
  the previous month’s Expenses/Revenue and **move** a matching PDF into the
  current month when attaching (Unpaid Summary clear remains Find Unpaid).

### Bookkeeping test — December next-month demo fixtures

- **December fixtures** under `skills/bank-reconciliation/test-data/202412/`
  (bank CSV with repeating merchants, Lumen Analytics −$156.40 for Nov
  `LA-3301`, Orbit Supplies + Cascade Couriers missing; Dec inbox/sent EMLs)
  plus manual PDFs `20241212_Orbit_Supplies_OS-6102.pdf` /
  `20241218_Cascade_Couriers_CC-2290.pdf`.
- **Bookkeeping test (1.3.0):** Phase 4 staging; Leave test mode blanks Config
  **Today** on both `202411` and `202412` sheets when present.
- **Reconcile Bank Statement Test for December (1.1.0):** Phase 4 → Reconcile;
  paste `Run Reconcile Bank Statement Test for December`; asserts Lumen
  cross-month settlement.
- **Guided demo:** Step 3 / 3a after November Update; Step 3 recap claims
  Lumen settlement (Nov unpaid cleared, PDF in Dec Expenses). See also
  Guided demo 1.5.0 (auto leave test mode).
- **Reconcile Bank Statement (1.1.5):** treat December test nest / paste as
  Test/Demo for the session gate.
- README / skills README / reconciliation tutorial / expected-results Phase 4
  updated.

### Docs — Reconciliation demo

- New **Reconciliation demo** page (`docs/reconciliation-demo.mdx`): plain-language
  walkthrough of the sample bookkeeping demo with all attached screenshots (Drive
  layout, Summary / Bank Transactions, hidden reference tabs and Config, sheet
  edits, download/attach sample invoices, Update Bank Statement Test, Action Log).
  Linked from Quick start What to do next and from the Reconciliation tutorial
  “Try with test data” section; listed in `docs.json` / `docs/docs.json` between
  Quick start and the live tutorial.

### Bookkeeping test — leave test mode (demo + Reconcile gate)

- **Bookkeeping test (1.2.2):** documented **Leave test mode** — set session
  `active: false` and blank Config **Today** (label-based) on the session month
  sheet.
- **Guided demo (1.3.3):** Finale asks once if they are done; on yes, runs Leave
  test mode, then reminds live prompts; on not yet, leaves the session active.
- **Reconcile Bank Statement (1.1.4):** before the child chain, if a test session
  is active and the request is not clearly Test/Demo (or nested under a test
  orchestrator), inform the operator and ask whether to disable; on yes, Leave
  test mode then continue as live.

### Quick start — post-setup skills list and soft customise invite

- After Quick start verify, the agent lists the **major** skills (Reconcile Bank
  Statement, Apply spreadsheet updates), links the GitHub skills folder for the
  full catalog, offers the optional daily update-check routine, and soft-invites
  customisation via version control (no GitHub / “Customizable” pitch at that
  moment). Repo-update state is still written in D.11; routine creation moves to
  the Done step after the operator accepts. Docs and README match.

### Docs — How to remove everything

- New **How to remove everything** page (`docs/remove-everything.mdx`): revoke
  Grok Linked apps access, trash `/Agents Done Right`, paste the workspace-delete
  message, plus routines/scratch notes. Linked from Quick start intro / What to
  do next and from the Reconciliation tutorial Clean up section; listed in
  `docs.json` after the tutorial.
- Quick start intro now states that setup installs the shared skills pack (with
  GitHub skills link) and points to the clean-up page.

### Docs — Quick start screenshots and Drive assurance

- Refreshed Quick start screenshots (Connect → Google OAuth →
  authorization complete, daily check, Drive Accounts/Logs), with personal
  account emails/timezone labels redacted (first name “Michael” kept).
  Added bootstrap “nothing until you say yes” screenshot after the matching
  guide sentence.
- Expanded **Grant Google Drive access**: OWASP least-privilege citation,
  self-restriction to `/Agents Done Right` (Accounts + Logs), isolated Google
  account tip, and note that Agents Done Right will add architectural scoped
  access control later. Added pre-bootstrap **Whose books** step.

### Quick start — Agents Done Right routing skill

- After Quick start verify, the Bot must save a Grok Bot platform skill named
  **Agents Done Right** (description routes bookkeeping / reconciliation / unknown
  skill requests to reading workspace `AGENTS.md` first). Idempotent update if it
  already exists; not a new file under `skills/`. Daily repo-update routine is now
  step D.11. Docs and README include a re-save one-liner for existing Bots.

### Match invoices (1.4.0) / Apply spreadsheet updates (1.3.0) / Categorise (1.0.5)

- **Personal / Personal Expense** Category no longer means no invoice needed.
  Only **No Invoice Needed** (Bank Notes `No invoice needed (operator)`),
  Categories **Invoice Required** false, and bank-fee / service-fee fallbacks
  exclude rows from Missing / search / light-red.
- Summary **Personal Expense** checkbox sets Bank Category only (no Notes
  phrase). **No Invoice Needed** alone writes the Notes phrase.
- New Personal* category rows seed **Invoice Required = TRUE** (same as other
  categories); bank-fee / service-fee new rows still seed **FALSE**.
- Docs and bookkeeping-test expected-results phrasing aligned.

### Match invoices (1.3.0) / Apply spreadsheet updates (1.2.0)

- **Missing Expense Invoices** and **Missing Revenue Invoices** on Summary are
  filled with **static agent-written values** (Date, Counterparty, Amount,
  Category) from evaluated Bank candidates — no `FILTER`/`QUERY` array spills.
  Every Match / Apply Summary refresh clears prior data (and leftover formulas)
  under the headers, then rewrites or clears. Checkbox columns stay empty and
  passive.
- **Expenses by Category** Totals remain live `SUMIF` formulas (unchanged).
- Docs (`reconciliation-tutorial.mdx`) and bookkeeping-test expected results
  aligned with static missing rows.

### Action recording (1.5.0) / deferred Sheet flush

- Local JSONL appends happen as each action occurs. When
  `disk_and_sheet`, the Logs Action Log Sheet is flushed **once** at the end of
  the outermost skill run (before the final handback) — not after each child or
  staging step. Mid-run chat handoffs for progress/logging are not required.
- Reconcile Bank Statement **1.1.3**, test orchestrators **1.3.3**, Guided Demo
  **1.3.2**, and child skills Import **1.2.4** / Categorise **1.0.4** / Match
  **1.2.4** / Apply **1.1.4** / Find Unpaid **1.6.6**: continuous nested runs;
  nested children skip chat Report; standalone skills flush Sheet once at their
  own Report.

### Spreadsheet Config by label (rule 1.0.0) / Bookkeeping test (1.2.1)

- New standing rule `rules/spreadsheet-config-by-label.md`: resolve Config and
  similar sheet settings by column-A label (tables by header/title), never by
  fixed cell addresses; absolute `Config!$B$n` only after label lookup at write
  time.
- `expected-results.md` Phase 2 / Phase 3 Config and Lumen grace checks use
  **label = value** (Today / expense grace / revenue grace), not `B2`/`B3`.

### Import bank CSV (1.2.2) / Find Unpaid Invoices (1.6.4) / Reconcile Bank Statement (1.1.1)

- Removed runtime Apps Script ensure/install steps. Drive copies of the shared
  template already carry the bound Paid / Reminder Sent script; agents assume it
  is present and do not inspect or replace it on Import or Find Unpaid runs.

### Bookkeeping Guided Demo (1.3.0) / test fixtures

- Phase 1 / Phase 3 bank CSVs add **Metro Parking** (`METRO PARKING *PMT`,
  −$15.00) as a bank-only Missing Expense (no PDF / no EML) for **No Invoice
  Needed** practice.
- Guided demo **Step 1a**: tick No Invoice Needed on Metro Parking, change
  Harbor Tools Category to **Office Supplies**, then paste
  `I have updated the spreadsheet` (Apply spreadsheet updates).
- `expected-results.md`, Reconcile Bank Statement Test **1.3.1**, and Update
  Bank Statement Test **1.3.1** recaps aligned with the new Missing row and
  Apply practice.

### Docs

- Added **Quick start** guide for new Grok Bot users (create Bot, bootstrap,
  Drive access, daily update check), with screenshots under `docs/images/quick-start/`.
- `check-docs-links` ignores static image assets and accepts pages listed in this
  repo’s `docs/docs.json` before the aggregate nav cache is republished.

### Find Unpaid Invoices (1.6.3) / unpaid-checkbox-dates.gs

- Config **Today** and grace periods are resolved by **column-A label**, not fixed
  `B1`/`B2`/`B3` (so a Version row above Today no longer offsets stamps/Status).

### Quick start UX

- Setup talk (welcome, permission gate, progress) describes Drive / Sheets
  only — do not volunteer Gmail disclaimers such as “I won’t touch Gmail”.

### Match invoices (1.2.2) / Apply spreadsheet updates (1.1.2)

- Missing-invoice Bank Transactions highlights are **agent-applied** light-red
  cell fills (`#FFCDD2`) after Summary refresh — **not** conditional
  formatting. Each Match / Apply run strips blank-Invoice light-red CF rules
  (and duplicates), clears old fills, then paints only current missing
  candidates (Personal / no-invoice rows never highlighted). Shared Drive
  template cleaned of those CF rules so new months do not reintroduce them.

### License

- Replaced Apache License 2.0 with the AccessLogic OU Source License.
  Operational use remains allowed; educational or promotional reuse
  (courses, training, workshops, influencer content) requires prior
  written permission. Authorized educational/promotional use must
  attribute this project and link https://agentsdoneright.com.

### Custom overlays (Customizable)

- Workspace `custom/{skills,rules,routines}/` is the source of truth for
  operator-created and extended skills, rules, and routines (mirrored paths;
  custom wins over stock). Stock trees stay untouched.
- Profile `custom.auto_save_new` (default true): new files under `custom/` must
  be saved to the private repo. Operator can change the flag in plain language.
- New rule: `rules/custom-source-of-truth.md`. Private repo copy (1.1.0)
  creates `custom/` after verify. Sync-to-repo (1.1.0) and repo-update-check
  (1.1.0) protect/save `custom/`.

### Apply spreadsheet updates (1.1.1)

- Renamed **Sync spreadsheet mappings** → **Apply spreadsheet updates**
  (`apply-spreadsheet-updates.md`).
- Missing Expense / Missing Revenue checkboxes are passive. On apply: **No
  Invoice Needed** → Bank Notes `No invoice needed (operator)`; **Personal
  Expense** → Bank Category `Personal Expense` **and** the same Notes phrase
  (personal never needs an invoice). Does **not** auto-update Categories
  Invoice Required.
- Removed `personal-expense-checkbox.gs` and `no-invoice-needed-checkbox.gs`;
  bound project is `summary-on-edit.gs` + `unpaid-checkbox-dates.gs` only.

### Match invoices (1.2.1)

- Personal / Personal Expense Bank rows are **always** no-invoice-needed: never
  list as missing, never light-red highlight, even if Categories.Invoice
  Required is still true. Also honour Notes phrase and bank-fee fallbacks.

### Import bank CSV (1.2.1) / Find Unpaid Invoices (1.6.2) / Categorise (1.0.2)

- Script install/ensure steps updated for the two-file Apps Script set.

### Repo update check (1.0.0)

- New skill: fetch public `CHANGELOG.md`, ask before upgrading the whole repo
  source tree, and ask how to merge customized skills. Quick start creates a
  daily Grok Bot routine that runs this skill.

## [1.0.0] - 2026-11-22

Initial versioned release of the public skills bundle.

### Bank reconciliation (1.0.0)

- Initial versioned skill: monthly Google Sheets bank reconciliation, Drive /
  Gmail invoice matching, and test-mode fixtures.

### Private repo copy (1.0.0)

- Initial versioned skill: Customizable upgrade to a private standalone GitHub
  copy of the public skills repo (automatic via `gh` or manual docs path).
