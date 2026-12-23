---
name: Skill Discovery System Tools
code: BRA411
version: 8
description: The in-brain system tools for discovering and loading skills —
  list_skills, find_available_skills, get_skill and
  get_skill_success_criteria. list_skills returns a full list of skills, or a
  list of skill books and categories; find_available_skills ranks by semantic
  relevance; get_skill loads full instructions (and may promote tools);
  get_skill_success_criteria returns what good looks like, for eval grading,
  without loading the skill.
tools:
  - list_skills
  - find_available_skills
  - get_skill
  - get_skill_success_criteria
---

# Skill Discovery System Tools

Agents discover procedures by loading skills. These system tools cover
**catalogue**, **semantic search**, **detail**, and **success criteria**
without outbound HTTP. Success criteria are for eval grading (BRA406). A
workflow that is doing the work loads the instructions with `get_skill`.

These are ordinary `system` tools (BRA214). Declarations live under
`tools/system-tools/` in the brain schema. This skill lists them in frontmatter
`tools:` so a workflow that keeps them under `available-tools` can promote them
via `get_skill` (same pattern as BRA405 / BRA408).

**Scope:** always the current Brain, supplied by the platform. Never pass a
brain id.

---

## The tools

| Tool | Purpose | Key parameters | Returns |
|---|---|---|---|
| **`list_skills`** | Full skill list, or skill books and categories | optional `skillbook_code`; `list` (`skills` default, or `skillbooks`) | CSV of skills, or markdown of skill books and categories |
| **`find_available_skills`** | Semantic top matches | `query`; optional `skillbooks` | Markdown in `<available_skills>` |
| **`get_skill`** | Full skill body (+ tool promotion) | `code` | Markdown skill content |
| **`get_skill_success_criteria`** | What good looks like, for eval grading | `code` | JSON `code`, `name`, `description`, `success_criteria` |

Intended flow:

1. Prefer **`list_skills`** when you need a full list of skills, or a list of
   skill books and categories. Omit `skillbook_code` when you do not yet know
   which books exist.
2. Prefer **`find_available_skills`** when you have a natural-language need and
   want the most relevant handful.
3. Call **`get_skill`** with a skill code to load full instructions before
   following them.

---

## `list_skills`

| | |
| --- | --- |
| **Purpose** | Return a full list of skills, or a list of skill books and categories |
| **Parameters** | `list` optional (`skills` default, or `skillbooks`); `skillbook_code` optional — e.g. `BRA`, `ENG` |
| **YAML** | `tools/system-tools/list-skills.yml` |

### Returns

When `list` is `skills` (the default) and `skillbook_code` is supplied, CSV
with header row:

```
code,name,description
BRA101,Telos Brain Core Concepts,Foundational theory of Telos Brain…
BRA201,Brain Schema,Designing and structuring brain schemas…
```

When `skillbook_code` is omitted, the same skill list covers every skill book
and adds a `skillbook_code` column:

```
skillbook_code,code,name,description
BRA,BRA101,Telos Brain Core Concepts,Foundational theory of Telos Brain…
ENG,ENG101,Engineering Practice,How engineering work is delivered…
```

| Column | Source |
| --- | --- |
| `skillbook_code` | The skill book code (all-books listing only) |
| `code` | The skill code |
| `name` | The skill title |
| `description` | The skill description (empty string when unset) |

When `list` is `skillbooks`, nested markdown lists each skill book's code,
title and description, then each category's code, range and description.
`skillbook_code` is ignored in this mode.

Only **active** skills are returned, ordered by `code`.
Embeddings are **not** required — skills without vectors still appear.

### Errors (plain English)

- `list` is not `skills` or `skillbooks`
- SkillBook not found in this Brain
- Invalid JSON arguments

### When to use

- Discover which skill books and categories exist (`list=skillbooks`)
- Enumerate every skill, or one book, before creating a new skill (`create_skill` / BRA203)
- Confirm a code exists without loading full content
- Browse a small/medium book end-to-end

Do **not** use `list_skills` as a substitute for semantic search on large books
when you only need a few relevant skills — use `find_available_skills`.

---

## `find_available_skills`

| | |
| --- | --- |
| **Purpose** | Rank skills by cosine similarity to a query |
| **Parameters** | `query` (required); `skillbooks` optional comma-separated book codes |
| **YAML** | `tools/system-tools/find-available-skills.yml` |

Returns up to **10** matches as markdown sections inside `<available_skills>`.
Skills without an embedding (or when embeddings are unconfigured) are skipped /
unavailable — then prefer `list_skills`.

---

## `get_skill`

| | |
| --- | --- |
| **Purpose** | Load one skill's full markdown instructions by code |
| **Parameters** | `code` (required) — e.g. `BRA411` |
| **YAML** | `tools/system-tools/get-skill.yml` |

May promote tools listed in the skill's frontmatter `tools:` into the run when
those tools are in the workflow's `available-tools` pool (BRA215).

---

## `get_skill_success_criteria`

| | |
| --- | --- |
| **Purpose** | Return what good looks like for one skill, so an eval can grade how it was used |
| **Parameters** | `code` (required) — a code the graded run loaded, e.g. `EP101` |
| **YAML** | `tools/system-tools/get-skill-success-criteria.yml` |

### Returns

One JSON object:

```json
{"code":"EP101","name":"Database Migrations","description":"How to author safe, reversible database migrations.","success_criteria":"The migration runs twice without error and can be rolled back."}
```

`description` and `success_criteria` are empty strings when the skill has none.
The field is free text from the skill file (**BRA215**).

### Behaviour

- It returns the criteria only. It does not load the skill, so it does not count as a use and does not promote tools. An eval uses this tool rather than `get_skill`.
- An unknown or deleted code is an error. Copy codes from the subject run's `get_skill` calls.
- Brain scoping is automatic; never pass a brain id.

After this call, grade the skill with `set_skill_grading` (BRA406). When
`success_criteria` is empty, the eval starts from `description`. The canonical
rubric is `WF-EVAL-RUN`.

---

## Wiring them into a workflow

1. Include the `tools/system-tools/` group in `brain-compose.yml`.
2. Either inject under workflow `tools:`, or list under `available-tools:` and
   load this skill (`BRA411`) via `get_skill` to promote them.

---

## Safety and scope

- **Brain-scoped.** Never pass Brain id or SkillBook id — only optional
  `skillbook_code`, `list`, or skill `code` strings.
- **Active skills only.** Deleted skills and books are excluded.
- **Progressive disclosure.** List/search first; `get_skill` for full body.

---

## See also

- **BRA214** — system tools
- **BRA215** — skill file format, including `success_criteria`
- **BRA203** — `create_skill` (optional `success_criteria`) and schema system tools
- **BRA406** — `set_skill_grading`, which consumes this tool's result
- **BRA207** — learning-eval workflows that grade each loaded skill
- **BRA208** — designing skill books and category ranges
- **BRA103** — what is a skill book
