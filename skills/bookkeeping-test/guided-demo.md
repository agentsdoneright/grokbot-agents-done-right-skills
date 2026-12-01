---
name: Bookkeeping Guided Demo
version: 1.5.1
description: >-
  Version 1.5.1. Use when Quick start just finished and the operator agrees to a
  bookkeeping demonstration, or when they ask to be guided through the sample
  bookkeeping test flow. Walks them through Reconcile Bank Statement Test,
  a sheet-edit practice (No Invoice Needed + category change via Apply
  spreadsheet updates), optional manual missing-invoice attach, Update Bank
  Statement Test, then coaches Reconcile Bank Statement Test for December
  (next-month carryover + Lumen unpaid settlement) with optional Orbit/Cascade
  manual attach — one paste at a time with newcomer-friendly spreadsheet
  explanations and the live sheet link after each run. At the finale,
  automatically leaves test mode (deactivate session only; leave practice Config
  dates on Nov/Dec sheets) and suggests deleting the Nov/Dec sample Drive
  folders with links. Does not auto-run segments in one go.
---
# Bookkeeping Guided Demo

Coach a **new** Grok Bot operator through the sample bookkeeping test bundles **in order** (November reconcile → sheet practice → optional manual attach → November update → **talk them through December reconcile** → optional December manual attach), with a short sheet-edit practice after the first reconcile. Read [`config/profile.yaml`](../../config/profile.yaml) and [`config/product.yaml`](../../config/product.yaml) when you need Drive paths, company name, or `{github.public_skills_repo_url}`. Ground observations in [`expected-results.md`](expected-results.md) — paraphrase for newcomers; do not dump the raw checklist.

**Do not** invent amounts, invoices, or Drive links. **Do not** run a test bundle until the operator sends that prompt (or a clear equivalent). Between steps, give the exact paste text in a copyable block and **wait**. Prefer clickable choices / buttons when the platform supports them.

Long demo segments inherit action logging from the child test/reconcile skills and [`rules/action-recording/action-recording.md`](../../rules/action-recording/action-recording.md): JSONL as actions happen, Logs Sheet once at each segment’s end — no mid-segment log handoffs. Demo coaching pauses that wait for the operator (paste prompts, sheet-edit practice) stay as written; do not restate every coaching beat as a log milestone.

## When this skill starts

Assume Quick start is already verified (see [`AGENTS.md`](../../AGENTS.md)). If it is not, stop and run Quick start initiation first.

Open with a short welcome: this demo uses fixed **November then December 2024** sample data and local fixture emails (Gmail is not searched or changed). They will paste the main test commands one after another; after each run you will explain what appeared on the spreadsheet and give them a link to open it. After the first reconcile (which also fills unpaid tables), you will coach three practices before the payment update: mark **No Invoice Needed** on a parking fee, change a **Category** on Bank Transactions and run **Apply spreadsheet updates**, then optionally attach missing invoices that were never in email. After the November payment update, you will **walk them through December** so they see categories/counterparties carried into a new month workbook, Lumen’s unpaid invoice settling when the payment appears, and optionally two new missing invoices to attach. When the December path finishes, you **automatically turn off test mode** (session only) and suggest deleting the November and December sample Drive folders if they want to tidy up.

## Step 1 — Reconcile Bank Statement Test

1. Tell the operator to paste exactly:

```text
Run Reconcile Bank Statement Test
```

2. **Wait** until they send that prompt (or clear equivalent). Then read and follow [`reconcile-bank-statement-test.md`](reconcile-bank-statement-test.md).
3. After that skill’s report, add a newcomer-friendly recap:
   - Share the **reconciliation spreadsheet link** from the run (never invent one). If missing, tell them to open Drive under `{drive.root_path}` / Accounts / `2024` / `Y202411` and open the month reconciliation sheet.
   - Explain in plain language: a Nov 2024 workbook was created or filled; the **Bank Transactions** tab has categorised sample transactions; fixture expense and revenue invoices were matched from sample emails; **Summary** still lists **Missing Expense Invoices** (**Staples**, **City Rides**, and **Metro Parking** $15.00) and **Missing Revenue Invoices** (**Acme** client payment) on purpose; **Expenses by Category** has totals and a pie chart.
   - Call out that **Metro Parking** has **no** sample PDF — it is there so they can practice **No Invoice Needed** next.
   - On **Summary → Unpaid Expense Invoices**: **Cobalt Mail** should show as **unpaid**; **Lumen Analytics** as **pending** with a grace Note; **Paid** unchecked for both.
   - On **Summary → Unpaid Revenue Invoices**: **Northpeak Systems** (`DC-2403`) should show as **unpaid**; **Reminder Sent** unchecked.
   - Point at [`expected-results.md`](expected-results.md) § After Phase 1 and § After Phase 2 if they want a fuller checklist.

## Step 1a — Practice sheet updates (Recommended)

Before Step 1b, coach this practice path (no new PDFs):

1. Explain in plain language: sometimes a bank line never needs an invoice (for example a parking fee). You mark **No Invoice Needed** on the Summary Missing list. Separately, you can fix a **Category** on **Bank Transactions**. Then tell the agent you updated the spreadsheet so it applies those edits.
2. Ask them to open the reconciliation sheet (use the real link from Step 1).
3. Walk them through these edits (one at a time; wait for them to confirm if helpful):
   - On **Summary → Missing Expense Invoices**, tick **No Invoice Needed** for **Metro Parking** ($15.00).
   - On **Bank Transactions**, find **Harbor Tools** (−$32.99) and change its **Category** to **`Office Supplies`**.
4. Tell the operator to paste exactly:

```text
I have updated the spreadsheet
```

5. **Wait** until they send that prompt (or clear equivalent). Then read and follow [`../bank-reconciliation/apply-spreadsheet-updates.md`](../bank-reconciliation/apply-spreadsheet-updates.md).
6. After that skill’s report, add a newcomer-friendly recap:
   - Share the spreadsheet link again.
   - **Metro Parking** Bank **Notes** should include `No invoice needed (operator)`; it should leave **Missing Expense Invoices** and lose its light-red highlight.
   - **Harbor Tools** **Category** should be **Office Supplies**; Categories / counterparty mappings should reflect that (new category row seeded if needed).
   - Staples, City Rides, and Acme should still be on the Missing lists (those are for the optional PDF attach next).
   - Point at [`expected-results.md`](expected-results.md) § After Apply spreadsheet updates if useful.
7. Then invite them to continue to Step 1b (or skip attach and go to Step 2).

## Step 1b — Optional: attach missing invoices from GitHub (Recommended)

Before Step 2, coach this practice path (invoices that “weren’t in email”). **Do not** include Metro Parking here — that row was handled in Step 1a.

1. Explain in plain language: in real life, some invoices never arrive by email — you download or scan the PDF and drop it into this chat so the agent can attach it to the bank row (`Source = Manual`).
2. Give these **public download links** (build from `{github.public_skills_repo_url}`; do not invent Drive URLs):

   - Staples ($64.20): `{github.public_skills_repo_url}/raw/main/skills/bank-reconciliation/test-data/manual-invoices/20241121_Staples_ST-4821.pdf`
   - City Rides ($18.75): `{github.public_skills_repo_url}/raw/main/skills/bank-reconciliation/test-data/manual-invoices/20241125_City_Rides_CR-7721.pdf`
   - Acme client revenue ($2,500.00): `{github.public_skills_repo_url}/raw/main/skills/bank-reconciliation/test-data/manual-invoices/20241110_Acme_DC-2404.pdf`

   Canonical folder notes: [`../bank-reconciliation/test-data/manual-invoices/README.md`](../bank-reconciliation/test-data/manual-invoices/README.md).

3. Present **buttons** (recommended first):

   - **Yes, I’ll attach the sample invoices** (Recommended)
   - **Skip and continue**

4. If **Skip**: acknowledge; go to Step 2.
5. If **Yes**:
   - Tell them to download the three PDFs from the links above, then **drop all three into this chat**.
   - Ask them to paste (or confirm): `Match the invoices I just attached`
   - **Wait** for the files + that prompt (or clear equivalent).
   - Then follow [`../bank-reconciliation/match-invoices.md`](../bank-reconciliation/match-invoices.md) for the Manual path: upload to month Expenses / Revenue as appropriate, set **Source = `Manual`**, filename-labeled Invoice links, refresh Summary (Missing lists clear for those rows; clear light-red highlights).
   - Confirm in plain language that Staples, City Rides, and Acme are no longer on the Missing lists. Metro Parking should stay off Missing because of the No Invoice Needed note from Step 1a. Point at [`expected-results.md`](expected-results.md) § After optional manual attach if useful.
6. Then invite them to continue to Step 2.

## Step 2 — Update Bank Statement Test

1. Tell the operator to paste exactly:

```text
Run Update Bank Statement Test
```

2. **Wait**, then read and follow [`update-bank-statement-test.md`](update-bank-statement-test.md).
3. After the report, recap for a newcomer:
   - Share the spreadsheet link again.
   - A sample payment CSV was imported: **Cobalt Mail** now has a matching Debit, so Cobalt **drops off** Unpaid Expense Invoices; **Northpeak Systems** has a matching Credit, so it **drops off** Unpaid Revenue Invoices; **Lumen Analytics** stays **pending** (still no matching bank payment on the November sheet); Summary / missing lists refreshed where needed.
   - **Metro Parking** should stay off Missing Expense when its Notes still contain `No invoice needed (operator)` (not re-flagged as missing).
   - Point at [`expected-results.md`](expected-results.md) § After Phase 3 if useful.
4. **Bridge to December (required).** In plain language, say November’s sample month is done, and the next step is the important part: a **new December workbook** that reuses the categories and counterparties they just built, shows Lumen’s unpaid bill getting paid, and leaves two new missing invoices for practice. Then go straight to Step 3 — do **not** end the demo after Step 2.

## Step 3 — Reconcile Bank Statement Test for December

Talk the operator through this segment; do not skip it after November Update.

1. **Set the scene** (short, before the paste):
   - A **new** spreadsheet for December 2024 is created (they keep the November one too).
   - **Categories / Counterparties** (and related lookup tabs) are copied from November into that new sheet — that is month-to-month carryover.
   - Open **unpaid** rows from November’s Summary are also copied onto December’s unpaid tables at Import (so Lumen may already show there briefly), then Find Unpaid settles them against the December payment.
   - The December bank extract has the usual repeating merchants, a **Lumen Analytics** payment for the November unpaid invoice (`LA-3301`), and two new merchants without emails (**Orbit Supplies**, **Cascade Couriers**) left missing on purpose.
   - When the run finishes, Lumen should leave November’s Unpaid list (and Dec Unpaid) and the invoice PDF should move into December Expenses.
2. Tell them why they are pasting: this stages December sample data and runs the same Import → Categorise → Match → Find Unpaid chain on the new month.
3. Tell the operator to paste exactly:

```text
Run Reconcile Bank Statement Test for December
```

4. **Wait**, then read and follow [`reconcile-bank-statement-december-test.md`](reconcile-bank-statement-december-test.md).
5. After the report, recap for a newcomer (walk the sheet with them):
   - Share the **December** spreadsheet link (under Accounts / `2024` / `Y202412` if needed). Invite them to open it beside the November sheet if helpful.
   - New month sheet; lookup tabs should already have November categories/counterparties for repeating merchants.
   - December bank rows categorised; expense + revenue matches from December fixture emails; **Missing Expense** lists **Orbit Supplies** and **Cascade Couriers**.
   - Call out **Lumen Analytics** (−$156.40, `LA-3301`): the December Bank Debit is linked to the invoice; Lumen is **gone** from November Unpaid Expense and is **not** on December Unpaid; the PDF lives under December Expenses.
   - Point at [`expected-results.md`](expected-results.md) § After Phase 4 if useful.
6. Then invite them to continue to Step 3a (or skip attach and go to Finale).

## Step 3a — Optional: attach December missing invoices from GitHub (Recommended)

1. Explain in plain language: same practice as November — two invoices that “weren’t in email.” Download the sample PDFs, drop them into chat, and ask the agent to match them (`Source = Manual`) on the **December** sheet.
2. Give these **public download links** (build from `{github.public_skills_repo_url}`):

   - Orbit Supplies ($52.40): `{github.public_skills_repo_url}/raw/main/skills/bank-reconciliation/test-data/manual-invoices/20241212_Orbit_Supplies_OS-6102.pdf`
   - Cascade Couriers ($22.80): `{github.public_skills_repo_url}/raw/main/skills/bank-reconciliation/test-data/manual-invoices/20241218_Cascade_Couriers_CC-2290.pdf`

3. Present **buttons** (recommended first):

   - **Yes, I’ll attach the December sample invoices** (Recommended)
   - **Skip and finish the demo**

4. If **Skip**: acknowledge; go to Finale.
5. If **Yes**:
   - Tell them to download both PDFs, then **drop both into this chat**.
   - Ask them to paste (or confirm): `Match the invoices I just attached`
   - **Wait** for the files + that prompt (or clear equivalent).
   - Then follow [`../bank-reconciliation/match-invoices.md`](../bank-reconciliation/match-invoices.md) for the Manual path on the **December** sheet: upload to month Expenses, set **Source = `Manual`**, filename-labeled Invoice links, refresh Summary (Orbit + Cascade leave Missing; clear light-red highlights).
   - Confirm in plain language that Orbit Supplies and Cascade Couriers are no longer on Missing Expense. Point at [`expected-results.md`](expected-results.md) § After optional December manual attach if useful.
6. Then go to Finale.

## Finale

When Step 3 (and optional 3a) is done:

1. Congratulate them — the sample bookkeeping flow is complete (November through December).
2. **Automatically leave test mode** — do **not** ask whether they are done. Explain in one short plain-language line that you are turning off sample/test mode now so later chats use live bookkeeping instead of the Nov/Dec fixtures. Then immediately follow **Leave test mode** in [`bookkeeping-test.md`](bookkeeping-test.md): deactivate the session only — **do not** clear Config **Today** (or other practice dates) on the November or December sheets.
3. Confirm test mode is off (session deactivated). Then **suggest cleanup**: share the real Drive **folder links** for the November (`202411` / `Y202411`) and December (`202412` / `Y202412`) month folders under Accounts when they exist, and say they can delete those folders in Drive if they no longer need the practice spreadsheets. Do not trash the folders yourself unless they ask. Never invent links.
4. Remind the two main live prompts (everyday month names; no skill file paths):

   - **Reconcile Bank Statement**: `Run Reconcile Bank Statement` or `Reconcile my bank statement for November`
   - **Apply spreadsheet updates**: `I have updated the categories` or `I have updated the spreadsheet`

   They can still run `Find my unpaid invoices` alone later if they only need an unpaid refresh.

5. Stop unless they ask for something else. Do not nag them to start a live month.
