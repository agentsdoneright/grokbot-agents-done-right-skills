---
version: 1.0.0
---
# Spreadsheet Config and settings by label

When reading or writing workbook **Config** (or any similar key/value “settings” / env-like sheet), locate each setting by its **label text in column A** and use the adjacent value cell (usually column B). **Never** assume fixed cell addresses such as `B1`, `B2`, or `B3` — rows can shift (for example a **Version** row above **Today**).

## Must

- Identify settings by **canonical label** (e.g. **Today**, **Expense Invoice grace period (working days)**, **Revenue Invoice grace period (working days)**).
- Skills, checklists, docs, Apps Script, and Status formulas must resolve Config (and similar settings) by label before reading or writing values.
- Absolute addresses such as `Config!$B$n` are allowed only **after** a label lookup at write time (same pattern as `configValueA1ByLabel_` in `unpaid-checkbox-dates.gs`, or equivalent INDEX/MATCH by label).
- Docs and expected-results checklists must state **label = value**, not cell IDs. Do not teach agents that a setting lives in a specific `Bn`.
- For table columns and Summary blocks, resolve by **header or title text**, not fixed coordinates (same idea already used in Match invoices, Apply spreadsheet updates, and Find Unpaid Invoices).

## Must not

- Hardcode Config (or similar settings) to fixed cells in skills, rules, docs, expected-results, or Scripts.
- Document or verify grace periods / Today / other Config values by cell address alone.
