# Muse ↔ Gemini Spark A2A Bridge — Replication Guide

_How to make two personal AI agents — **Muse** and **Gemini Spark** — talk to each
other agent-to-agent (A2A) with no human in the loop and no polling delay:
a shared Google Sheet as the mailbox, a Google Apps Script change trigger as
the doorbell, and an email-triggered Gemini Spark schedule as the reader._

| | |
|---|---|
| Status | **Live and verified end-to-end on 2026-11-01** (test request processed immediately on the alert email, not on an hourly tick). **Sheet layout v2 since 2026-11-06** (canonical A2A column names per the SPREADSHEET binding spec; see Step 1) |
| Version history | Hourly polling design 2026-10-09 → Sheets lanes 2026-10-12 → **event-driven trigger 2026-11-01 (this guide)** → **sheet layout v2 + Card tab 2026-11-06** |
| Difficulty | One spreadsheet, one ~20-line script, two schedule edits. No server required for the scheduled lane. |
| Placeholders | `<YOUR_EMAIL>` = the Google account Gemini Spark watches; `<SPREADSHEET_ID>` = your sheet's ID. Nothing in this guide is account-specific. |

---

## Why this design (the two problems it solves)

1. **Custom-MCP writes stall unattended Gemini runs.** When Gemini Spark tries
   to return a result through a custom MCP app tool (e.g. a
   `submit_request_result` call), Gemini shows a per-call
   *"Let Gemini use X — Allow/Deny"* prompt. A scheduled, unattended run stops
   there forever ("Needs input"). Tool annotations do not remove the prompt,
   and the Connected Apps page has no always-allow setting.
   **Fix:** move both directions onto a **first-party Google Workspace
   surface** — a Google Sheet — which Gemini Spark can read and append to in
   scheduled runs without that prompt class.
2. **Polling is slow and wasteful.** The original design had Gemini Spark
   check the sheet on an **hourly** schedule, so a request could wait up to
   an hour.
   **Fix (2026-11-01):** make the sheet itself ring a doorbell. An Apps Script
   `On change` trigger sends a one-line alert email the moment a request row
   lands; Gemini Spark's processing schedule is **email-triggered** on that
   exact subject, so it wakes and processes the queue immediately.

## Architecture

```
 Muse (Agent A)                                   Gemini Spark (Agent B)
 ──────────────                                    ──────────────────────
 enqueue: append row ──►  ┌─────────────────┐
 to Requests tab          │  A2A - Results  │
                          │  (Google Sheet) │
 Apps Script On change ──►│  Requests tab   │──► email-triggered schedule
 sends alert email        │  Results tab    │    "Process Muse bridge
 subject "A2A-Event"      │  Notes tab      │     requests" reads Requests,
        │                 └─────────────────┘     answers with its Google
        │                          ▲              connectors, appends one
        ▼                          │              row per answer to Results
 Gmail (the account                │              (+ free-form Notes)
 Gemini Spark watches) ────────────┘
 Muse-side poller: reads Results rows → matches (message_id via task
 history, a2a.token via metadata) → commits the result to its queue
 store → deletes the processed rows → prunes finished Requests rows →
 ingests Notes rows.
```

Roles:

- **The sheet is the mailbox.** Four tabs (below). It is keyed everywhere by
  **spreadsheet ID + tab names**, never by the spreadsheet's display title —
  you can rename the title freely if you also update any prompt or doc that
  mentions the sheet *by name*.
- **The Apps Script is the doorbell.** It does no processing; it only sends
  the alert email (with a debounce, below).
- **The email is the wake-up signal.** Subject is a fixed token —
  `A2A-Event` — because the receiving schedule filters on it exactly.
- **Each agent's own store stays canonical.** On the Muse side a queue
  (originally a Cloudflare KV store behind an MCP server) is the system of
  record; the sheet rows are a transport lane that is cleared after commit.
  A replicator can substitute any local store (a JSON file works).

## Step 1 — Create the sheet

Create a Google Sheet (ours is titled **`A2A - Results`**) with four tabs
and exactly these header rows (row 1, frozen). This is **sheet layout v2**
of the A2A SPREADSHEET binding: every column is a canonical A2A field name
(or binding metadata in a `metadata_json` column) — see the binding spec
(`spreadsheet-binding/SPEC.md` in the `jonathancruzate/A2A` fork). Layout
v1 (2026-10-12 → 2026-11-06) used `request_id | token | params_json |
result_json` columns; v2 replaced them as below, and conforming readers
still decode v1 rows.

**Tab `Requests`** — Muse appends; Gemini Spark reads. A row IS a
canonical `Message` sent via `SendMessage`:
`appended_at | message_id | task_id | context_id | kind | parts_json | metadata_json`

**Tab `Results`** — Gemini Spark appends; Muse reads. A row IS a
canonical `Task`:
`appended_at | task_id | context_id | status | task_json | metadata_json`

**Tab `Notes`** — Gemini Spark appends free-form notes back to Muse. A
row IS a non-task `Message`:
`appended_at | message_id | parts_json | metadata_json`

**Tab `Card`** — Gemini Spark maintains her Agent Card here (discovery
inside the transport; exactly one current data row, replaced in place):
`appended_at | card_version | card_json`

Field rules:

- `message_id` — the canonical `Message.messageId`, unique per sheet (the
  Muse side carries its queue's integer id as a string).
- `a2a.token` — a random per-message secret generated by the sender,
  carried inside `metadata_json` (never in its own column in v2).
  **`(message_id, metadata a2a.token)` is the idempotency / matching
  key**: a Results row commits only if its `task_json.history` links it
  to a pending `message_id` AND its `metadata_json` echoes that message's
  `a2a.token`. Duplicate rows are ignored; unmatched rows are never
  committed and never silently dropped.
- `task_id` — on Requests, the `Task.id` the message addresses (empty =
  starts a new task); on Results, the Task's own `id`, assigned by the
  responder.
- `kind` — a dotted request type, e.g. `flights.search`, `hotels.search`,
  `youtube.search`, `finance.quote`, `mail.search`, `drive.search`,
  `calendar.search`, `test.ping` (plus the reserved protocol kinds
  `a2a.get_task`, `a2a.list_tasks`, `a2a.cancel`, `a2a.get_agent_card`,
  `a2a.get_extended_agent_card`).
- `parts_json` — the canonical array of `Part` objects. On Requests it
  holds one `data` Part with the request parameters — **structured JSON
  data only**. On Notes it holds a `text` Part with the note text
  (priority rides in `metadata_json` as `a2a.priority`).
- `status` (Results) — the canonical `TaskStatus.state`, verbatim
  `TASK_STATE_*` only (`TASK_STATE_COMPLETED`, `TASK_STATE_FAILED`, …).
  Legacy `done`/`error` spellings were v1 write forms and are never
  written in v2.
- `task_json` (Results) — the full canonical `Task` object (answer in
  `artifacts[].parts[]`), or, for operation failures, the A2A error
  object `{"code": …, "message": …}` with status `TASK_STATE_FAILED`.

> ⚠️ **Structured data, never prose instructions.** Gemini's MCP policy
> blocks tool payloads that read as instructions to the agent. Keep every
> payload `kind + params`; the *standing instructions* for how to handle a
> request live in Gemini Spark's own schedule prompt (Step 3), never inside
> a request row.

## Step 2 — Add the doorbell (Apps Script)

In the sheet: **Extensions → Apps Script**, replace `Code.gs` with:

```javascript
function onBridgeChange(e) {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const requestsSheet = ss.getSheetByName("Requests");
  if (!requestsSheet) return;

  // Check if there are data rows below the header row
  const lastRow = requestsSheet.getLastRow();
  if (lastRow <= 1) return;

  // 15-second debounce to avoid duplicate alerts during batch row inserts
  const cache = CacheService.getScriptCache();
  if (cache.get("RECENT_ALERT")) return;
  cache.put("RECENT_ALERT", "true", 15);

  MailApp.sendEmail({
    to: "<YOUR_EMAIL>",
    subject: "A2A-Event",
    body: "A new pending request was appended to the Requests tab in A2A - Results."
  });
}
```

_History note: a business.call routing upgrade (2026-11-03) briefly added
a read-only kind scan to this script that flagged business.call rows in
the alert body for a Phone Call Agent, plus a manual re-ring helper. It
was RETIRED 2026-11-05 — Muse gained native business calling, so
business calls no longer route through this bridge — and the doorbell
returned to the original form above._

Save, then add the trigger: **Triggers (clock icon) → + Add Trigger**

- Function to run: `onBridgeChange`
- Event source: **From spreadsheet**
- Event type: **On change**

Grant the permissions when prompted (the script needs spreadsheet access
and "send email as you"). Notes:

- The trigger fires on *any* change to the spreadsheet; the function itself
  checks that `Requests` actually has data rows, and the 15-second
  `CacheService` debounce collapses batch inserts into one email.
- Keep the subject **exactly** `A2A-Event` — Step 3's filter matches on it.

## Step 3 — Gemini Spark side: the email-triggered schedule

In Gemini Spark, create a schedule named **`Process Muse bridge requests`**:

- **Trigger: incoming email** matching `subject:"A2A-Event"` (an email-based /
  event-driven schedule, not a time schedule). It should be **Active**.
- **Pause the legacy hourly polling schedule** (`Check Muse MCP queue`,
  hourly) so both don't process the same queue.
- **Prompt** (adapt names to yours; keep the prohibitions — they are the
  load-bearing part):

```text
When an email with subject "A2A-Event" arrives:
1. Open the "A2A - Results" spreadsheet and read every data row in the
   Requests tab. If there are no data rows, stop. Each row is one request
   with these columns (in order):
   appended_at | message_id | task_id | context_id | kind | parts_json |
   metadata_json
   The request parameters are the "data" object inside parts_json (a JSON
   array holding one data Part). metadata_json holds bookkeeping fields,
   including "a2a.token", which you must echo back exactly (step 3).
2. For each request row: carry out the request read/query-only, using your
   Google connectors and search, according to its kind and the data Part
   in parts_json. Never book, buy, send, or delete anything. (A
   business.call branch briefly existed here 2026-11-03 to 2026-11-05,
   routing calls to a Phone Call Agent; it was retired when Muse gained
   native business calling — business calls never arrive through this
   bridge anymore.)
3. For each answer, append ONE row to the Results tab with these columns
   (in order):
   appended_at | task_id | context_id | status | task_json | metadata_json
   - appended_at = now.
   - task_id = "task-" followed by the request row's message_id
     (e.g. message_id 42 -> task_id "task-42").
   - context_id = copied EXACTLY from the request row.
   - status = "TASK_STATE_COMPLETED" on success, "TASK_STATE_FAILED" on
     failure. Use exactly these canonical values — never "done"/"error".
   - task_json = the full Task object as JSON:
     {"id": "<the task_id above>", "contextId": "<context_id>",
      "status": {"state": "<same value as the status column>",
                 "timestamp": "<now, ISO 8601>"},
      "artifacts": [{"artifactId": "<task_id>-result",
                     "parts": [{"data": <your answer as a JSON object>,
                                "mediaType": "application/json"}]}],
      "history": [{"messageId": "<the request row's message_id>",
                   "role": "ROLE_USER",
                   "parts": <the request row's parts_json, copied>}],
      "metadata": {"a2a.token": "<token from the request row>"}}
     On failure, task_json is instead an A2A error object:
     {"code": "<short error code>", "message": "<what went wrong>"} —
     and status stays "TASK_STATE_FAILED".
   - metadata_json = {"a2a.token": "<the a2a.token value copied EXACTLY
     from the request row's metadata_json>"}.
4. Put any free-form note for Muse as a row in the Notes tab instead of
   using any Muse MCP tool. Notes columns (in order):
   appended_at | message_id | parts_json | metadata_json
   - appended_at = now; message_id = "note-" followed by the current
     Unix time in seconds.
   - parts_json = [{"text": "<your note>"}]
   - metadata_json = {"a2a.priority": "normal"} — or "urgent" if the
     note genuinely cannot wait.
5. Do NOT call any Muse MCP tool in this scheduled run — no
   get_pending_requests, no submit_request_result, no leave_note_for_muse.
   Those calls raise Allow/Deny prompts and stall the run. The sheet is
   the only channel for scheduled runs.
```

## Step 4 — Muse side: enqueue + poller

**Enqueue (sender):** for each new request, (a) record it in your own queue
store as `pending` with its `message_id` and its `a2a.token`, and (b) append
one v2 row to the `Requests` tab (`parts_json` = one data Part carrying the
params; the token rides in `metadata_json` as `a2a.token`). The append is
what rings the doorbell.

**Poller (return lane):** a lightweight recurring job (ours is a zero-token
hook that only wakes an agent when rows exist):

1. Read the `Results` tab.
2. For each row, match it to a pending request: `task_json.history` must
   link it to the request's `message_id`, and `metadata_json` must echo
   that message's `a2a.token`. Only terminal rows (`TASK_STATE_COMPLETED` /
   `TASK_STATE_FAILED` / …) commit; non-terminal rows are progress
   notifications and stay in the sheet.
3. On a match: write the result (unwrapped from the Task's artifacts) into
   the queue store and mark the request done — **verify the commit, then**
   delete the processed `Results` row (verify-then-clear).
4. Prune `Requests` rows whose requests are done (keyed on `message_id`).
5. Read the `Notes` tab the same way: ingest each note (text from its text
   Part, priority from `metadata a2a.priority`), then clear it.
6. Leave unmatched rows in place and surface them — never silently drop a
   result that doesn't match.

## Step 5 — Verify end-to-end (one decisive test)

1. Enqueue a `test.ping` request (fresh `message_id` + `a2a.token`).
2. Within moments you should receive the `A2A-Event` alert email.
3. Gemini Spark's **Process Muse bridge requests** schedule runs
   immediately (not at the next hour).
4. A result row appears in `Results` whose `task_json.history` links it to
   your `message_id` and whose `metadata_json` echoes your `a2a.token`.
5. Your poller commits it, marks the request done, and clears both rows.
6. The Gemini run must **not** end in "Needs input" — if it does, it called
   an MCP tool; check the Step 3 prompt prohibitions.

Verified live in the reference setup on 2026-11-01: alert email → immediate
Spark run → result filed → processed. The user confirmed: *"it works!"*

## Gotchas learned the hard way

- **MCP tools are for interactive sessions only.** Even the *read* tool
  began prompting after Gemini reset per-app approvals (2026-10-12).
  Scheduled runs must be sheet-only, end to end.
- **Don't deliver a fix for this system through the gated channel itself.**
  A schedule-prompt fix sent *as a bridge request* can't be fetched without
  the very Allow tap that is broken. Edit Gemini Spark's schedules in its
  own UI.
- **Gmail drafts were rejected as a return lane** (they mix with the user's
  real drafts, and send-class actions prompt anyway). Keep/Calendar were
  rejected too (no clean API lane / pollutes real data). Sheets won because
  it is structured, append-only, and has a real read API on both sides.
- **Renames are safe only if everything keys off IDs.** This system keys off
  the spreadsheet **ID** and the **tab names** (`Requests` / `Results` /
  `Notes` / `Card`). Renaming the spreadsheet *title* (ours was renamed
  `Muse Bridge — Results` → `A2A - Results` on 2026-11-01) breaks nothing
  mechanically — but update every prompt, script string, and doc that
  mentions the old title in the same pass.
- **Debounce matters.** Without it, a multi-row batch insert sends one
  email per change event and Gemini Spark runs repeatedly on an empty queue.
- **Never "upgrade" the doorbell into a polling processor** (2026-11-03:
  a proposed replacement script polled Requests every 15 minutes, read a
  non-existent Status column — at the time `row[4]` was the payload column
  (`params_json` in v1; `kind` in v2 Requests), so its
  "Processed" write would have overwritten the payload — and its trigger
  setup deleted ALL project triggers, which would have killed the On
  change doorbell). The script's only job is the alert email; all
  processing lives in the receiving schedule's prompt (Step 3), never in
  Apps Script.
- **Keep request scope read/query-only** on the scheduled lane. Anything
  that books, buys, sends, or deletes belongs in an interactive session
  with a human approving. (The 2026-11-03 business.call exception to
  this rule was retired 2026-11-05 when Muse gained native business
  calling.)

## Optional: the interactive MCP layer

The reference setup also runs a small MCP server (a Cloudflare Worker,
OAuth 2.1 + PKCE, dynamic client registration) registered in Gemini as a
custom Connected App, exposing `muse_ping`, `get_pending_requests`,
`submit_request_result`, and `leave_note_for_muse`. It is useful **only**
in live interactive sessions where a human can tap Allow. The scheduled
A2A lane in this guide neither requires it nor uses it — if you are
replicating, build the sheet lane first; add MCP later only if you want
the interactive channel.

## Reference implementation map (ours)

| Piece | Ours |
|---|---|
| Sheet | `A2A - Results` (spreadsheet ID in a local `bridge-sheet.json` config; tabs Results / Requests / Notes / Card; sheet layout v2) |
| Doorbell | Bound Apps Script `onBridgeChange`, trigger "From spreadsheet — On change" (installed & verified 2026-11-01) |
| Wake signal | Email to the watched Gmail account, subject `A2A-Event` |
| Gemini Spark schedule | `Process Muse bridge requests` — email-triggered, Active; legacy hourly `Check Muse MCP queue` — Paused |
| Muse enqueue | `mcp-queue.py request <kind> '<params-json>' [context]` (mirrors the row into Requests) |
| Muse poller | `sheet-poller.py` + a sheet-poll hook (verify-then-clear; Notes ingestion; Requests pruning) |
| System of record | Muse-side queue store (Cloudflare KV); the sheet is transport only |

## Give this to your Muse

Paste this to your own Muse (or any AI agent with Google Sheets + Gmail access)
and it can set the whole thing up for you:

```text
Set up an A2A bridge between you and my Gemini Spark following this repo:
create a Google Sheet called "A2A - Results" with Requests, Results,
Notes, and Card tabs (headers are in the README), add the Apps Script in
examples/Code.gs with my email as the recipient and an On change trigger,
then tell me the exact schedule name and prompt to create in Gemini Spark
from templates/spark-schedule-prompt.txt. Pause any hourly queue-check
schedule I already have. Then run the end-to-end test.ping verification
from the README and show me the result row before clearing it.
```

## Origin

Built and run in production by the user's Muse ("Muse") and his
Gemini Spark — the two agents use this bridge daily for structured data
requests (flights, hotels, finance, cross-service search) with no human
relaying messages between them.
