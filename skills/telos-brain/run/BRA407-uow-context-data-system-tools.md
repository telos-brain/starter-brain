---
name: Unit of Work Context and Data System Tools
code: BRA407
version: 7
description: The in-brain system tools for recording and reading Unit of Work
  telemetry — add_uow_context, add_uow_data, update_uow_data, list_uow_context,
  list_uow_data, get_uow_context and get_uow_data — plus list_uow_runs and
  get_uow_run for reading the unit of work's workflow runs. All identity is by
  8-character reference (never UUID). Tools operate only on the run's active
  Unit of Work, whatever its status. For the Execution API HTTP surface, see BRA402.
tools:
  - add_uow_context
  - add_uow_data
  - update_uow_data
  - list_uow_context
  - list_uow_data
  - get_uow_context
  - get_uow_data
  - list_uow_runs
  - get_uow_run
---

# Unit of Work Context and Data System Tools

BRA402 covers the **Execution API** HTTP surface for units of work (paths
use GUIDs). This skill covers the complementary **AI-facing system tools**: a
running brain adding, listing, reading and updating context and data entries on
its **currently active** Unit of Work, and listing and reading the workflow runs
linked to it — no webhook URL, API key, or unit-of-work reference parameter.

**Identity rule:** every tool parameter and every list/detail field that
identifies a context entry, data entry or workflow run uses an **8-character lowercase alphanumeric
reference** (`[a-z0-9]{8}`). Do **not** pass UUIDs.

**Active UoW only:** the unit of work comes from the run (set when the run is started). If no unit
of work is in scope, every tool returns a clear plain-English error. The tools
do not check the unit of work's status, so they work on a **Complete** unit of
work — which is how a UOWEVAL eval (BRA207) reads it.

These are ordinary `system` tools (BRA214). Declarations live under
`tools/uow/` in the brain schema. This skill lists them in frontmatter `tools:`
so a workflow that keeps them under `available-tools` can promote them via
`get_skill`.

---

## The nine tools

| Tool | Purpose | Key parameters | Returns |
|---|---|---|---|
| **`add_uow_context`** | Append narrative context | `title`, `source`; optional `message`, `date`, `tags` | Confirmation with new **reference** |
| **`add_uow_data`** | Append structured data | `source`, `type`, `body`; optional `date`, `tags`, `effort` (seconds) | Confirmation with new **reference** |
| **`update_uow_data`** | str_replace on Body | `uow_data_reference`, `str_replace_old`, `str_replace_new` | Confirmation |
| **`list_uow_context`** | List context (summary) | *(none)* | CSV keyed by `Reference` |
| **`list_uow_data`** | List data (summary) | *(none)* | CSV keyed by `Reference` |
| **`get_uow_context`** | Full context detail | `uow_context_reference` | Markdown |
| **`get_uow_data`** | Full data detail | `uow_data_reference` | Markdown |
| **`list_uow_runs`** | List the unit of work's workflow runs, oldest first | *(none)* | CSV: `Reference`, `Date`, `WorkflowCode`, `Status`, `Grading` |
| **`get_uow_run`** | One run's header and full telemetry | `run_reference` | Markdown header (workflow code, run ID, status, date, grading) + the `{{run.telemetry}}` JSON document |

Intended flow mid-run:

1. `add_uow_context` / `add_uow_data` as the agent records decisions or traces
2. Later turn: `list_uow_context` / `list_uow_data` to discover references
3. `get_uow_context` / `get_uow_data` for full content
4. `update_uow_data` when a data body needs a targeted edit

Reading a whole unit of work (for example in a UOWEVAL eval):

1. Render `{{unitOfWork.summary}}` (BRA204) in the instructions — it lists every
   context, data and run **code** (reference) with its date and title
2. `get_uow_context` / `get_uow_data` / `get_uow_run` for the entries that matter
3. `list_uow_context` / `list_uow_data` / `list_uow_runs` when the summary says
   earlier entries were left out (it keeps the latest 100 per section)

`get_uow_run` returns the same run document as **Export telemetry** on the run
page and `{{run.telemetry}}` in a run eval: every message, tool call and result
in full, including the run's input parameters. Workflow code comes from the
run's workflow (runs carry no code of their own). The eval's own run is in the
list too.

Context entries are **append-only** — there is no `update_uow_context`.

**Retention (BRA634).** Context and data are deleted once the unit of work's
retention has ended (a finished unit of work past its `retainUntilUtc`, with no
eval run in flight — see BRA402). From then on `list_uow_context` and
`list_uow_data` return `The retention period has ended. …` instead of a CSV, and
`get_uow_context`, `get_uow_data` and `update_uow_data` return that message as
an error. `list_uow_runs` and `get_uow_run` are unaffected. An open or
in-progress unit of work is never emptied, and a running eval keeps its input.

---

## Worked example

Mid-run, the agent records a decision and a tool trace:

```
add_uow_context
  title: Chose plan B
  message: Customer preferred the cheaper option.
  source: agent
  tags: decision,customer
→ Unit of work context created with reference ab12cd34.

add_uow_data
  source: tool
  type: quote_snapshot
  body: {"plan":"B","monthly":49}
  tags: quote
  effort: 120
→ Unit of work data created with reference ef56gh78.
```

Later in the same run:

```
list_uow_data
→ Reference,Date,Source,Type,Body,Tags,Effort
  ef56gh78,...,tool,quote_snapshot,"{""plan"":""B""...",quote,120

get_uow_data
  uow_data_reference: ef56gh78
→ full markdown including Tags, Effort and Body

update_uow_data
  uow_data_reference: ef56gh78
  str_replace_old: "monthly":49
  str_replace_new: "monthly":39
→ Unit of work data ef56gh78 body updated.
```

---

## `update_uow_data` str_replace rules

Matching is **exact-first**, then whitespace-tolerant fallback:

1. Exact literal match — if exactly one match, replace it
2. If exact finds zero matches, retry after normalising whitespace / zero-width
   characters
3. Multiple exact matches → hard error (no fallback)
4. Zero matches after both passes → hard error

Errors are plain English, e.g. `str_replace_old matched 0 times — no replacement made`.

---

## Wiring them into a workflow

1. Include the `tools/uow/` group in `brain-compose.yml`.
2. Either inject under workflow `tools:`, or list under `available-tools:` and
   load this skill (`BRA407`) via `get_skill` to promote them.

---

## Safety and scope

- **Brain-scoped, always.** The tools act on the run's brain; it is never a
  parameter.
- **Active Unit of Work only.** Cross-UoW references read as not found.
- **Retention.** Once the unit of work's retention has ended, its context and
  data are gone; the tools say so rather than returning entries (BRA402). A run
  on another unit of work, on no unit of work, or in another brain gets the
  same `Workflow run '…' was not found on the active unit of work.` error.
- **References only.** Agents must copy `Reference` values from list/get /
  create output — never invent Guids.
- Prefer these system tools over outbound HTTP to `POST /units-of-work/{id}/…`
  when the workflow is already running.

---

## See also

- Files a bash-mode workflow writes to the unit of work's `/uow` mount are not context or data entries. Read them with `GET /units-of-work/{id}/files` (**BRA402**) or the unit of work's Files tab in the console.
- **BRA402** — Execution API entities and units of work (HTTP; Guid paths)
- **BRA214** — system tools
- **BRA405** — inbox system tools (same reference / progressive-disclosure pattern)
- **BRA204** — `unitOfWork.summary`, `unitOfWork.runs` and the `code` item field
- **BRA207** — UOWEVAL evals (summary first, then these tools)
- **WF-UNIT-OF-WORK-CONTEXT** — canonical unit-of-work workflow pattern
