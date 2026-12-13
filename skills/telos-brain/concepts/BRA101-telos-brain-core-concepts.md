---
name: Telos Brain Core Concepts
code: BRA101
version: 14
description: The building blocks of a Telos Brain, how they relate, where
  knowledge lives (blueprints, journals, skills), the three ways a workflow
  runs (sync, async, bot), tool mode (tools or bash), and the two authoring
  styles — the essential mental model before authoring or deploying a brain.
---

# Telos Brain Core Concepts

A Telos Brain is **configuration-as-code**: a set of YAML and markdown files that the CLI parses and uploads to the Management API. The server never sees raw files — the CLI converts them to JSON and POSTs them.

Everything is wired together from a single entry-point manifest (`brain-compose.yml`).

---

## The building blocks

| Concept | What it is | Defined by |
|---|---|---|
| **Entities** | Top-level things the brain reasons about (e.g. `Application`). | Inline in `brain-compose.yml`. |
| **Units of work** | A scoped piece of work operating across entities (e.g. `Ticket`). | Inline in `brain-compose.yml`. |
| **Connectors** | Named integrations with external services (REST/MCP) — URL, auth type, declared credentials. | Connector YAML files (`connectors/{name}.yml`). See **BRA209**. |
| **Tools** | Callable actions — HTTP API, MCP, workflow, native, or in-brain system tools. | Tool-group folders (`tools.yml`). |
| **Skills** | Reusable knowledge and practices, grouped into skillbooks. | Skillbook folders (`skillbook.yml`). |
| **Blueprints** | Long-form scoped knowledge (vision, architecture, concepts…). | Blueprint folders (`blueprint.yml`). |
| **Journals** | Append-only chronological notes. The definition is schema; the entries are not. | Any file listed under `journals:` in `brain-compose.yml`. See **BRA418**. |
| **Brain users** | The people a brain acts for. Each user can hold encrypted variables, such as their own API token, that tools read on their behalf. | `users.yml` (names and emails only). See **BRA416**. |
| **Workflows** | Runnable instructions that wire together tools and skills. | A single markdown file per workflow. |
| **Playbooks** | A named design of a business process. Not executable. | `playbooks/{name}.yml`, listed under `playbooks:` in the generated compose. Design **BRA221**. File **BRA219**. |

---

## Where knowledge lives

Each kind of knowledge has one home. Putting it in the wrong place is the most
common way a brain drifts.

| Home | Holds | Behaviour |
|---|---|---|
| **Blueprints** | What is true now: facts, context, preferences. | Found by title and replaced in place, so they stay current. |
| **Journals** | What happened, in order: decisions, events, run notes. | Append-only. The platform stamps the time, author and reference. Scoped to the brain, a user, an entity or a unit of work. |
| **Unit-of-work context and data** | The working record of one job. | Attached to that unit of work only (**BRA407**). Kept for the brain's retention period: once a finished unit of work passes its retain-until date, its context and data are deleted and the unit of work itself is kept (**BRA402**). |
| **Skills** | How to do things: practices and processes. | Transferable; never personal or customer data. |

Rule of thumb: if a new note should overwrite the old one, it is a blueprint
entry. If the old one must survive, it is a journal entry.

---

## How a brain runs

A workflow runs in one of three modes. The workflow file is the same; the
caller picks the mode (**BRA403**).

| Mode | Shape | Use it for |
|---|---|---|
| **Sync** | A chat session streamed back to the caller. Each message continues the same run. | An app that shows the model's reply as it is written. |
| **Async** | Runs in the background. The result is posted to the caller's callback URL when it finishes. | Jobs that take a while, with nobody waiting on screen. |
| **Bot** | A multi-turn conversation that runs in the background. The user sees only what the bot sends with `send_to_user`, posted to the app's callback URL. | Chat assistants that stay responsive while real work happens. |

In bot mode the conversation stays thin. It answers quick questions and hands
real work to a task workflow that runs asynchronously, then relays the result.
It can also set a reminder to wake itself later on the same run. An idle
session closes after the workflow's `session-timeout`, and can be resumed.
How to build one: **BRA421**. Tools: **BRA419** (`send_to_user`) and
**BRA422** (`set_reminder`).

Any workflow can also call another workflow as a tool, and wait for it or not
(**BRA214**).

A workflow has a tool mode. In the default, `tools`, each tool is declared
to the model. In `bash` the model gets one `bash` tool and calls the
workflow's tools as commands in `/bin` (**BRA424**). Bash-mode run files
are limited per organisation (file size, run chain and unit of work totals),
set by a Super Admin and enforced at write time.

## How a brain learns

Runs produce learnings and feedback that arrive in the brain's inbox. Triage
turns them into tasks that improve skills, blueprints, tools or workflows.
Eval workflows grade runs automatically. Inbox: **BRA404**, **BRA405**.
Learning Centre: **BRA414**. Evals: **BRA207**. Deciding what to change:
**BRA222**.

---

## Two authoring styles

These are used deliberately and are not interchangeable:

- **YAML** — for *structured wiring*: manifests, endpoints, parameters, categories, scopes.
- **Markdown with YAML frontmatter** — for *long-form content*: skills, blueprint entries, and workflow instructions. The frontmatter carries metadata; the markdown body is the content itself. Skills may optionally declare a `tools:` list of tool names they need when loaded via `get_skill`, and optional `success_criteria` describing what good looks like (see BRA215).

---

## Key principles

- **The compose file is the source of truth.** Anything not listed in `brain-compose.yml` is not deployed, even if the file exists on disk.
- **All paths are relative** to the manifest that references them (no `./` prefix needed).
- **Deploy order is fixed** (**BRA201**). Cross-references (e.g. workflows referencing skill codes or tool names) must resolve, so every code and name you reference must be correct.
- **The whole brain is parsed up front.** Any schema error fails the deploy before a single API call is made. Use `--dry-run` while authoring to validate without touching the API.

---

## Scope

Blueprints and units of work are **scoped** — they operate at a specific level of the brain's context:

| Scope | Meaning |
|---|---|
| `brain` | Applies across the entire brain (default). |
| `entity:<code>` | Scoped to a specific entity (e.g. `entity:application`). |
| `unitofwork:<code>` | Scoped to a specific unit of work (e.g. `unitofwork:ticket`). |

Entity and unit-of-work codes must match declarations in `brain-compose.yml`.

Journals use a simpler `scope` field: `brain`, `user`, `entity` or
`unitofwork`. Each run reads and writes the notes for its own user, entity or
unit of work (**BRA418**).

---

See **BRA201** for the schema overview (layout, deploy, versioning) and which
skill to load next. File formats: **BRA213** (compose), **BRA214** (tools),
**BRA215** (skills), **BRA216** (blueprints), **BRA217** (workflows),
**BRA209** (connectors), **BRA418** (journals), **BRA416** (users).