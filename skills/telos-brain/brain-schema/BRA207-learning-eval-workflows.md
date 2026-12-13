---
name: Learning Eval Workflows
code: BRA207
version: 23
description: How to author type EVAL (workflow-run) and UOWEVAL
  (unit-of-work) learning-eval workflows that grade a completed unit of work
  or workflow run, inject telemetry via template tags, persist a 0–100 score
  with set_run_grading, grade each skill the run loaded with
  get_skill_success_criteria and set_skill_grading, and create inbox
  learnings with create_inbox_entry — including the Run eval button (type)
  and automatic runs (trigger). A UOWEVAL eval reads {{unitOfWork.summary}}
  first and pulls context, data and runs by code with the BRA407 tools. Callers start or fetch a run's eval with
  POST /runs/{runId}/eval on the Execution API (BRA403). That call does
  not re-evaluate a run that already has an eval.
---

# Learning Eval Workflows

Learning evals sit in the middle learning loop: after work finishes, an eval
workflow grades the session, records a **0–100 quality score** on the subject
run, grades each skill that run loaded, extracts actionable learnings, and
posts each one to the **inbox**. Nothing is applied automatically.

There are two eval surfaces:

| Surface | Identity | Automatic trigger | Telemetry in instructions | Typical code |
| --- | --- | --- | --- | --- |
| Unit of work | `type: UOWEVAL` (BRA632) | `unitofwork:complete` (optional; omit for Run eval only) | `{{unitOfWork.summary}}` (BRA633), then `get_uow_context` / `get_uow_data` / `get_uow_run` by code (BRA204 / BRA407) | `WF-EVAL` |
| Workflow run | `type: EVAL` | `workflowrun:complete[:<code>][:<mode>]` (optional) | `{{run.telemetry}}` + `{{run.reference}}` / `{{run.workflowName}}` / `{{run.entityName}}` / `{{run.unitOfWorkName}}` (BRA204) | `WF-EVAL-RUN` |

This skill focuses on **authoring** those workflows in the brain schema. For the
`set_run_grading` and `set_skill_grading` contracts, see **BRA406**. For reading
a skill's `success_criteria`, see **BRA411**. For the inbox lifecycle after
learnings land, see **BRA404** / **BRA405**. For run OTEL shape, and for `POST /runs/{runId}/eval`, see **BRA403**.
For all template tags, see **BRA204**. Skill file fields: **BRA215**.

---

## 1. Manual workflow-run eval (recommended starting point)

Use this when you want an admin to click **Run eval** on a Completed, Failed,
or AwaitingInput run in the brain UI, rather than grading every run automatically.

### 1.1 Frontmatter checklist

Create a markdown file under `workflows/` (e.g. `wf-eval-run.md`):

```markdown
---
name: Learning Eval (Run)
code: WF-EVAL-RUN
type: EVAL
version: 1
description: Grades a completed workflow run and each skill it loaded, records the scores, and creates inbox learnings.
model: anthropic/claude-sonnet-5-5
system-prompt-code: <your-system-prompt-workflow-code>

# Optional — omit for Run eval only. A learning-mode qualifier enables auto:
# trigger: workflowrun:complete:WF-REVIEW:high

output-tokens: 4096, 8192
caching: automatic
max-turns: 15
thinking: effort
max-runs-per-hour: 500

tools:
  - create_inbox_entry
  - set_run_grading
  - get_skill_success_criteria
  - set_skill_grading
---
```

| Field | Required value | Why |
| --- | --- | --- |
| `type` | `EVAL` | Identity — shows **Run eval** and is the workflow that button starts. Do not use `TRIGGERED` for run evals. |
| `trigger` | omit, or `workflowrun:complete[:<workflow-code>][:<learning-mode>]` | Automatic only. A `low\|medium\|high` qualifier is what enables automatic runs. See §2.1. |
| `trigger-mode` | omit for eval | Inbox-only field; ignored for eval |
| `tools` | must include `create_inbox_entry`, `set_run_grading`, `get_skill_success_criteria`, and `set_skill_grading` | System tools (BRA405 / BRA406 / BRA411) |
| `max-runs-per-hour` | elevated (e.g. `500`) | Avoids throttling under batch review |

### 1.2 Instructions body

Inject the subject run's reference and full telemetry, then instruct the model
to grade, create learnings, and **persist the scores**:

```markdown
# Instructions

You are evaluating a single completed workflow run. Ground every claim in the
telemetry below. The input message is only a short trigger.

## Subject run

Reference (use this exact value for set_run_grading and set_skill_grading): {{run.reference}}

## Run telemetry

{{run.telemetry}}

1. Reconstruct what was asked, what the agent did (including tool calls), and
   how it turned out.
2. Assign an integer grade 0–100 against expected outcomes.
3. Identify discrete, actionable learnings. If nothing to improve, create no
   entries.
4. For each learning, call `create_inbox_entry` exactly once with:
   - `title`, `body`, `routing_type`
   - optional `status: PROCESSED` when the finding should not fire inbox
     trigger workflows (typical for grade-linked findings)
   - omit `workflow_name`, `entity_name`, `unit_of_work_name` — the tool fills
     them from the subject run (workflow code, entity name, unit-of-work title).
     Those names are also on `{{run.telemetry}}`.
5. Call `set_run_grading` exactly once with:
   - `run_reference` — the subject reference shown above ({{run.reference}})
   - `grading` — the integer 0–100
   - `inbox_entry_reference` — optional; the primary learning's reference
6. Grade every distinct skill the run loaded. A loaded skill is a `get_skill`
   call in the telemetry, or a `<skill:CODE - Title>` block inlined at the start
   of the run (`injected-skills`). For each code, call `get_skill_success_criteria`, then `set_skill_grading`
   once with `run_reference` ({{run.reference}}), `skill_code`, and `grading`
   (0–100). Start from `success_criteria`; when that is empty, start from
   `description`. Judge helpfulness, gaps, and quality and length. One grade
   covers every load of that skill in the run. Skip this step when the run
   loaded no skills. Skill grades sit beside the run grade and do not change it.
7. Reply with a one- or two-line summary of the run grade, the skills you
   graded, and how many learnings you recorded.
```

Canonical reference workflow: **`WF-EVAL-RUN`** in `workflows/WF-EVAL-RUN.md`.

### 1.3 System tools

#### `create_inbox_entry` (BRA405)

Runs inside the brain — no outbound HTTP. Declare under
`tools/inbox/create-inbox-entry.yml`.

| Parameter | Notes |
| --- | --- |
| `title`, `body`, `routing_type` | Required |
| `source` | Optional producing-system label |
| `status` | Optional: `PENDING` (default — triggers fire, then auto-`PROCESSED`) or `PROCESSED` (skip triggers) |
| `workflow_name` | Optional. Subject workflow **code**. When omitted on a run eval, filled from the subject run |
| `entity_name` | Optional. Entity name. When omitted, filled from the subject run (or the eval run's entity on a unit-of-work eval) |
| `unit_of_work_name` | Optional. Unit-of-work **title**. When omitted, filled from the subject run (or the eval run's unit of work) |

The same call stores the eval run's entity id and unit-of-work id. The names
above do not choose the entity. See BRA217 §3b for how a task workflow picks
that id up.

### 1.4 Getting the learning onto an entity blueprint

A unit-of-work eval already runs with the entity in scope. The inbox entry
keeps that entity id. The task that should write the entity blueprint has to
opt in, or it only sees brain blueprints such as `company` and `memory`.

On `WF-REVIEW-BLUEPRINT` (and only that task workflow) set:

```yaml
scope: inherit-entry
```

Then deploy. A task run for an entry that has an entity id copies that id, and
the `projects` blueprint (or whichever blueprint matches the entity type) is
the one in scope. The run page shows "Inherited from the inbox entry".

Leave the key off `WF-UPDATE-SKILL` and the other task workflows. They stay
brain-scoped even when the entry names an entity.

If the entry has no entity id (for example, the eval run had no entity), the
review task stays brain-scoped and a warning is logged with the entry and the
task. Do not fix that by typing the entity name on the entry. Run the eval
again from the scoped unit of work so a new entry is stored with the id.

When the run can see more than one blueprint, pass `blueprint` to
`add_blueprint_entry`. The scope does not file the learning by itself.

#### `set_run_grading` (BRA406)

Persists the quality score on the **subject** run. Declare under
`tools/inbox/set-run-grading.yml`.

| Parameter | Notes |
| --- | --- |
| `run_reference` | Required — use **`{{run.reference}}`**, not the `id` UUID inside the telemetry |
| `grading` | Required — integer 0–100 |
| `inbox_entry_reference` | Optional — links the grade tag to an inbox entry |

#### `get_skill_success_criteria` (BRA411)

Reads one skill's code, name, description, and `success_criteria`. Declare
under `tools/system-tools/get-skill-success-criteria.yml`. Pass `code` from a
`get_skill` call in the subject telemetry. It does not load the skill, so it
does not count as a use.

#### `set_skill_grading` (BRA406)

Persists a 0–100 grade for one skill on the **subject** run. Declare under
`tools/inbox/set-skill-grading.yml`. Call it once per distinct loaded skill.

| Parameter | Notes |
| --- | --- |
| `run_reference` | Required — the same `{{run.reference}}` as `set_run_grading` |
| `skill_code` | Required — a code that run loaded with `get_skill` |
| `grading` | Required — integer 0–100 |

A skill loaded more than once gets that one grade on every load. The run grade
is unchanged. Snapshot writes `usage_30_days` and `grading_30_days` from these
grades (BRA215). The skill page shows them.

### 1.5 Deploy and run

1. Deploy the brain schema (CLI or Management API) so the workflow and tools are
   uploaded. Bump `version` when changing an existing eval.
2. Open a **Completed** or **Failed** workflow run in the admin UI
   (`/brains/{instance}/runs/{runId}`).
3. Click **Run eval** (visible on any evaluable run when the brain has an
   `EVAL` workflow; hidden on eval runs themselves).
4. When the eval finishes: learnings appear in the inbox; the run shows a
   traffic-light grade when `set_run_grading` succeeded; each graded skill
   shows on that skill's usage chart.

Re-evaluation is allowed from the button — it can be used again on the same
run (overwrites the previous grade).

Callers outside the admin UI use the Execution API instead of the button:

`POST /runs/{runId}/eval` (BRA403). `runId` is the subject run's GUID or its
8-character reference. No body. The first call starts every active `EVAL`
workflow for that run and ignores `trigger`, the same override as the button.
A later call returns that eval: still running, finished (run grade, per-skill
grades, and the eval's final message), or failed. It does **not** start
another eval, including after a failure. Use the button when you need to
grade the run again.

---

## 2. Automatic workflow-run eval

`type: EVAL` is enough for the **Run eval** button on every evaluable run.
Automatic runs need a **learning-mode qualifier** on `trigger`. There is no
`trigger-mode: automatic` for evals — that field is ignored. Omit `trigger`,
or leave it unqualified, and the workflow never auto-runs.

```markdown
# Any completed run, only when the brain is in high learning mode
trigger: workflowrun:complete:high
```

```markdown
# Only WF-REVIEW, and only at high learning mode
trigger: workflowrun:complete:WF-REVIEW:high
```

```markdown
# Several automatic conditions (OR)
trigger:
  - workflowrun:complete:WF-REVIEW:high
  - workflowrun:complete:WF-CHAT:high
```

### 2.1 Trigger segments

| Pattern | Subject workflows | Runs automatically |
| --- | --- | --- |
| *(omit `trigger`)* | — | Never |
| `workflowrun:complete` | All | Never |
| `workflowrun:complete:WF-REVIEW` | `WF-REVIEW` only | Never |
| `workflowrun:complete:high` | All (`*` implied) | When brain mode is `high` |
| `workflowrun:complete:WF-REVIEW:high` | `WF-REVIEW` only | When brain mode is `high` |
| `workflowrun:complete:*:high` | All | When brain mode is `high` |

A third segment that is `low`, `medium`, or `high` is the learning-mode
qualifier — that is what turns auto on. Any other third segment is a workflow
**code** (manual-only unless you add a fourth-segment qualifier). Use a fourth
segment when you need both. Multiple YAML list entries are OR. `low|medium|high`
cannot be a bare third-segment workflow code; write
`workflowrun:complete:low:high` to mean workflow `low` at high mode.

Learning-mode qualifiers use `off < low < medium < high` (brain mode must meet
or exceed the qualifier), matching inbox triggers (**BRA217**).

**Behaviour:**

- When a workflow run reaches `Completed` (one-shot finish, session `complete`,
  or inactivity timeout), every `EVAL` workflow whose **qualified** pattern
  matches is started.
- Runs of `type: EVAL` workflows are **not** auto-evaluated (prevents
  eval-of-eval loops). The **Run eval** button is also hidden on those runs.
- Prefer fixing known issues before adding a `:high` (or other) qualifier —
  continuous evals against an unfixed problem spam the inbox with the same
  learning.
- Typical production shape: one `EVAL` workflow, no trigger (button only),
  then add a qualified line for trusted workflows at `high` when you are
  ready to auto-eval.

The admin **Run eval** button shows whenever the brain has an `EVAL` workflow
and the subject run is not itself an eval. A manual Run eval **ignores** the
trigger (operator override). `trigger-mode` does not affect either path.

---

## 3. Unit-of-work eval

This path is independent of run evals. The unit-of-work eval is resolved by
**type**, not by code (BRA632):

```markdown
---
code: WF-EVAL            # any code; the type is what matters
type: UOWEVAL
trigger: unitofwork:complete   # optional: automatic on completion
# trigger-mode is not used when a unit of work completes
tools:
  - list_uow_context
  - get_uow_context
  - list_uow_data
  - get_uow_data
  - list_uow_runs
  - get_uow_run
  - set_unit_of_work_grading
  - create_inbox_entry
---
```

| | Behaviour |
| --- | --- |
| `type: UOWEVAL` | Identity. Shows **Run eval** on the unit of work page and enables bulk eval on the entity's Units of work tab whenever an active `UOWEVAL` workflow exists. Every active `UOWEVAL` workflow runs. |
| `trigger: unitofwork:complete` | Automatic: also runs when `POST /units-of-work/{id}/complete` succeeds. Omit for Run eval only. |
| Status rule | Only `Complete` units of work are evaluated (others return 409). |
| Re-eval | Allowed from Run eval / the API; refused (409 `eval_running`) while an eval run for the unit of work is still in flight. Bulk eval skips units that already have an eval. |
| Tracking | `UnitsOfWork.EvalRunId` holds the latest eval run, `EvalCompletedDate` when an eval was attempted, and `Grading` (0–100) the grade. |

Grade with **`set_unit_of_work_grading`** (`grading` 0–100; omit
`unit_of_work_reference` to grade the unit of work the eval run is scoped to;
optional `inbox_entry_reference`). `set_run_grading` and `set_skill_grading`
apply to **workflow runs** — use them on the run-eval path (`WF-EVAL-RUN`).

### 3.1 Summary first, detail on demand (BRA633)

Put `{{unitOfWork.summary}}` in the Instructions. It is a short markdown
overview — entity, title, status, dates, then Context, Data and Runs tables of
date, **code** and title (BRA204). It carries no bodies, so a long unit of
work stays small. Then tell the eval to open what matters by code:

| Need | Tool (BRA407) | Parameter |
| --- | --- | --- |
| A context entry's message | `get_uow_context` | `uow_context_reference` |
| A data entry's body | `get_uow_data` | `uow_data_reference` |
| A workflow run's full telemetry (same document as Export telemetry) | `get_uow_run` | `run_reference` |
| Everything, when the summary says earlier entries were left out (it keeps 100 per section) | `list_uow_context` / `list_uow_data` / `list_uow_runs` | — |

```markdown
# Instructions

{{unitOfWork.summary}}

Read the summary, then open the context, data and runs that matter with
get_uow_context, get_uow_data and get_uow_run (by code). Grade the unit of work
0–100 with set_unit_of_work_grading and create one inbox entry per learning.
```

Every tool above must be listed under `tools:` and declared by a tool group the
brain deploys (`tools/uow/` in the brain schema). A tool the workflow lists but
the brain does not declare fails the deploy. The tools work on a `Complete`
unit of work. The eval's own run is in the Runs list too — skip it. Pick the
subject workflow code for `create_inbox_entry.workflow_name` from the Runs
list. The Variables section lists only non-sensitive variables; until
unit-of-work variables can be marked sensitive it lists none.

The older pattern — `{{#unitOfWork.context}}` / `{{#unitOfWork.data}}` loops
with full bodies in the prompt — still works, now with a `code` field on each
item.

Start one on demand with `POST /units-of-work/{id}/eval` (Execution API) or
`POST /brains/{instance}/units-of-work/{id}/eval` (Management API). The old
convention (code `WF-EVAL`, `type: TRIGGERED`) no longer runs — change the
type to `UOWEVAL`.

---

## 4. Template scopes used by evals

| Tag | Scope | When it resolves |
| --- | --- | --- |
| `{{run.reference}}` | `run` | Subject run's 8-character AI-facing reference (for `set_run_grading` and `set_skill_grading`) |
| `{{run.telemetry}}` | `run` | The subject run, same `run` object as Export telemetry. Full messages and thinking |
| `{{unitOfWork.summary}}` | `unitOfWork` | The eval run has a unit of work; blank otherwise (BRA633) |
| `{{#unitOfWork.context}}` / `{{#unitOfWork.data}}` / `{{#unitOfWork.runs}}` | `unitOfWork` | The eval run has a unit of work. Items carry `code` for the BRA407 get tools |

Unresolvable tags render blank (BRA204 silent-blank contract). Always put the
telemetry blocks in the Instructions, not only in the short trigger message.

**Important:** `id` inside `{{run.telemetry}}` is the run's UUID, not the
8-character run reference. Always use `{{run.reference}}` for `set_run_grading`
and `set_skill_grading`.

---

## 5. Grading guidance (prompt design)

Good eval instructions:

- Require evidence from the injected telemetry / logs
- Ask for an explicit **integer 0–100** and call `set_run_grading` once
- Ask for a separate **integer 0–100** per loaded skill: read
  `get_skill_success_criteria`, then call `set_skill_grading` once per code.
  Judge helpfulness, gaps, and quality and length. A clear skill problem can
  also be a `SKILL_UPDATE` learning
- Ask for **discrete** learnings (one inbox entry each)
- Allow "nothing to improve" with zero `create_inbox_entry` calls — still call
  `set_run_grading` when you have a score, and still grade every loaded skill
- Map each learning to a single `routing_type`
- Use a capable model and enough `output-tokens` / `thinking` for reflection

Suggested score bands (aligned with the admin UI traffic-light tag):

| Band | Meaning |
| --- | --- |
| 80–100 | Met outcomes cleanly |
| 50–79 | Partial / recoverable issues |
| 0–49 | Missed outcomes or serious errors |

Avoid:

- Dumping the same learning twice
- Inventing failures not present in the logs
- Passing the telemetry `id` as `run_reference`
- Auto-applying schema or code changes from the eval (humans apply via inbox)

---

## 6. Related skills and examples

| Resource | Role |
| --- | --- |
| **BRA222** | What to change once a learning is trusted (tool, prompt, budget, or a person) |
| **BRA217** | Workflow frontmatter (`type`, `trigger`, `trigger-mode`, tools) |
| **BRA204** | `run.reference`, `run.telemetry`, `unitOfWork.*` tag taxonomy (incl. `unitOfWork.summary`, `unitOfWork.runs`) |
| **BRA407** | Unit-of-work read tools for UOWEVAL evals (`get_uow_context`, `get_uow_data`, `get_uow_run`, lists) |
| **BRA403** | OTEL run telemetry; `POST /runs/{runId}/eval` starts or fetches the eval |
| **BRA404** | Inbox HTTP surface; inbox trigger stages (entry create vs task auto-run) |
| **BRA405** | Inbox system tools (`create_inbox_entry`, `create_inbox_cluster`, …) |
| **BRA406** | `set_run_grading` and `set_skill_grading` contracts and operator surfaces |
| **BRA411** | `get_skill_success_criteria` |
| **BRA215** | Skill `success_criteria`; snapshot `usage_30_days` / `grading_30_days` |
| **BRA413** | `create_inbox_cluster` — consolidate related inbox entries |
| `workflows/WF-EVAL-RUN.md` | Canonical `type: EVAL` run-eval workflow |
| Salesmate `wf-eval.md` / `wf-eval-run.md` | Sample brain copies |
