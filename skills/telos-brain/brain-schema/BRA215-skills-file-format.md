---
name: Skills File Format
code: BRA215
version: 9
description: How to author skillbook.yml and skill markdown files — categories,
  skill codes, frontmatter, skill-declared tools, optional success_criteria,
  snapshot-only usage_30_days and grading_30_days, and optional Skill Book
  sync (sync-mode, api-key-env). Load this when creating or editing a skill
  file. For category design and ranges see BRA208.
---

# Skills File Format

Skills live in **skillbooks**. A skillbook manifest declares categories; each
category lists skill markdown files. Each skill's own metadata lives in its
markdown frontmatter. Overview and versioning: **BRA201**. How to design
categories and ranges: **BRA208**. What a skill book is: **BRA103**. Workflow
`available-tools` promotion: **BRA217**.

## 1. Skillbook manifest (`skills/<book>/skillbook.yml`)

```yaml
name: Engineering Practices            # REQUIRED (uploaded as the book title)
code: ENG                              # REQUIRED (unique skillbook code)
prefix: EP                             # REQUIRED (skill code prefix, e.g. EP101)
version: 1.0                           # optional (see **BRA201** versioning)
description: Core engineering standards and reusable technical practices.  # optional
categories:
  - name: Backend                      # REQUIRED
    description: Server-side design, data access and API practices.  # optional
    index: 100                         # optional ordering; defaults to array position
    skills:
      - backend/EP101-database-migrations.md   # paths relative to this manifest
      - backend/EP102-api-versioning.md
  - name: Frontend
    description: Client-side architecture and UI patterns.
    index: 200
    skills:
      - frontend/EP201-component-design.md
```

### Skill Book sync (optional)

A book can stay in step with [Skill Book](https://app.skill-book.ai/). Put the
settings on the skillbook manifest, not on individual skills. Both keys are
optional.

```yaml
sync-mode: two-way                 # off | inbound | outbound | two-way
api-key-env: SKILLBOOK_API_KEY     # name of a brain environment variable (BRA202)
```

| `sync-mode` | What deploy stores |
| --- | --- |
| omitted | Leave the stored mode unchanged. An admin setting survives a deploy that does not mention the key. |
| `off` | Do not send or receive changes. This is the default, and the only way to turn sync off from YAML. |
| `inbound` | Skill Book can update this brain. Full sync copies Skill Book onto the brain. |
| `outbound` | Accepted skill creates and content updates in this brain are pushed to Skill Book. Full sync copies the brain onto Skill Book. |
| `two-way` | Both directions. Full sync asks which way to copy. An inbound apply does not push the same change straight back. |

Rules:

- An unknown `sync-mode` is rejected at deploy. Use `off`, `inbound`, `outbound`, or `two-way`.
- `api-key-env` is the **name** of a brain environment variable, not the key. Put the key in `.env` (for example `SKILLBOOK_API_KEY=…`). The value is encrypted on the brain (**BRA202**). Never write the key, a webhook token, or a webhook URL in `skillbook.yml`.
- A blank `api-key-env:` clears the stored name. Omitting the key leaves the stored name unchanged.
- Extract writes `sync-mode` only when it is not `off`, so a book that does not sync is not rewritten. It writes `api-key-env` when a name is stored.
- Sync copies skill title and instructions. It does not copy version numbers between the brain and Skill Book. Category `index` must be a Skill Book range (100, 200, 300, …) when the brain is pushed to Skill Book.
- Day-to-day sync creates and updates skills. A deleted webhook removes that skill from the brain. A category move on Skill Book assigns a new code; the brain rekeys from the previous code and does not copy Skill Book's version. Full sync, from the admin skill book screen, makes the target categories and skills match the source and removes extras. A one-way book can only be full-synced in that direction. Pushing a skill into a different category lets Skill Book assign the new code, and the brain adopts it.
- Clone copies the mode and the env-var name, and issues a new webhook token. Update-from does not copy sync settings onto the destination.

## 2. Skill file (markdown + frontmatter)

```markdown
---
name: Database Migrations              # REQUIRED (skill title)
code: EP101                            # REQUIRED (unique skill code; conventionally <prefix><n>)
description: How to author safe, reversible database migrations.  # optional
version: 1.0.0                         # optional (see **BRA201** versioning)

# Optional: tool names this skill needs when loaded via get_skill (see below).
# Values are tool `name`s from the Tools table (same identifiers workflows use).
tools:
  - list_schema_files
  - get_schema_file
  - update_schema_file
  - create_skill
  - create_schema_file

# Optional: what good looks like when this skill is used (BRA618).
success_criteria: The migration runs twice without error and can be rolled back.
---

# Instructions

1. Keep every migration idempotent and forward-only where possible.
2. …
```

Rules:

- The markdown **body must not be empty** — the body is the skill content.
- `name` and `code` are required in frontmatter.
- Skill `code`s are what workflows reference in `injected-skills` /
  `available-skills`.
- `tools` is optional. Omit it entirely when the skill does not require tools.
  When present, list tool **names** (not paths). Deploy stores them with the
  skill; extract writes the list back (or omits the key when empty).
- `success_criteria` is optional free text describing what good looks like
  when the skill is used. Several lines are fine. Deploy stores it with the
  skill and extract writes it back (or omits the key when empty). `create_skill`
  takes the same text as an optional parameter (**BRA203**). The admin skill
  edit form writes the same field. Clone and update-from-template copy it.
  An eval reads this field with `get_skill_success_criteria` (**BRA411**) and
  records a grade with `set_skill_grading` (**BRA406**). Skill Book sync leaves it untouched: an
  inbound update keeps the value already stored on the brain.
- `usage_30_days` and `grading_30_days` are **output only**. `brain snapshot`
  writes them. `get_schema_file` leaves them off. Deploy ignores both keys, so
  a snapshot can be deployed again without storing the numbers.
  - `usage_30_days` is how many times the skill was loaded in the last 30 days.
    Snapshot always writes it, including `0`.
  - `grading_30_days` is the average grade of those loads, as a whole number.
    Snapshot omits it when none of them were graded. Ungraded loads stay in
    the count and stay out of the average.
  The skill page shows the same usage and grading (**BRA406**).

## 3. Skill-declared tools and mid-run promotion

Skills may declare the tools they need. That declaration does **not** grant the
workflow those tools by itself — the workflow still owns the permission
envelope. Promotion only happens when all of the following are true:

1. The skill lists the tool under frontmatter `tools:`.
2. The workflow lists that same tool under `available-tools:` (not only under
   `tools:` — see **BRA217**).
3. During a run, the agent calls `get_skill` for that skill.

Matching names are then **promoted** for the remainder of that run only. They
appear in the model's tool list on subsequent turns of the same run. They are
never written back to the workflow definition, and they do not affect other runs.

| Outcome | Behaviour |
| ------- | --------- |
| Tool in skill `tools:` **and** workflow `available-tools:` | Promoted for this run |
| Tool in skill `tools:` but **not** in the workflow available pool | Silently skipped (workflow curation wins) |
| Tool the caller may not use (`roles:` on the tool, **BRA214**) | Silently skipped, the same as not being in the pool. Omit `roles` and every caller can use it |
| Tool already in workflow `tools:` (injected) | Already declared; promotion is a no-op / deduped |
| System tools | Not part of skill promotion. A declared system tool is offered when the caller may use it (**BRA214**) |

Discovering available tools at runtime uses `find_available_tools` (semantic
search over the workflow's `available-tools` pool). That result is names and
descriptions only. Call `activate_tools` with the names you intend to use
(**BRA415**); they are promoted for this run, the same way a skill's `tools:`
list is. `get_skill` promotion works as described above. See the live example in
`WF-SKILL-UPDATE` + skill `BRA203`.

---
