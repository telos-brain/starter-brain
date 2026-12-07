---
name: Inbox System Tools
code: BRA405
version: 19
description: The in-brain system tools for operating the learning-signal inbox
  — create_inbox_entry, create_inbox_cluster, list_inbox_entries,
  get_inbox_entry, update_inbox_entry, list_inbox_tasks, add_inbox_task and
  update_inbox_task. All identity is by 8-character reference (never UUID);
  workflows are selected by code. Covers how PENDING tasks auto-run from the
  linked workflow's inbox trigger (see BRA404). For clustering related entries,
  see BRA413 (create_inbox_cluster). For persisting a run quality score and a
  per-skill grade, see BRA406 (set_run_grading, set_skill_grading). For listing
  Organisation members and assigning tasks by email, see BRA408 (list_users,
  assign_task_to_user).
tools:
  - create_inbox_entry
  - create_inbox_cluster
  - list_inbox_entries
  - get_inbox_entry
  - update_inbox_entry
  - list_inbox_tasks
  - add_inbox_task
  - update_inbox_task
---

# Inbox System Tools

BRA404 covers the **Execution API** HTTP surface for inbox intake (paths
use GUIDs). This skill covers the complementary **AI-facing system tools**: a
running brain creating, listing, reading and updating its own inbox entries and
tasks — no webhook URL or API key.

**Identity rule:** every tool parameter and every list/detail field that
identifies an entry or task uses an **8-character lowercase alphanumeric
reference** (`[a-z0-9]{8}`). Do **not** pass UUIDs. Linked workflows are named by
**`workflow_code`**, not `workflow_id`.

These are ordinary `system` tools (BRA214). Declarations live under
`tools/inbox/` in the brain schema (and sample brains). This skill lists them in
frontmatter `tools:` so a workflow that keeps them under `available-tools` can
promote them via `get_skill` (same pattern as BRA203 / `WF-SKILL-UPDATE`).

**Run grading** (`set_run_grading`) and **skill grading** (`set_skill_grading`)
are declared in the same `tools/inbox/` group but documented in **BRA406**.
Eval workflows typically call `create_inbox_entry`, `set_run_grading`, and
`set_skill_grading` once per skill the run loaded (BRA207). Read each skill's
criteria first with `get_skill_success_criteria` (BRA411).

---

## The inbox tools

| Tool | Purpose | Key parameters | Returns |
|---|---|---|---|
| **`create_inbox_entry`** | Create a learning signal | `title`, `body`, `routing_type`; optional `source`, `status`, `weight`, `workflow_name`, `entity_name`, `unit_of_work_name` | Confirmation with new entry **reference** |
| **`create_inbox_cluster`** | Consolidate related entries | `inbox_entry_references`, `cluster_title`, `cluster_description` | Confirmation with new cluster **reference** (BRA413) |
| **`list_inbox_entries`** | List entries (optional filters) | `status`, `routing_type`, `count` | CSV keyed by `Reference` |
| **`get_inbox_entry`** | Full entry + tasks | `inbox_entry_reference` | Markdown |
| **`update_inbox_entry`** | Status, routing type, title, body, and/or absolute weight | `inbox_entry_reference`, `status`, `routing_type`, `title`, `body`, `weight` | Confirmation |
| **`list_inbox_tasks`** | Tasks for one entry | `inbox_entry_reference` | CSV keyed by `Reference` |
| **`add_inbox_task`** | Create a task | `inbox_entry_reference`, `workflow_code`, `instructions`, optional `assigned_to`, optional `type` | Confirmation with new task reference |
| **`update_inbox_task`** | Status / type / action; approve | `inbox_task_reference`, `status`, `type`, `action` | Confirmation |

Intended flows:

- **Learning evals:** `create_inbox_entry` (once per learning, with source-context
  metadata when available), then `set_run_grading`, then `set_skill_grading`
  once per loaded skill (BRA406 / BRA207)
- **Triage / review:** list entries → get entry → cluster related signals
  (`create_inbox_cluster`, BRA413) or overwrite title/body → list/add/update tasks

---

## Parameter reference (no UUIDs)

| Tool | Parameter | Notes |
|---|---|---|
| `create_inbox_entry` | `title`, `body`, `routing_type` | Required |
| `create_inbox_entry` | `source` | Optional producing-system label. Defaults to `agent` when omitted |
| `create_inbox_entry` | `weight` | Optional positive integer. Defaults to 1 when omitted |
| `create_inbox_entry` | `workflow_name`, `entity_name`, `unit_of_work_name` | Optional source-context labels for triage grouping |
| `create_inbox_cluster` | `inbox_entry_references` | Required; comma-separated, at least two |
| `create_inbox_cluster` | `cluster_title`, `cluster_description` | Required |
| `list_inbox_entries` | `status`, `routing_type`, `count` | All optional; see below |
| `get_inbox_entry` | `inbox_entry_reference` | Required |
| `update_inbox_entry` | `inbox_entry_reference` | Required; plus at least one of `status`, `routing_type`, `title`, `body`, `weight` |
| `update_inbox_entry` | `weight` | Optional positive integer. Sets this entry's absolute weight. Omit to leave it unchanged. Does not recalculate cluster weight |
| `list_inbox_tasks` | `inbox_entry_reference` | Required |
| `add_inbox_task` | `inbox_entry_reference` | Required |
| `add_inbox_task` | `workflow_code` | Optional — workflow **code**, not id |
| `add_inbox_task` | `instructions` | Optional — instructions-only task action |
| `add_inbox_task` | `assigned_to` | Optional — email of an active Organisation member; omit/null leaves unassigned (BRA408) |
| `add_inbox_task` | `type` | Set `WORKFLOW`, `SKILL`, `TOOL`, or `MEMORY` for that Learning Centre quadrant; `TASK` for a general task; `TRIAGE` for triage; `PLAN` for planning |
| `update_inbox_task` | `inbox_task_reference` | Required |
| `update_inbox_task` | `status` / `type` / `action` | At least one required |
| `update_inbox_task` | `type` | Same values as `add_inbox_task`. Set it to the quadrant or purpose of the task |

Deprecated / invalid for these tools: `id`, `inbox_entry_id`, `workflow_id`,
`task_id`.

---

## `create_inbox_entry`

Creates an inbox entry the same way as `POST /inbox`, without an outbound HTTP
call. Prefer this over a declared HTTP tool that `POST`s to a host URL — no
API key, no localhost.

Required: `title`, `body`, `routing_type` (`SKILL_UPDATE`, `WORKFLOW_UPDATE`,
`TOOL_UPDATE`, `MEMORY_UPDATE`, `SYSTEM_CHANGE`, or a brain-defined value).
Optional: `source`, `status`, `weight` (positive integer, default 1), and source-context labels for triage grouping:

| Parameter | Notes |
| --- | --- |
| `workflow_name` | Subject workflow **code**. When omitted on a run eval, filled from the subject run |
| `entity_name` | Entity name. When omitted, filled from the subject run (or the eval run's entity) |
| `unit_of_work_name` | Unit-of-work **title**. When omitted, filled from the subject run (or the eval run's unit of work) |
| `weight` | Absolute signal weight. Omit for the default of 1. Stored before stage-1 trigger matching |

On a `workflowrun:complete` eval, omit these three. `create_inbox_entry` copies
them from the run being graded. They are also present on `{{run.telemetry}}`.
Do not invent values.

The tool also stores the calling run's entity id and unit-of-work id. Those
ids are not parameters, and they are not derived from `entity_name`. A name is
only a label. If the calling run has no entity, the entry has none either.
A later task with `scope: inherit-entry` then stays brain-scoped (BRA217 §3b).
Passing `entity_name: Security` does not attach the entry to an entity called
Security.

| `status` | Behaviour |
| --- | --- |
| omitted / `PENDING` | Stage-1 inbox trigger matching runs (entry `routing_type` + learning mode + weight — BRA404), then the entry auto-promotes to `PROCESSED` |
| `PROCESSED` | Created without firing inbox triggers — preferred for grade-linked findings that should not spawn tasks |

Returns a confirmation including the new entry's **reference**, **Depth**, and
how many triggered tasks were created. Those tasks start `PENDING`; auto-run vs
`AWAITING_APPROVAL` is decided later from each task's linked workflow (BRA404
stage 2).

**Depth** (the same counter as a nested workflow run):

| How the entry is created | Depth |
| --- | --- |
| Management / Execution API, email, Granola, etc. | `1` |
| `create_inbox_entry` from a run **not** linked to an inbox entry | `1` |
| `create_inbox_entry` from a workflow triggered by an inbox entry or task | parent entry `Depth + 1` |

So a top-level inbox signal is depth 1; a learning created by a workflow that
ran from that entry is depth 2; and so on.

Canonical YAML: `tools/inbox/create-inbox-entry.yml`.

---

## `create_inbox_cluster`

Consolidates related inbox entries into one PROCESSED cluster entry. Full
contract, when-to-use guidance, and atomic behaviour: **BRA413**.

Canonical YAML: `tools/inbox/create-inbox-cluster.yml`.

---

## `list_inbox_entries`

Optional filters:

| Parameter | Default / behaviour |
| --- | --- |
| `status` | Omit for open entries (`PENDING` and `PROCESSED`). Pass `ALL` for every status, a single status, or a comma-separated list |
| `routing_type` | Optional exact filter |
| `count` | Maximum rows after sort; defaults to `50` when omitted or not a positive integer |

Sorted by **Weight** descending, then **Date** descending. Clustered source
entries (those already in a cluster) are omitted from the default open list — they have
been absorbed. Returns a count line (`N inbox entries` or
`N inbox entries (showing M)`) then CSV:

`Reference,Date,Title,Source,WorkflowName,EntityName,UnitOfWorkName,Weight`

`Date` is `d MMM yy, HH:mm` (e.g. `1 Jul 26, 09:00`).

Use `get_inbox_entry` for the body.

## `get_inbox_entry`

Requires `inbox_entry_reference`. Returns markdown with entry scalars (including
WorkflowName, EntityName, UnitOfWorkName, Weight, and Cluster as an 8-character
reference), full body, and a task list (each task by **reference**, with
`workflow` as a **code**).

## `update_inbox_entry`

Requires `inbox_entry_reference` and at least one of `status`, `routing_type`,
`title`, `body`, or `weight`. A call that sets only `weight` succeeds. Entry
lifecycle is `PENDING → PROCESSED → COMPLETED`. Terminal `COMPLETED` cannot be
overwritten.

`title` (max 500) and `body` are plain overwrites when supplied. Prepend the
previous body yourself when consolidating history — the tool does not keep a
revision log.

`weight` is an optional absolute positive integer (1 or greater). It is saved
on this entry before the tool returns, so a following
`add_inbox_task` reads the new value at stage 2. Omit `weight` to leave the
stored weight unchanged. The confirmation states the weight that was saved.
Cluster weight is the sum of source weights taken when the cluster was created
and is not recalculated here.

## `list_inbox_tasks`

Requires `inbox_entry_reference`. Returns CSV for that entry only:

`Reference,Status,Type,WorkflowCode,Action,Response,CreatedAt,UpdatedAt`

## `add_inbox_task`

Requires `inbox_entry_reference`. Optional `workflow_code` (resolved server-side),
`instructions` (stored as the task action — instructions-only; entry content
reaches triggered workflows via `{{inboxEntry.*}}`, see BRA204), and
`assigned_to` (email of an active Organisation member — same validation as
`assign_task_to_user` in **BRA408**; omit or pass null to leave unassigned).
Set `type` to what the task is for: `WORKFLOW`, `SKILL`, `TOOL`, or `MEMORY`
when it belongs in that Learning Centre quadrant, `TASK` for a general task,
`TRIAGE` for triage, or `PLAN` for planning.
Creates status `PENDING` and returns the new task's **reference**.

**Auto-run:** the engine decides from the **workflow named by
`workflow_code`**, not from the second-segment routing pattern. If that
workflow has an `inbox:…` trigger whose learning-mode qualifier, optional
weight threshold, and optional fifth-segment routing code are satisfied
(weight / routing are the parent entry's **current** values), the task moves
`PENDING → RUNNING` and runs. Otherwise it moves to `AWAITING_APPROVAL` for
human sign-off. Full rules: **BRA404** (Inbox triggers — two stages). Workflow
`trigger-mode` does not control this path. Apply-learning workflows typically
declare `inbox:*:high:10`; add `:<RoutingType>` to limit auto-run to one
routing code.

To assign an **existing** task, use `assign_task_to_user` (**BRA408**) instead
of recreating it.

## `update_inbox_task`

Requires `inbox_task_reference` and at least one of `status`, `type`, or `action`.
Set `type` the same way as `add_inbox_task`: the Learning Centre quadrant, or
`TASK`, `TRIAGE`, or `PLAN`.
Forward-only task lifecycle. Setting `status` to `RUNNING` from
`AWAITING_APPROVAL` **approves** the task and runs the linked workflow
synchronously (settles `COMPLETED` or `FAILED`; never left stranded in
`RUNNING`).

---

## Wiring them into a workflow

1. Include the `tools/inbox/` group in `brain-compose.yml`.
2. Either inject under workflow `tools:`, or list under `available-tools:` and
   load this skill (`BRA405`) via `get_skill` to promote them.

Minimal declaration for create:

```yaml
name: create_inbox_entry
version: 1
description: >-
  Creates a single inbox entry recording one learning signal.
system:
  tool: create_inbox_entry
parameters:
  - name: title
    param: title
    type: string
    required: true
  - name: body
    param: body
    type: string
    required: true
  - name: routing_type
    param: routing_type
    type: string
    required: true
```

---

## Safety and scope

- **Brain-scoped, always.** The tools act on the run's brain; it is never a
  parameter. Cross-brain references read as not found.
- **References only.** Agents must copy `Reference` values from list/get /
  create output — never invent Guids.
- **Creating entries** uses the `create_inbox_entry` **system** tool (this
  skill). The Execution API `POST /inbox` (BRA404) remains available for
  external harnesses; eval workflows should prefer the system tool.

---

## See also

- **BRA404** — Execution API inbox (HTTP; Guid paths) and **inbox trigger stages**
  (entry create vs task auto-run, learning-mode qualifiers, weight thresholds)
- **BRA217** — authoring `trigger: inbox:…` / learning-mode / weight on workflows
- **BRA207** — learning-eval workflows that call `create_inbox_entry`
- **BRA413** — `create_inbox_cluster` (consolidate related entries)
- **BRA406** — `set_run_grading` and `set_skill_grading` (persist 0–100 scores on a run and on each skill it loaded)
- **BRA204** — `{{inboxEntry.*}}` / `{{task.*}}` / `{{#inboxTasks}}` template tags
- **BRA408** — `list_users` / `assign_task_to_user` (Organisation members and
  task assignment)
- **WF-INBOX-ENTRY-CONTEXT** — canonical TRIGGERED inbox workflow pattern
