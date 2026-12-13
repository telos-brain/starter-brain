---
name: Run Grading System Tool
code: BRA406
version: 10
description: The set_run_grading and set_skill_grading system tools — how
  eval workflows persist a 0–100 quality score on a run (and optionally link
  an inbox entry) and a separate 0–100 score for each skill that run loaded.
  Run grades drive the traffic-light tag and grading chart. Skill grades drive
  the skill usage chart and the snapshot fields usage_30_days and
  grading_30_days. Identity is by 8-character run reference from
  {{run.reference}}.
tools:
  - set_run_grading
  - set_skill_grading
---

# Run Grading System Tool

Eval workflows decide the scores; these tools **only store** them. After the
model applies its rubric, call `set_run_grading` once per subject run, then
`set_skill_grading` once per skill that run loaded. Operators see the run grade
on the run list / detail pages and on the workflow Grading tab. Skill grades
feed the skill detail chart and the snapshot fields on the skill file (BRA215).

Both are ordinary `system` tools (BRA214). Declarations live under
`tools/inbox/set-run-grading.yml` and `tools/inbox/set-skill-grading.yml`. This
skill lists them in frontmatter `tools:` so a workflow that keeps them under
`available-tools` can promote them via `get_skill`.

For authoring the surrounding eval workflow, see **BRA207**. For creating the
linked inbox finding, see **BRA405** (`create_inbox_entry`).

---

## `set_run_grading`

| | |
| --- | --- |
| **Purpose** | Persist a 0–100 quality score on the subject run, optionally linking an inbox entry |
| **When** | After the eval has scored the subject run (usually once, near the end) |
| **YAML** | `tools/inbox/set-run-grading.yml` |

### Parameters

| Parameter | Required | Notes |
| --- | --- | --- |
| `run_reference` | Yes | Subject run's **8-character reference** (`[a-z0-9]{8}`). In a `workflowrun:complete` eval, pass the literal value from **`{{run.reference}}`**. Do **not** use a shortened id from `{{run.telemetry}}` (`runId`) — that is not the AI-facing reference. |
| `grading` | Yes | Integer **0–100** inclusive (string or number JSON both accepted). |
| `inbox_entry_reference` | No | Reference of an inbox entry that explains the grade (typically the primary learning just created). If supplied but not found, the tool errors and **writes nothing**. |

### Behaviour

- Sets the run's grading and optionally links an inbox entry.
- Brain scoping is automatic; never pass a brain id or UUID.
- Re-calling overwrites the previous grade / linked entry for that run.
- The tool does **not** invent a rubric — scoring lives in the eval instructions.

### Returns

A short confirmation, e.g. `Grading set to 85 on run 'rungrade'. Inbox entry 'abcd1234' associated.`

---

## `set_skill_grading`

| | |
| --- | --- |
| **Purpose** | Persist a 0–100 grade for how well one skill was used in the subject run |
| **When** | Once per distinct skill the subject run loaded — with `get_skill`, or inlined from the workflow's `injected-skills` — after `get_skill_success_criteria` (BRA411) |
| **YAML** | `tools/inbox/set-skill-grading.yml` |

### Parameters

| Parameter | Required | Notes |
| --- | --- | --- |
| `run_reference` | Yes | The same 8-character reference passed to `set_run_grading` (`{{run.reference}}`). |
| `skill_code` | Yes | A code that run loaded. Copy it from a `get_skill` call or from an inlined `<skill:CODE - Title>` block in the telemetry. |
| `grading` | Yes | Integer **0–100** inclusive. |

### Behaviour

- Call it once per skill. That grade covers every time the run loaded that skill.
- Calling again for the same run and skill overwrites that grade.
- A code the run never loaded is an error and writes nothing. Grade only skills that appear as `get_skill` or as an inlined `<skill:CODE - Title>` block. When the run loaded none, skip this tool.
- The run's own grade is unchanged.
- Brain scoping is automatic; never pass a brain id.

### Returns

A short confirmation, e.g. `Grading set to 80 for skill 'EP101' on run 'rungrade' (2 uses).`

Snapshot skill files carry the last 30 days as `usage_30_days` and, when any of those loads were graded, `grading_30_days` (**BRA215**). The skill page shows how often the skill is used and how those uses were graded.

## Recommended eval call order

1. Read `{{run.telemetry}}` and apply the rubric (BRA207 §5).
2. Optionally create learnings with `create_inbox_entry` (BRA405). For a
   finding that only explains the grade (no inbox trigger workflows), prefer
   `status: PROCESSED`. A skill that is missing, contradictory, or too long
   for the job can also be a `SKILL_UPDATE` learning.
3. Call `set_run_grading` once with:
   - `run_reference`: `{{run.reference}}` (paste the rendered value into the
     tool call — template tags are resolved in Instructions, not inside tool
     argument JSON unless your harness substitutes them)
   - `grading`: the integer score
   - `inbox_entry_reference`: the reference returned by `create_inbox_entry`
     when you want the grade tag to open that finding
4. For each distinct skill code the run loaded (`get_skill` calls and inlined `<skill:CODE - Title>` blocks):
   - Call `get_skill_success_criteria` with that `code` (BRA411).
   - Grade 0–100 from its `success_criteria`, or from its `description` when
     the criteria are empty, on helpfulness, gaps, and quality and length
     (the rubric is in `WF-EVAL-RUN`).
   - Call `set_skill_grading` once with `run_reference`, `skill_code`, and
     `grading`. One call covers every load of that skill in the run.

Canonical workflow: **`WF-EVAL-RUN`** (`workflows/WF-EVAL-RUN.md`).

---

## What operators see

| Surface | Behaviour |
| --- | --- |
| Run list / detail | Traffic-light grade when a score is set (green ≥ 80, orange 50–79, red &lt; 50). Click opens the linked inbox entry when one was supplied. |
| Workflow detail → Grading tab | Daily average of graded runs as a time-series chart. |
| Skill detail | Success criteria, when set, and a chart of how often the skill is used and how it was graded. |

Ungraded runs show no tag and do not appear in the chart.

---

## Related skills

| Resource | Role |
| --- | --- |
| **BRA207** | Authoring learning-eval workflows that grade the run and each loaded skill |
| **BRA411** | `get_skill_success_criteria` — the criteria `set_skill_grading` is scored against |
| **BRA215** | `success_criteria` on the skill file; snapshot `usage_30_days` / `grading_30_days` |
| **BRA204** | `{{run.reference}}` / `{{run.telemetry}}` template tags |
| **BRA405** | `create_inbox_entry` and other inbox system tools |
| **BRA403** | Run OTEL shape; `POST /runs/{runId}/eval` returns the run grade and per-skill grades |
