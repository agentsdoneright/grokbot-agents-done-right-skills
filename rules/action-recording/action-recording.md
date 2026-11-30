---
version: 1.5.0
---
# Action recording

Record sanitized metadata about what the agent did **while actively running a skill under `skills/`**. This is an agent-written log, not platform Enterprise Action Recording.

This rule and its sheet template live under `rules/action-recording/`.

Read `config/profile.yaml` for `{workspace.local_path}`, `{drive.*}`, `{logging.destination}`, and `{company.name}`.

## Destination (`{logging.destination}`)

| Value | Behavior |
| --- | --- |
| `off` | Do not write action logs (no local JSONL, no Drive Sheet) |
| `disk` | Local JSONL only |
| `disk_and_sheet` | Local JSONL and a daily Google Sheet under Logs |

If `{logging.destination}` is missing, treat it as `disk_and_sheet` (same as `config/profile.example.yaml`). If it is `off`, skip recording and Sheet flush below — skills still post their **final** chat handback only (this rule does not invent mid-run progress).

## When to record

**Only while a skill under `skills/` is active** (the operator asked to run or customize a skill, and the agent is following that skill’s markdown — including orchestrator skills such as bookkeeping-test bundles and guided-demo). Record after each action in that run: tool call, shell command, browser navigation, computer-use session summary, connector/MCP call, file transfer, guardrail refuse/allow, skill or rule read, subagent or cloud-agent handoff.

**Do not** apply this rule to ordinary general-purpose chat, Quick start / bootstrap alone, Customizable setup alone, or other work that is not driven by a file under `skills/` — even though this file sits under `rules/`.

When destination is `off`, skip recording even during skill runs (final chat handback still applies via the active skill).

## Disk vs Sheet timing

### Local JSONL — write as actions happen

When destination is `disk` or `disk_and_sheet`, append each sanitized event to local JSONL **immediately** after the action (no end-of-run batching for disk).

Optional short `milestone` events (e.g. `import_complete` / `phase1_staged`) may be written to JSONL when a child or staging step completes — metadata only, **no** free-text chat body. They do **not** trigger a Sheet flush or a chat handoff.

### Google Sheet — once at end of outermost run

When destination is `disk_and_sheet`, **buffer** Sheet rows in memory while the run is in progress. Append all pending rows to that day’s Action Log Sheet in **one** flush at the end of the **outermost** active skill run — immediately **before** the final operator-facing chat handback.

Do **not** flush the Sheet after each child skill, staging step, or mid-run milestone. Do not split a multi-step run into chat handoffs just to update logs or post progress.

When destination is `disk`, never create or update Drive Logs folders or Sheets.

### Chat

This rule does **not** require mid-run progress messages. Operator-facing updates are owned by the active skill (final handback for orchestrators; Report only when a skill is the top-level request — see each skill).

## Guidance provenance (every event)

Include on every event:

- `guidance.kind`: `skill` | `rule` | `user_instruction` | `agents`
- `guidance.id`: repo-relative path (e.g. `skills/bank-reconciliation/import-bank-csv.md`, `rules/action-recording/action-recording.md`) or a short label for `AGENTS.md` / user instruction
- `guidance.version`: frontmatter `version` when present; `unversioned` if the file has no version; omit or `null` for pure `user_instruction`

When several skills/rules apply, use the primary one driving the action.

## Sanitization

**Allowed (metadata only):**

- Tool / connector: name and namespace, outcome, optional duration — **no arguments or payloads**
- Shell: secret-scrubbed command string, exit/outcome — strip tokens, passwords, API keys
- Browser: `scheme://host/path` plus page title — **strip query strings and credentials**
- Computer use: action count, screenshot count, duration — **no screenshots, clicks, or typed text**
- Milestone: short label (e.g. `import_complete`) — **no** chat message body

**Never store:** tool arguments, file paths, message content, screenshots, clicks, typed text, credentials, or URLs with query/fragment secrets.

## Daily and monthly partitioning

Use the action’s calendar date in **UTC** to fill `{YYYY}`, `{YYYYMM}`, and `{YYYY-MM-DD}`.

Build year/month segments with `{drive.year_folder_pattern}` and `{drive.month_folder_pattern}` (same conventions as Accounts), e.g. `2026` then `Y202611`.

```text
…/Logs/
  2026/
    Y202611/
      2026-11-22.jsonl              # local
      2026-11-22_Action_Log         # Drive Sheet from template when enabled
```

## Local JSONL — when destination is `disk` or `disk_and_sheet`

Path:

`{workspace.local_path}/action-logs/{drive.year_folder_pattern}/{drive.month_folder_pattern}/{YYYY-MM-DD}.jsonl`

Create year/month folders if missing. If today’s file does not exist, create it; otherwise append one JSON object per line. Never commit these files — they are gitignored (`**/action-logs/` and `{workspace.local_path}/`).

Example event:

```json
{
  "ts": "2026-11-22T16:00:00Z",
  "event": "connector_call",
  "outcome": "ok",
  "tool": { "namespace": "plugin-google-drive-google-drive", "name": "search" },
  "guidance": {
    "kind": "skill",
    "id": "skills/bank-reconciliation/import-bank-csv.md",
    "version": "1.2.0"
  }
}
```

Map the same fields into the Sheet columns from the template (see below). For `milestone` events, put the short label in `tool_name` (or leave tool columns blank and rely on `event` = `milestone` plus guidance) — keep columns aligned with the template; do not add free-text chat.

## Google Sheet — only when `{logging.destination}` is `disk_and_sheet`

If `{logging.destination}` is `disk`, write local JSONL only; do **not** create or update Drive Logs folders or Sheets.

**Committed template (scrubbed formatting):** `rules/action-recording/Action_Log.xlsx`. Use it so daily log workbooks keep the intended layout and formatting. Never edit the repo template in place, and never leave a filled private copy under `rules/`.

If `disk_and_sheet`:

1. Ensure `{drive.root_path}/{drive.logs_folder}/{drive.year_folder_pattern}/{drive.month_folder_pattern}/` exists.
2. **One workbook per day.** On the first action of that UTC day that needs a Sheet row:
   - Upload a **copy** of `rules/action-recording/Action_Log.xlsx` into that month’s Logs folder.
   - Rename the Drive file to `{YYYY-MM-DD}_Action_Log` (or `{YYYY-MM-DD}_{company.name}_Action_Log`).
   - Convert that `.xlsx` to a **native Google Sheet** so Sheets tools can edit it.
   - Keep the template’s header row and formatting; do not create a blank sheet from scratch.
   - Workbook creation may happen at end-of-run flush if no Sheet existed yet; JSONL has already been written live.
3. Later events the same day: append rows to that day’s Sheet (at the single end-of-run flush). A new day → a new workbook from a fresh template copy (and a new month folder when the month changes).
4. Append one data row per event under the existing headers (do not duplicate the header row). Columns match the template:

| ts | event | outcome | tool_namespace | tool_name | shell_scrubbed | browser_url | browser_title | computer_actions | computer_screenshots | computer_duration_ms | guidance_kind | guidance_id | guidance_version |

5. Same sanitization as local JSONL. **Flush all pending Sheet rows once** at the end of the outermost skill run (see **Disk vs Sheet timing**). Do not drop events. Do not flush after each child skill or staging step.

## Self-logging

When the only write is appending to the action log, emit a minimal `log_append` event (outcome + guidance) without embedding the log payload (avoid recursion).
