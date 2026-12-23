---
name: Template Tag Taxonomy
code: BRA204
description: Canonical reference for double-curly-bracket template tags used in workflow Instructions, tool response-markdown / error-markdown, and tool audit title / body. Covers the input scope from Execution API variables, workflow-tool / run_workflow parameters, and input-tools mappings, and the arguments scope for the call being audited.
version: 33
---

# Template Tag Taxonomy

This skill is the **single source of truth** for the template tag syntax used by
the brain. Use it when authoring or editing:

- Workflow `Instructions` markdown
- Tool YAML `response-markdown` and `error-markdown` fields
- Tool YAML `audit.title` and `audit.body` (**BRA218**)

No other reference is required. Tags that cannot be resolved render as blank —
never an error — so typos produce empty output silently.

---

## 1. Why double-curly-bracket syntax

Template tags use `{{...}}` (not angle brackets or single braces) so they remain
**YAML-safe** when embedded in tool definitions and markdown. Angle-bracket or
single-curly alternatives conflict with YAML structure and Markdown parsing.

---

## 2. Tag types

### 2.1 Scalar substitution

```text
{{scope.field}}
{{scope.nested.field}}
```

Replaces the tag with the resolved string value, or blank if unresolvable.

**Example — entity name:**

```markdown
Working on **{{entity.name}}**.
```

**Example — entity variable key:**

```markdown
Organisation id: {{entity.organisationId}}
```

### 2.2 Iteration

```text
{{#collection}}
...body...
{{/collection}}
```

Repeats the body once per item. Nesting is supported to arbitrary depth.
Unresolvable or empty collections render nothing.

**Inside hierarchical loops**, prefer the **qualified** singular prefix
(`skillBook`, `category`, `skill`). **Inside unit-of-work record loops**, use
**short form** field names (`date`, `time`, `title`, `source`, `body`).

### 2.3 Conditionals

```text
{{#if condition}}
...body...
{{/if}}
```

Supported condition forms:

| Form | Meaning |
| --- | --- |
| `path` | Truthy when the value is non-null, non-blank, or a non-empty collection |
| `path == "value"` | String equality (ordinal) |
| `path != "value"` | String inequality (ordinal) |

String literals may use double or single quotes. There is no full expression
language (no `&&`, `||`, comparisons other than `==` / `!=`).

**Example:**

```markdown
{{#if result.status == "error"}}
The call failed: {{result.message}}
{{/if}}

{{#if entity.name}}
Entity in scope: {{entity.name}}
{{/if}}
```

---

## 3. Scopes

Only scopes referenced by tags in the content are loaded (lazy load).

### 3.1 `entity`

| | |
| --- | --- |
| **Type** | Scalar + open key/value bag |
| **Sort** | N/A |
| **Requires** | An entity on the run; otherwise only `entity.resolved` (false) is set |

| Field | Description |
| --- | --- |
| `entity.resolved` | `true` when the run has an entity **and** it was found; `false` when the run has no entity or it was not found. `{{#if entity}}` and `{{#if entity.resolved}}` are both false in that case |
| `entity.name` | Entity display name |
| `entity.{variableKey}` | Value of a runtime entity variable (any key set on the entity) |

**Example:**

```markdown
# Context
Customer: {{entity.name}}
Region: {{entity.region}}
```

---

### 3.2 `unitOfWork`

| | |
| --- | --- |
| **Type** | Scalars + variable bag + markdown summary + three enumerable collections |
| **Sort** | Date ascending (then creation order) for every collection, `runs` included |
| **Requires** | A unit of work on the run, and that unit of work found; otherwise only `unitOfWork.resolved` (false) is set |

| Field | Description |
| --- | --- |
| `unitOfWork.resolved` | `true` when the run has a unit of work **and** it was found; `false` otherwise. `{{#if unitOfWork}}` and `{{#if unitOfWork.resolved}}` are both false in that case |
| `unitOfWork.title` | Unit-of-work title |
| `unitOfWork.name` | Same value as `unitOfWork.title` |
| `unitOfWork.reference` | The unit of work's 8-character reference. A variable named `reference` wins (BRA633) |
| `unitOfWork.status` | `Open`, `InProgress`, `Complete`, `Cancelled` or `Failed`. A variable named `status` wins (BRA633) |
| `unitOfWork.date` | Created date, `yyyy-MM-dd` (UTC). A variable named `date` wins (BRA633) |
| `unitOfWork.entityName` | Name of the unit of work's entity, blank if not found. A variable named `entityName` wins (BRA633) |
| `unitOfWork.summary` | Markdown overview for evals (BRA633) — see below |
| `unitOfWork.retentionEnded` | `true` once the unit of work's retention has ended and its context and data are gone (BRA634); otherwise `false`. A variable with the same key wins |
| `unitOfWork.retainUntil` | Retain-until date, `yyyy-MM-dd` (UTC); blank for units created before retention, which never expire (BRA634). A variable with the same key wins |
| `unitOfWork.{variableKey}` | Value of a unit-of-work variable. Reserved fields (`resolved`, `title`, `name`, `summary`, `context`, `data`, `runs`, `combined`) win over a variable with the same key |

| Collection | Item fields (short form inside the loop) |
| --- | --- |
| `unitOfWork.context` | `date`, `time`, `code`, `title`, `source`, `body` |
| `unitOfWork.data` | `date`, `time`, `code`, `title`, `source`, `body` |
| `unitOfWork.runs` | `date`, `time`, `workflowCode`, `workflowTitle`, `runId`, `reference`, `code`, `status`, `grading` |

Notes:

- `date` is `yyyy-MM-dd`; `time` is `HH:mm` (from the record's timestamp, UTC).
- Context `body` is the narrative message; data `title` is the record type.
- `code` is the entry's 8-character reference — the value `get_uow_context`
  (`uow_context_reference`), `get_uow_data` (`uow_data_reference`) and
  `get_uow_run` (`run_reference`) take (BRA407). On a run, `code` and
  `reference` are the same value; `runId` is the run's GUID (for people, not
  for tools).
- `runs` lists every workflow run linked to the unit of work, including an
  eval running on it. `workflowCode` comes from the run's workflow; `grading`
  is the run's 0–100 grade, blank when ungraded.
- Retention (BRA634): once the unit of work's retention has ended, the
  `context` and `data` loops are empty (even before the retention sweep deletes
  the rows) and `unitOfWork.retentionEnded` is `true`. `runs`, the header
  fields and variables are unaffected. See BRA402 for when retention ends.

**`unitOfWork.summary`** (BRA633) is a ready-made markdown overview: the
title and reference, entity, status, created and completed dates, then
**Variables**, **Context** (date, code, title), **Data** (date, code, type)
and **Runs** (date, workflow code, run ID, code, status) tables. No bodies or
messages — read those with the BRA407 tools. Each table keeps the latest 100
rows and says how many earlier rows were left out. Times are UTC. Blank when
no unit of work is resolved. A **Retain until** line is shown when the unit of
work has a retain-until date; once retention has ended (BRA634) the Context and
Data sections say `The retention period has ended.` instead of a table.

Variables: the summary lists only variables known to be non-sensitive.
Unit-of-work variables have no sensitive flag yet (open decision on BRA633),
so for now the Variables section says they are not shown and lists none.
`unitOfWork.{variableKey}` still returns raw values, as before.

```markdown
{{unitOfWork.summary}}
```

renders like:

```markdown
# Unit of work: Triage Acme (uow00001)

- **Entity:** Acme
- **Status:** Complete
- **Date:** 2026-12-01 09:00
- **Completed:** 2026-12-01 10:00

All times are UTC. Codes are 8-character references: use get_uow_context, get_uow_data and get_uow_run for full detail.

## Variables

_Unit-of-work variables are not shown: they are not yet marked sensitive or non-sensitive, so none can be shown safely._

## Context

| Date | Code | Title |
|---|---|---|
| 2026-12-01 09:01 | ctx00001 | Kickoff |

## Data

| Date | Code | Title |
|---|---|---|
| 2026-12-01 09:02 | dat00001 | quote |

## Runs

| Date | Workflow code | Run ID | Code | Status |
|---|---|---|---|---|
| 2026-12-01 09:05 | WF-CHAT | 6f0c…-… | runchat1 | Completed |
```
- There is **no** `unitOfWork.combined` scope. Interleave by using
  both blocks when you need narrative and structured data together.

**Example — context log:**

```markdown
## Unit of work context
{{#unitOfWork.context}}
### {{date}} {{time}} — {{title}} ({{source}})
{{body}}

{{/unitOfWork.context}}
```

**Example — structured data log:**

```markdown
## Unit of work data
{{#unitOfWork.data}}
### {{date}} {{time}} — {{title}} ({{source}})
{{body}}

{{/unitOfWork.data}}
```

**Example — mixed (iteration + conditional):**

```markdown
{{#unitOfWork.context}}
- {{title}}{{#if body}}: {{body}}{{/if}}
{{/unitOfWork.context}}
```

**Example — runs with codes for `get_uow_run`:**

```markdown
{{#unitOfWork.runs}}
- {{date}} {{time}} {{workflowCode}} `{{code}}` {{status}}
{{/unitOfWork.runs}}
```

---

### 3.2a `run`

| | |
| --- | --- |
| **Type** | Scalar bag |
| **Sort** | N/A |
| **Requires** | A subject run. Without one the scope is empty |

| Field | Description |
| --- | --- |
| `run.reference` | Subject run's 8-character AI-facing reference for `set_run_grading` and `set_skill_grading` (BRA406) |
| `run.workflowName` | Subject workflow **title** (falls back to code; not the eval workflow) |
| `run.entityName` | Entity name the subject run executed against (nullable) |
| `run.unitOfWorkName` | Unit-of-work **title** the subject run executed against (nullable) |
| `run.telemetry` | The subject run as indented JSON. This is the `run` object inside the file from **Export telemetry** on the run page: full messages, full thinking, full tool results. It is not shortened. |

Notes:

- Used by `workflowrun:complete` eval workflows. The `run` scope is the
  subject run. It is **not** the eval run.
- When the subject run is missing, the `run` scope is empty (both tags blank).
- **`run.reference` is not the run id.** `id` inside `{{run.telemetry}}` is the
  run's UUID. Pass `{{run.reference}}` to `set_run_grading` and `set_skill_grading`.
- The export file also carries `exportedAt` and `brainInstance` around that
  `run` object. The eval receives the `run` object itself, with the same
  fields the file's `run` has, including each message's `content` and
  `thinking` in full.
- `GET /runs/{id}/telemetry` is a separate OpenTelemetry projection
  (**BRA403**). The eval does not use it.
- Authoring guide for manual / automatic run evals: **BRA207**. Grading tool:
  **BRA406**.

**Example — learning eval instructions:**

```markdown
## Subject run
Reference: {{run.reference}}
Workflow: {{run.workflowName}}
Entity: {{run.entityName}}
Unit of work: {{run.unitOfWorkName}}

## Run telemetry
{{run.telemetry}}
```

---

### 3.3 `skillBooks`

| | |
| --- | --- |
| **Type** | Three-level hierarchy (list at root) |
| **Sort** | Alphabetical by title at every level (books, categories, skills) |

| Level | Iteration | Fields (qualified form) |
| --- | --- | --- |
| Books | `{{#skillBooks}}...{{/skillBooks}}` | `skillBook.code`, `skillBook.title`, `skillBook.description` |
| Categories | `{{#skillBook.categories}}...{{/skillBook.categories}}` | `category.code`, `category.title`, `category.description`, `category.range` |
| Skills | `{{#category.skills}}...{{/category.skills}}` | `skill.code`, `skill.title` |

Notes:

- `category.code` and `category.range` both come from the category index
  (e.g. index `100` → code `100`, range `100-199`).

**Example — nested hierarchy:**

```markdown
# Available skills
{{#skillBooks}}
## {{skillBook.code}} — {{skillBook.title}}
{{skillBook.description}}

{{#skillBook.categories}}
### {{category.code}} {{category.title}} ({{category.range}})
{{category.description}}

{{#category.skills}}
- `{{skill.code}}`: {{skill.title}}
{{/category.skills}}

{{/skillBook.categories}}
{{/skillBooks}}
```

---

### 3.4 `now`

| | |
| --- | --- |
| **Type** | Scalar bag (always available) |
| **Sort** | N/A |
| **Requires** | Nothing — resolved at render time |

| Field | Format | Description |
| --- | --- | --- |
| `now.utcDate` | `yyyy-MM-dd` | Current UTC date |
| `now.utcTime` | `HH:mm` | Current UTC time |
| `now.utcDayOfWeek` | English name | Current UTC day of week (e.g. `Saturday`) |
| `now.localDate` | `yyyy-MM-dd` | Current local date |
| `now.localTime` | `HH:mm` | Current local time |
| `now.localDayOfWeek` | English name | Current local day of week |

Notes:

- **Local** uses the brain environment variable `TIMEZONE` (IANA id, e.g.
  `Pacific/Auckland`). When unset or unrecognised, local falls back to UTC.
- Values are filled in when the template is rendered: workflow Instructions,
  the workflow named by `system-prompt-code`, and tool `response-markdown` /
  `error-markdown`. The runtime does not add the current time to a model
  message on its own.

**Example:**

```markdown
## Clock
UTC: {{now.utcDayOfWeek}} {{now.utcDate}} {{now.utcTime}}
Local: {{now.localDayOfWeek}} {{now.localDate}} {{now.localTime}}
```

---

### 3.4a `user`

| | |
| --- | --- |
| **Type** | Scalar bag (always available) |
| **Sort** | N/A |
| **Requires** | Nothing — resolved at render time |

| Field | Description |
| --- | --- |
| `user.name` | Acting brain user name, then the caller member name. Blank when the run has neither |
| `user.timezone` | Brain `TIMEZONE` IANA id (e.g. `Pacific/Auckland`). `UTC` when unset or unrecognised |
| `user.country` | Organisation Country. When that is blank, the country for `user.timezone`. When that is unknown, `New Zealand` |
| `user.currency` | ISO currency code and symbol for `user.country` (e.g. `NZD $`, `USD $`) |

Notes:

- There is no organisation-level timezone column. `user.timezone` uses the same brain `TIMEZONE` variable as `{{now.local*}}`.
- Organisation Country is edited in Organisation Settings. Known values are stored as ISO 3166-1 alpha-2 codes and rendered as the country name. A blank value is treated as New Zealand.
- User variables on the brain user are not exposed.

**Example:**

```markdown
## User information
Name: {{user.name}}
Timezone: {{user.timezone}}
Country: {{user.country}}
Currency: {{user.currency}}
```

---

### 3.5 `result`

| | |
| --- | --- |
| **Type** | Open-ended object. Nested objects and arrays are walkable |
| **Sort** | Array order is the order in the JSON |
| **Source** | Caller-supplied tool/API response (e.g. tool `response-markdown`) |

| Field | Description |
| --- | --- |
| `result.{field}` | A field. Dots walk nested objects: `{{result.contact.name}}` |
| `result.items` / `result.count` | When a baked `query` returns an array: the elements, and how many there are |
| `result.value` | When a baked `query` returns a scalar (string, number, boolean, or null) |
| `result.error` | On `error-markdown` only: raw tool error text, unless the JSON body already has an `error` key |

Notes:

- A JSON object is a bag of its properties. Nested objects stay walkable, and
  arrays can be looped: `{{#result.items}}...{{/result.items}}`. Inside that
  loop, `{{result.field}}` is the current element. A scalar element is
  `{{result.value}}`. Nested loops work the same way.
- Printing a nested object or array on its own (`{{result.meta}}`) prints
  its JSON text.
- A missing field, an empty array, and a null are silent blanks.
- A baked `query` that returns an array is exposed as `result.items` and
  `result.count`, not as the array's own keys. A scalar result is
  `result.value`. This applies only when the baked query is the result that
  was rendered. A caller query (`query-mode`) returns JSON and does not run
  `response-markdown`.
- If the tool body is not valid JSON, the scope is `{ result: "<raw content>" }`
  — use `{{result.result}}` to print the whole body.
- On the **error-markdown** path, `{{result.error}}` is also synthesised from the
  raw tool content unless the JSON body already has an `error` key. Prefer
  `{{result.error}}` in `error-markdown`; `{{result.result}}` still works for
  non-JSON error bodies.
- Field names are unknown at parse time; consult the tool's response payload.
- Rendering happens before the 200,000 character cap. A rendered result
  over that cap is truncated with the usual suffix.

**Example — tool response-markdown:**

```yaml
response-markdown: |
  Status: {{result.status}}
  Id: {{result.id}}
error-markdown: |
  Failed: {{result.error}}
```

**Example — nested fields and a row loop:**

```yaml
response-markdown: |
  {{result.contact.name}}
  {{#result.items}}{{result.id}},{{result.name}}
  {{/result.items}}
```

A missing `{{result.note}}` prints nothing.

---

### 3.6 `input`

| | |
| --- | --- |
| **Type** | Open-ended flat key/value bag |
| **Sort** | N/A |
| **Source** | Merged from (1) Execution API `variables`, (2) workflow-tool / `run_workflow` parameters. See **BRA409**. |

| Field | Description |
| --- | --- |
| `input.{key}` | Value for that key from the merged bag |

The `input` scope is a **single flat bag**. Values come from two sources that
are merged at render time (tool / `run_workflow` parameters overlay API
variables when the same key appears in both):

| Source | How it is supplied | Stored on the run? |
| --- | --- | --- |
| Execution API `variables` | Optional string→string map on `POST …/run/sync` and `…/run/async` (BRA403) | Yes |
| Workflow-tool / `run_workflow` parameters | Resolved args when this workflow is invoked as a child | No (request only; overlays variables) |

Notes:

- **API variables** — pass `{ "variables": { "widget_reference": "WID-001" } }`
  on the run body. Use in Instructions as `{{input.widget_reference}}`, in
  workflow `input-tools` parameter mappings the same way (BRA217), and on
  a tool parameter as `input: widget_reference` to inject it hidden from the
  model (BRA214).
- **Workflow-tool params** — declare parameters on the **workflow tool** YAML
  (`parameters:` under the tool that has `workflow: code: …`). Each `name`
  becomes an `input` key. Exposed (model-supplied) params, hardcoded `value:`
  params, and `entity:`-bound params are included. `secret:` params are
  **never** forwarded into the child prompt.
- Field names are case-insensitive (`{{input.question}}` matches `question`).
- When neither source supplies data, the scope is empty (tags render blank).
- Nested `run_workflow` / workflow-tool runs inherit the parent's API
  variables automatically.
- Workflow-tool and `run_workflow` parameters are **not** copied into the child
  run's user message. Read them with `{{input.*}}` in Instructions. See **BRA214**.

**Example — Execution API variables:**

```http
POST /workflows/WF-INPUT-VARIABLES/run/sync
Content-Type: application/json

{
  "variables": {
    "topic": "Telos Brain",
    "seed_question": "What is Telos Brain in one sentence?"
  },
  "inputMessage": "Produce the briefing."
}
```

```markdown
# Instructions

Topic: {{input.topic}}
```

**Example — workflow-tool parameters:**

```yaml
name: ask_question
workflow:
  code: WF-ASK-QUESTION
parameters:
  - name: question
    description: The question to answer.
    type: string
    required: true
```

```markdown
# Instructions

Answer this question directly and concisely:

{{input.question}}
```

**Example — `input-tools` parameter mapping (uses the same scope):**

```yaml
input-tools:
  - variable: seed_answer
    tool: ask_question
    parameters:
      question: "{{input.seed_question}}"
```

---

### 3.6a `arguments`

| | |
| --- | --- |
| **Type** | Open-ended flat key/value bag |
| **Sort** | N/A |
| **Requires** | Rendering a tool `audit` title or body. Empty everywhere else, including Instructions and `response-markdown`. |

| Field | Description |
| --- | --- |
| `arguments.{key}` | One argument from the tool call about to be recorded. Keys are case-insensitive. |

The bag exists only while the audit title and body are rendered, which is
**before** the tool runs. `{{result.*}}` is therefore empty in that block.
Unresolved keys are blank. See **BRA218**.

```yaml
audit:
  title: Send invoice to {{arguments.customer}}
  body: |
    Amount: {{arguments.amount}}
```

---

### 3.7 `blueprint`

| | |
| --- | --- |
| **Type** | Scalar + enumerable `categories` and `entries` |
| **Sort** | `blueprint.categories` in category order; entries by title alphabetical within each category (same order in both lists) |
| **Resolution** | Automatic — authors do **not** pick the blueprint |

Template-scope resolution (only the run's entity counts; its unit of work does not):

1. Entity-scoped blueprint when the run has an entity (from the entity type)
2. Brain-scoped blueprint when the run has no entity
3. Empty (tags blank) if none match

| Path | Iteration | Fields |
| --- | --- | --- |
| `blueprint` | — | `blueprint.code`, `blueprint.name`, `blueprint.description` |
| `blueprint.categories` | `{{#blueprint.categories}}...{{/blueprint.categories}}` | `category.name`, `category.description`, `category.entries` |
| `category.entries` | `{{#category.entries}}...{{/category.entries}}` | `entry.title`, `entry.version`, `entry.category` |
| `blueprint.entries` | `{{#blueprint.entries}}...{{/blueprint.entries}}` | `entry.title`, `entry.version`, `entry.category` |

Notes:

- `blueprint.code` is the folder name (for example `company`, `crm`, `jobs`). `blueprint.name` is the title (for example Company, CRM, Job). Pass `blueprint.code` as the `blueprint` argument on the memory tools when a tier has more than one blueprint.
- `category.entries` and `blueprint.entries` share the **same entry field names**.
- `entry.category` is the parent category **name** (string), not a nested object.
- `entry.version` is the entry's centrality integer (default `1`).
- There is no `entry.code`; blueprint entries have no code.
- Empty categories still render (`category.name` / `category.description`); the
  `{{#category.entries}}` block simply produces no inner content.
- Prefer qualified prefixes inside loops (`{{entry.title}}`, `{{category.name}}`)
  so nested frames do not collide.

**Example — `blueprint.categories` with nested `category.entries`:**

```markdown
# Memory: {{blueprint.name}}
{{blueprint.description}}

{{#blueprint.categories}}
### {{category.name}}
{{category.description}}

{{#category.entries}}
- {{entry.title}} (v{{entry.version}}) — {{entry.category}}
{{/category.entries}}

{{/blueprint.categories}}
```

**Example — flat `blueprint.entries`:**

```markdown
# All entries
{{#blueprint.entries}}
- [{{entry.category}}] {{entry.title}} (v{{entry.version}})
{{/blueprint.entries}}
```

---

### 3.7a `blueprints`

| | |
| --- | --- |
| **Type** | Enumerable list at root |
| **Sort** | Blueprint code ascending; categories and entries use the same order as `blueprint` |
| **Resolution** | Same tier as the singular `blueprint` scope (only the run's entity counts; its unit of work does not). Every active blueprint at that tier is included. The singular `blueprint` scope remains the first of this list. |

| Path | Iteration | Fields |
| --- | --- | --- |
| `blueprints` | `{{#blueprints}}...{{/blueprints}}` | `blueprint.code`, `blueprint.name`, `blueprint.description`, `blueprint.categories`, `blueprint.entries` |
| `blueprint.categories` | `{{#blueprint.categories}}...{{/blueprint.categories}}` | `category.name`, `category.description`, `category.entries` |
| `category.entries` / `blueprint.entries` | same as §3.7 | `entry.title`, `entry.version`, `entry.category` |

Inside the loop the current item is bound as `blueprint`, so the category and entry tags match the singular scope. Use this when a brain has more than one blueprint at the resolved tier.

**Example — every blueprint, with its name and categories:**

```markdown
{{#blueprints}}
# {{blueprint.name}} (`{{blueprint.code}}`)
{{blueprint.description}}

{{#blueprint.categories}}
### {{category.name}}
{{category.description}}
{{/blueprint.categories}}

{{/blueprints}}
```

---

### 3.8 `inboxEntry`

| | |
| --- | --- |
| **Type** | Scalar bag |
| **Sort** | N/A |
| **Requires** | A run started from an inbox entry (set automatically for inbox-triggered workflows); otherwise the scope is empty |

| Field | Description |
| --- | --- |
| `inboxEntry.reference` | Short 8-character AI-facing identifier (`[a-z0-9]{8}`) |
| `inboxEntry.date` | Source-event timestamp (`yyyy-MM-dd HH:mm:ss UTC`) |
| `inboxEntry.source` | Free-text producing-system identifier (nullable) |
| `inboxEntry.title` | Entry title |
| `inboxEntry.body` | Full signal content (markdown), prepended with Workflow name, Entity name, Unit of work name, Weight, and Cluster so workflows that only inject the body still see those fields |
| `inboxEntry.status` | Lifecycle status (`PENDING`, `PROCESSED`, `COMPLETED`) |
| `inboxEntry.routingType` | Routing classification (nullable until triaged) |
| `inboxEntry.workflowName` | Source-context workflow being graded (nullable) |
| `inboxEntry.entityName` | Source-context entity name (nullable) |
| `inboxEntry.unitOfWorkName` | Source-context unit of work (nullable) |
| `inboxEntry.weight` | Ranking weight (integer; default 1) |
| `inboxEntry.clusterReference` | 8-character reference of the cluster entry this signal belongs to (nullable; never a UUID) |

Notes:

- Populated when a `TRIGGERED` workflow runs from an inbox task (auto-run,
  `update_inbox_task` approval, or Execution API approve). Non-inbox
  runs leave this scope blank.
- **Do not** expect the entry body in the workflow input message. The task
  action / input is **instructions-only**; entry content must be pulled in via
  these tags (see `WF-INBOX-ENTRY-CONTEXT`).

**Example:**

```markdown
# Inbox signal: {{inboxEntry.title}} ({{inboxEntry.reference}})

**Date:** {{inboxEntry.date}}
**Source:** {{inboxEntry.source}}
**Status:** {{inboxEntry.status}}
**Routing:** {{inboxEntry.routingType}}
**Workflow:** {{inboxEntry.workflowName}}
**Entity:** {{inboxEntry.entityName}}
**Unit of work:** {{inboxEntry.unitOfWorkName}}
**Weight:** {{inboxEntry.weight}}
**Cluster:** {{inboxEntry.clusterReference}}

## Body

{{inboxEntry.body}}
```

---

### 3.9 `inboxTasks`

| | |
| --- | --- |
| **Type** | Enumerable list at root |
| **Sort** | Creation order (oldest first) |
| **Requires** | A run started from an inbox entry; otherwise the scope is empty |

| Iteration | Item fields (short form inside the loop) |
| --- | --- |
| `{{#inboxTasks}}...{{/inboxTasks}}` | `reference`, `action`, `response`, `status`, `workflowCode`, `expertOpinion` |

Notes:

- Lists **all** tasks for the entry that triggered the run (not only the current
  task). Prefer `{{task.*}}` (below) when you need the triggering task alone.
- `workflowCode` is the linked workflow's code, or blank when the task has no
  workflow (informational task).
- `action` is the task's instructions-only field (routing intent), not entry
  markdown.
- `response` is the final assistant reply from the linked workflow run, or blank
  until the task has executed.
- `expertOpinion` is human review notes, or blank when null.

**Example:**

```markdown
## Tasks on this entry
{{#inboxTasks}}
- `{{reference}}` — {{status}}{{#if workflowCode}} → {{workflowCode}}{{/if}}
  {{#if action}}Instructions: {{action}}{{/if}}
  {{#if response}}Response: {{response}}{{/if}}
  {{#if expertOpinion}}Expert opinion: {{expertOpinion}}{{/if}}
{{/inboxTasks}}
```

---

### 3.10 `task`

| | |
| --- | --- |
| **Type** | Scalar bag |
| **Sort** | N/A |
| **Requires** | A run started from an inbox task (set automatically); otherwise the scope is empty |

| Field | Description |
| --- | --- |
| `task.reference` | Short 8-character AI-facing identifier (`[a-z0-9]{8}`) |
| `task.action` | Instructions-only field (routing intent), not entry markdown |
| `task.response` | Final assistant reply from the linked run, or blank until executed |
| `task.status` | Lifecycle status (`PENDING`, `AWAITING_APPROVAL`, `RUNNING`, `COMPLETED`, `FAILED`, `CANCELLED`) |
| `task.workflowCode` | Linked workflow code, or blank when the task has no workflow |
| `task.expertOpinion` | Human expert review notes, or blank when null |

Notes:

- Populated for the **triggering** inbox task only (auto-run,
  `update_inbox_task` approval, or Execution API approve). Sibling tasks remain
  available via `{{#inboxTasks}}`.
- Field names match the short-form item fields inside `{{#inboxTasks}}`, but are
  qualified with the `task.` prefix because this is a scalar bag, not a loop.
- Non-inbox runs leave this scope blank.

**Example:**

```markdown
## Current task

**Reference:** `{{task.reference}}`
**Status:** {{task.status}}
{{#if task.workflowCode}}**Workflow:** `{{task.workflowCode}}`{{/if}}
{{#if task.action}}**Instructions:** {{task.action}}{{/if}}

{{#if task.expertOpinion}}
### Expert Opinion

{{task.expertOpinion}}
{{/if}}
```

---

## 4. Contracts authors must know

1. **Silent blank** — unknown scopes, missing fields, null run ids, and typos all
   render as empty string. Do not expect an error signal for bad tags.
2. **Lazy load** — only scopes referenced in the content are fetched. Content with
   no `{{` tags passes through unchanged.
3. **Determinism** — respect the documented sort orders; do not assume another
   order when writing prompts that list collections.
4. **YAML block scalars** — for tool `response-markdown` / `error-markdown`, use
   `|` block literals so markdown stays YAML-safe.
5. **Where tags run**
   - Workflow Instructions (system prompt and invoking Instructions)
   - Tool `response-markdown` / `error-markdown` after a tool result

---

## 5. Quick reference

| Scope | Iteration | Scalar / item fields |
| --- | --- | --- |
| `entity` | — | `name`, `{variableKey}` |
| `unitOfWork` | `.context`, `.data`, `.runs` | `resolved`, `title`, `name`, `reference`, `status`, `date`, `entityName`, `summary`, `{variableKey}`; context/data items `date`, `time`, `code`, `title`, `source`, `body`; run items `date`, `time`, `workflowCode`, `workflowTitle`, `runId`, `reference`, `code`, `status`, `grading` |
| `run` | — | `reference` (AI-facing run code for `set_run_grading` and `set_skill_grading`), `telemetry` (full subject run as JSON, same as Export telemetry) |
| `skillBooks` | root → `.categories` → `.skills` | `skillBook.*`, `category.*`, `skill.*` |
| `now` | — | `utcDate`, `utcTime`, `utcDayOfWeek`, `localDate`, `localTime`, `localDayOfWeek` |
| `user` | — | `name`, `timezone`, `country`, `currency` |
| `result` | `.items`, and any array field | `{field}` (dots walk objects); `items`/`count` for a baked-query array; `value` for a baked-query scalar |
| `input` | — | `{key}` (flat; Execution API `variables` + workflow-tool / `run_workflow` params) |
| `blueprint` | `.categories` → `.entries`; `.entries` | `blueprint.code/name/description`; `category.name/description`; `entry.title/version/category` |
| `blueprints` | root → `.categories` → `.entries`; `.entries` | `blueprint.code/name/description`; `category.name/description`; `entry.title/version/category` |
| `inboxEntry` | — | `reference`, `date`, `source`, `title`, `body`, `status`, `routingType` |
| `inboxTasks` | root | `reference`, `action`, `response`, `status`, `workflowCode`, `expertOpinion` |
| `task` | — | `reference`, `action`, `response`, `status`, `workflowCode`, `expertOpinion` |

| Tag | Syntax |
| --- | --- |
| Scalar | `{{scope.field}}` |
| Iteration | `{{#path}}...{{/path}}` |
| Conditional | `{{#if expr}}...{{/if}}` with `==`, `!=`, or truthiness |

---

## 6. Related examples

Reference workflows in `workflows/`:

| Workflow | Code | Demonstrates |
| --- | --- | --- |
| Skill Update | `WF-SKILL-UPDATE` | Nested `{{#skillBooks}}` → `{{#skillBook.categories}}` → `{{#category.skills}}`, plus find / load / create / update via schema tools |
| Unit of Work Context | `WF-UNIT-OF-WORK-CONTEXT` | Dual-block `{{#unitOfWork.context}}` and `{{#unitOfWork.data}}` with short-form fields; optional `{{entity.name}}` |
| Learning Eval (unit of work) | `WF-EVAL` (salesmate, type `UOWEVAL`) | `{{unitOfWork.summary}}` first, then `get_uow_context` / `get_uow_data` / `get_uow_run` by code; `set_unit_of_work_grading` and `create_inbox_entry` (BRA207 / BRA407) |
| Learning Eval (Run) | `WF-EVAL-RUN` | `{{run.reference}}` + `{{run.telemetry}}`; `set_run_grading`, `get_skill_success_criteria`, `set_skill_grading`, and `create_inbox_entry` (BRA207 / BRA406 / BRA411) |
| Inbox Entry Context | `WF-INBOX-ENTRY-CONTEXT` | `{{inboxEntry.*}}` / `{{task.*}}` scalars and `{{#inboxTasks}}` iteration for TRIGGERED inbox workflows; instructions-only input |
| Ask Question | `WF-ASK-QUESTION` | `{{input.question}}` from the `ask_question` workflow-tool parameters |
| Input Variables Demo | `WF-INPUT-VARIABLES` | Execution API `variables` → `{{input.*}}` plus `input-tools` pre-calling `ask_question` (BRA409) |

Also see tool `response-markdown` / `error-markdown` on declared tools (e.g.
salesmate `record_telemetry`) for the `result` scope. Full variables /
`input-tools` guide: **BRA409**.
