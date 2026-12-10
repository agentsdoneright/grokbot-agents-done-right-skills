---
name: Apply spreadsheet updates
version: 1.4.0
description: >-
  Version 1.4.0. Use when the user says they have updated the categories or
  spreadsheet, finished editing the reconciliation spreadsheet, wants to sync
  mappings, apply spreadsheet updates, or update mappings after manual sheet
  changes: read passive Missing Expense / Missing Revenue checkbox marks (No
  Invoice Needed → Bank Notes; Personal Expense → Bank Category Personal
  Expense only — one-time; does not imply no invoice needed; does not amend
  Counterparty-Category unless the operator confirms the counterparty is always
  personal) without changing Categories Invoice Required; snapshot Bank
  Transactions and reference tabs; detect new or renamed categories and
  counterparties; clarify rename vs new one at a time; sync Categories /
  Counterparty-* / Email matching; then refresh Summary with static Missing
  Expense / Missing Revenue rows and Expenses by Category SUMIF formulas, plus
  agent-applied light-red cell fills (never conditional formatting; strip
  conflicting CF) so no-invoice-needed rows are not flagged. Does not import
  CSV or search email. Requires an existing month sheet (Import + Categorise
  at least once).
---
# Apply spreadsheet updates

Do this Drive work under `{drive.root_path}/{drive.accounts_folder}`. Use the Google Drive and Google Sheets connectors (load their skills first). Read [`config/profile.yaml`](../../config/profile.yaml).

**Triggers (examples):** “I have updated the categories”, “I have updated the spreadsheet”, “I’ve finished updating the spreadsheet”, “I’ve finished editing the sheet”, “Apply spreadsheet updates”, “Sync my mappings”, “Sync spreadsheet mappings”, “Update mappings after my edits”.

**Prerequisites:** a month reconciliation workbook already exists (Import bank CSV and Categorise bank data have run at least once). If no sheet is found, stop and tell the operator to import/categorise first.

**Not this skill:** full Import / Categorise fill / Match invoice search — use those skills for CSV paste, first categorisation, or attaching invoices.

**Canonical Bank Notes phrase for no invoice needed:** `No invoice needed (operator)` (match case-insensitively when detecting; write this exact string when appending).

**Personal Expense category detection:** treat `Personal`, `Personal expense`, and `Personal Expense` as the same Personal Expense category (case-insensitive). When writing Bank Category from the Summary checkbox, use the canonical string **`Personal Expense`**.

## Test session (optional)

If `{workspace.local_path}/bookkeeping-test-session.yaml` exists and `active` is true, use that session’s `statement_year` / `statement_month` when locating the month sheet. Otherwise resolve the statement month from the operator (or the sheet they name).

## 1. Locate the sheet

- Open the month sheet named from `{drive.sheet_title_pattern}` under `{drive.root_path}/{drive.accounts_folder}/{drive.year_folder_pattern}/{drive.month_folder_pattern}/`.
- Resolve the transactions tab from `{drive.sheet_tab}` (often **`Bank Transactions`**; older sheets may be named `Bank`). Locate headers by name: Date | Counterparty | Category | Credit | Debit | … Invoice | Notes | Source.

## 2. Process Summary checkbox marks (before mapping sync / Summary refresh)

Missing Expense / Missing Revenue **No Invoice Needed** and **Personal Expense** checkboxes are **passive** — they do not run Apps Script. Apply them here, **before** rewriting Summary missing rows / Expenses by Category formulas (which would clear checkbox state).

### 2a. Read checked rows

On the **Summary** tab, locate **Missing Expense Invoices** and **Missing Revenue Invoices** by title/header text (not fixed coordinates). For each data row under those headers, read Date, Counterparty, Amount, Category (if present), **No Invoice Needed**, and (expense only) **Personal Expense**.

Treat a checkbox as checked when the cell is truthy (`TRUE`, `true`, `1`, or checked).

### 2b. No Invoice Needed → Bank Notes

For each checked **No Invoice Needed** row (expense or revenue):

1. Find the unique matching Bank row: same Date + Counterparty + Amount on **Debit** (expense table) or **Credit** (revenue table). If zero or multiple matches, **flag and skip** that Summary row (do not invent a match).
2. On the matched Bank **Notes** cell: if Notes already contains `No invoice needed (operator)` (case-insensitive), leave it. Otherwise append that phrase (if Notes already has text, separate with `; `).
3. Clear light-red missing-invoice highlight on that Bank row when you write the note (full reconciliation columns).
4. Do **not** change `Categories` or **Invoice Required** for this mark.

### 2c. Personal Expense → Bank Category only (one-time)

For each checked **Personal Expense** row on **Missing Expense Invoices** only:

1. Find the unique matching Bank **Debit** (Date + Counterparty + Amount). If zero or multiple matches, flag and skip.
2. Set that Bank row’s **Category** to **`Personal Expense`**. This is a **one-time** row mark only.
3. Do **not** append `No invoice needed (operator)` — Personal Category alone does **not** mean no invoice is needed. The row stays on Missing (and stays light-red) unless **No Invoice Needed** was also checked (§2b) or another no-invoice exclusion applies.
4. Do **not** change Categories Invoice Required from this checkbox (operator owns that column). New `Personal Expense` category rows get Invoice Required **TRUE** when added in §6 (same default as other categories).
5. Do **not** write, amend, or sync `Counterparty-Category` here. Permanent mapping is handled only after the always-question in §5 / §6.

If both checkboxes are checked on one expense row, apply §2c (Category) and §2b (Notes phrase) once each — Personal does not substitute for No Invoice Needed.

Count categories set to Personal Expense and Notes phrases written (from §2b only) for the final report.

## 3. Snapshot (read into memory — do not write yet)

Read once **after** §2 Bank writes (so Personal Expense / Notes are reflected) and hold for this run (no durable snapshot file unless the operator asks):

| Source | Capture |
| --- | --- |
| Transactions tab | Data rows: Date, Counterparty, Category, Credit, Debit, Notes (and Invoice if useful for matching) |
| `Categories` | Category, Type, Invoice Required |
| `Counterparty-Category` | Counterparty → Category |
| `Counterparty-Match` | Counterparty ↔ Match |
| `Counterparties` | Counterparty names (+ contact columns for preserve-only) |
| `Email matching` | Counterparty keys (and rule columns for preserve-on-rename) |
| Summary Missing Expense / Missing Revenue | Category / Counterparty from the static data rows (operator edits there are readable; Bank remains source of truth on conflict — see below) |

Build sets/maps: unique Bank categories; unique Bank counterparties; Bank Counterparty→Category; reference category names; reference counterparties.

**Source of truth for live transactions:** the transactions tab. If a Summary Missing row shows a different Category than the matched Bank Debit/Credit (same Date / Counterparty / Amount), **ask** whether to update the Bank row before syncing references. Do not silently overwrite Bank from Summary. (Exception: §2c already set Personal Expense on Bank when that checkbox was checked.)

## 4. Diff

Compare snapshot maps and list:

1. **New category candidates** — Category on Bank (or clarified Summary) not present on `Categories`.
2. **Possible category renames** — a reference Category no longer appears on any Bank row **and** a new spelling appeared (or one-for-one swap looks likely).
3. **Unused categories** — on `Categories` but not on Bank (report only; **do not delete** unless the operator explicitly asks).
4. **New counterparty candidates** — on Bank but missing from Counterparties / Counterparty-Match / Counterparty-Category.
5. **Possible counterparty renames** — same heuristic as categories.
6. **Mapping mismatches** — Bank Counterparty→Category differs from `Counterparty-Category`. Split into:
   - **Personal Expense candidates** — Bank Category is Personal Expense (see detection above) **and** `Counterparty-Category` is missing that Counterparty **or** maps it to a different (non–Personal Expense) Category. These come from §2c checkbox marks **or** an operator edit of Category on Bank Transactions. Queue the always-question in §5 — do **not** treat them as ordinary “which Category wins?” mismatches.
   - **Ordinary mismatches** — all other Bank vs `Counterparty-Category` differences (including when the mapping already says Personal Expense but Bank was changed to something else).

## 5. Clarify rename vs new (required when ambiguous)

For each ambiguous case, **one decision at a time** (prefer clickable choices / buttons; otherwise A / B). Do **not** guess.

- **Rename** `Old` → `New` — update reference tabs (and Bank / Email matching keys as needed) so the old spelling is replaced.
- **New** category or counterparty — add the new row; leave the old reference row alone.

Clear new names with no plausible old counterpart: treat as **New** without asking (still report them).

**Ordinary** Bank vs Counterparty-Category mismatches (both names already exist, Bank Category is **not** Personal Expense): ask which Category should win for that Counterparty, then sync.

### Personal Expense → always? (required)

After Bank already reflects Personal Expense for a counterparty (§2c or operator Bank edit), for each unique Counterparty in the **Personal Expense candidates** list from §4:

Ask once (prefer buttons): **Will this counterparty always be categorized as a personal expense?**

- **Yes** — in §6, set or add `Counterparty-Category` for that Counterparty to **`Personal Expense`**.
- **No** — leave `Counterparty-Category` unchanged (keep any existing non-Personal mapping; do **not** add a new Personal Expense mapping row). The Bank row(s) stay Personal Expense as a one-time categorisation.

Do **not** use the ordinary “which Category should win?” ask for these Personal Expense candidates.

## 6. Apply sync

After clarifications:

### Categories

- **New:** append Category; set Type from Debit-only / Credit-only / blank-if-both (same rules as [`categorise-bank.md`](categorise-bank.md) section 3); set Invoice Required default **TRUE** for new rows (including Personal / Personal expense / Personal Expense), or **FALSE** only for bank-fee-like / service-fee names. Do **not** overwrite Type or Invoice Required on existing unrelated rows.
- **Rename:** replace the Category string on `Categories`, `Counterparty-Category`, and any Bank rows still using the old spelling. Preserve Type and Invoice Required on that row.
- **Never** set or clear Invoice Required from Summary **No Invoice Needed** / **Personal Expense** checkboxes — that column is **always** updated manually by the operator (except the default for brand-new category rows above).

### Counterparties

- **New:** add to `Counterparties` (blank contacts) and `Counterparty-Match` (Match = raw bank string when known; else leave Match for later). For `Counterparty-Category`:
  - If Bank Category is **not** Personal Expense: seed Category from Bank as today.
  - If Bank Category **is** Personal Expense: do **not** seed `Counterparty-Category` with Personal Expense unless the operator answered **Yes** to the always-question in §5. On **No** (or if the ask has not been answered yet), leave that mapping unset — still add Counterparties / Counterparty-Match.
- **Rename:** update Counterparty key on `Counterparties` (preserve Email / Phone / Registration / Address), `Counterparty-Match`, `Counterparty-Category`, and `Email matching` Counterparty column so rules stay linked. Update Bank Counterparty cells that still use the old spelling when this rename was confirmed.

### Counterparty-Category mismatches

After rename/new decisions:

- **Ordinary mismatches:** set `Counterparty-Category` to match Bank (or the operator’s chosen Category).
- **Personal Expense candidates:** **never** silently sync Bank → `Counterparty-Category`. Update or add the mapping to **`Personal Expense` only** when the operator answered **Yes** in §5. On **No**, leave `Counterparty-Category` alone.

Skip duplicate keys. Never invent invoices, amounts, or contact fields.

## 7. Refresh Summary (same run)

After mappings are consistent, refresh Summary using the **keep blocks / static missing rows / Expenses by Category formulas / one-blank-row / Arial 10 white data** rules in [`match-invoices.md`](match-invoices.md) **section 4** (Summary-only path: Missing Expense, Missing Revenue, Expenses by Category). Write **static values** for Missing Expense / Missing Revenue candidate rows (no `FILTER`/`QUERY`); keep Expenses by Category Totals as live `SUMIF` formulas. Honour **no-invoice-needed** exclusions from match-invoices (Categories.Invoice Required false + bank-fee fallbacks + Bank Notes containing `No invoice needed (operator)` — **not** Personal Category alone) and do **not** write into checkbox columns (No Invoice Needed, Personal Expense). Re-ensure blank checkboxes on remaining candidate data rows. Do **not** invent unpaid rows (Find Unpaid Invoices owns those blocks).

**Bank missing-invoice highlights (required — agent fills only):** after Summary missing blocks are filled or cleared, follow match-invoices **Highlight missing-invoice rows on Bank Transactions** exactly:

1. **Strip conflicting CF** on the transactions tab (delete blank-Invoice / missing-invoice light-red rules and duplicates; leave unrelated CF alone). Do **not** create or rely on conditional formatting for this highlight.
2. **Clear** light-red / `#FFCDD2` fills on reconciliation columns for all Bank data rows.
3. **Apply** light-red fill only to current missing expense/revenue candidates (same exclusions as match-invoices).
4. **Verify** highlighted Bank rows match Summary Missing Expense / Missing Revenue data rows.

Rows that received §2b Notes (`No invoice needed (operator)`) must **not** appear in Missing Expense / Missing Revenue and must **not** stay light-red. Rows that only received §2c Personal Expense Category **remain** candidates (and stay light-red) when Invoice is still blank and no other no-invoice exclusion applies.

Do **not** re-run full email/Unfiled invoice matching in this skill unless the operator also asked to match invoices.

## 8. Report and stop

**Nested** (invoked by an orchestrator that continues): skip chat Report; optional `apply_complete` milestone to local JSONL only; continue to the parent’s next step.

**Standalone** (typical — this skill is the top-level request): flush the Logs Sheet once per [`rules/action-recording/action-recording.md`](../../rules/action-recording/action-recording.md) (JSONL already written live), then post the report in chat.

In plain language (no Apps Script / `.gs` talk):

- Sheet link and statement month.
- How many **No Invoice Needed** marks became Bank Notes; how many **Personal Expense** marks set Bank Category (one-time).
- For Personal Expense counterparties asked the always-question: how many chose **always** (mapping updated) vs **one-time** (mapping left unchanged).
- What was **renamed**, what was **added**, ordinary mapping fixes, unused categories noted (not deleted).
- That Summary missing lists / highlights were refreshed (or what blocked refresh).
- Optional next steps: Match invoices (if they have files to attach), Find Unpaid Invoices.

## Operator tone

Keep questions short. Prefer everyday words (“category name”, “vendor name”) over tab jargon when talking to newcomers; tab names are fine when pointing at the sheet.
