---
name: Journals
code: BRA418
version: 2
description: When to write a journal instead of a blueprint, how journal scope
  works, and how the journal system tools behave. Nothing here is specific to
  one brain template.
tools:
  - write_journal_entry
  - list_journal_entries
  - get_journal_entry
  - search_journal_entries
  - list_journals
---

# Journals

A journal is a chronological log. A blueprint is distilled knowledge. Use a
blueprint when a fact should stay current and be found by title. Use a journal
when the point is that something happened, in order, and must not be overwritten.

Blueprints require unique titles and replace an entry in place. Entity and
unit-of-work blueprints are shared by every instance of that type. A journal
entry is append-only. The platform stamps the time, the author and the
reference. The writer does not name the scope.

The one exception to append-only is an organisation admin on the Memory page,
who can permanently delete a journal entry (**BRA682**). The row and its
embedding are removed for good and cannot be restored. The reference is never
reused, because the journal's counter does not go back. No journal system tool
can delete an entry.

## Definition

Each journal is one YAML file. `brain-compose.yml` lists it under `journals:`
by any path. The code is a field in the file, not the file name. See **BRA213**.

```yaml
code: run-log
name: Run log
description: Chronological notes written during workflow runs
scope: unitofwork
prefix: ABC
```

`scope` is `brain`, `user`, `entity` or `unitofwork`. `prefix` is the stem of
entry references (`ABC001`). Deploy, snapshot, checkpoint and clone copy the
definition only. Entries stay on the brain that wrote them.

## Scope

Pass `journal` only when `list_journals` shows more than one. Pass `title` and
`body` to write. Do not pass a user, entity or unit of work id.

A write always stores the ids the run already has. A missing id is stored as
empty and the write still succeeds.

Reads follow the journal's scope:

| Scope | What you see |
|---|---|
| `brain` | Notes on this journal for this brain |
| `user` | Notes for the acting brain user |
| `entity` | Notes for the current entity |
| `unitofwork` | Notes for the current unit of work |

If that subject is missing, list and search come back empty and get says the
reference was not found. A reference from another user, entity or unit of work
is not found either.

## Tools

Declarations live under `tools/journals/`. Add them to a workflow's
`available-tools` and load this skill so `get_skill` promotes them.

| Tool | You pass | You get back |
|---|---|---|
| `write_journal_entry` | `title`, `body`; `journal` when there are several | The new reference, such as `ABC001` |
| `list_journal_entries` | optional `from`, `to`, `include_details`, `journal` | Date order. Without details: reference, date, title, author |
| `get_journal_entry` | `reference`; `journal` when there are several | Markdown. The heading is the title |
| `search_journal_entries` | `query`; optional `include_details`, `journal` | Most similar first |
| `list_journals` | nothing | prefix, name, description |

`include_details` yes returns each note as markdown: the title as the heading,
then reference, date and author, then the body.

Search compares the query with the title and body. A note that was stored
without an embedding is skipped. An empty search is success.

## See also

- **BRA216** — blueprints
- **BRA213** — listing the definition in `brain-compose.yml`
- **BRA407** — unit-of-work context, which is a different log and is not a journal
