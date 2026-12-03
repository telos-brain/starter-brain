---
name: "Management API: Importing a playbook from a library brain"
code: BRA303
version: 3
description: How an Admin lists playbooks on live library brains, previews what
  one library playbook would import, and copies it into a destination Brain
  with each connector, skill book, workflow, blueprint, and journal mapped to
  new or existing —
  GET /brains/{instance}/library-playbooks, GET
  /brains/{instance}/library-playbooks/{libraryBrainId}/{playbookName}, and
  POST /brains/{instance}/playbooks/import-from-library. A separate path from
  the canvas import-connectors call.
---

# Management API: Importing a playbook from a library brain

A **library brain** is a live Brain a Super Admin has marked `IsLibrary`. Its
playbooks can be copied, one at a time, into another Brain in the caller's
organisation. The copy brings the playbook YAML plus the System of Record
connectors, skill books, workflows, blueprints, and journals it names. For each of those the caller chooses **new**
(copy from the library) or **existing** (reuse a resource this Brain already
has and point the copied playbook at it). Journal notes are not copied.

There are three Management API calls. Authenticate with **BRA301**. Do not use
the per-brain Execution API key. `{instance}` is always the **destination**
Brain's instance name. The library brain is only ever read.

| Method | Path | Role | Purpose |
|---|---|---|---|
| `GET` | `/brains/{instance}/library-playbooks` | Admin | Catalogue of playbooks on live library brains |
| `GET` | `/brains/{instance}/library-playbooks/{libraryBrainId}/{playbookName}` | Admin | Preview of what one library playbook would import |
| `POST` | `/brains/{instance}/playbooks/import-from-library` | Admin | Mapped whole-playbook import |

### Not the same as

- **Canvas Import from library** — `GET …/library-connectors`,
  `GET …/library-skill-books`, and `POST …/playbooks/{name}/import-connectors`.
  That copies the library connectors and skill books already pictured on the
  current playbook, all or nothing. It is unchanged, and this contract is not
  an extension of it.
- **Add Brain from a template** (`IsTemplate`, **BRA205**). Templates clone a
  whole brain. `IsLibrary` and `IsTemplate` are separate labels and are not
  merged.
- **Clone playbook** and **Build Playbook**, which work inside one brain.

There is no CLI command for these endpoints. Call them over HTTP.

---

## 1. Rules

- **Live library brains only.** Only playbooks on brains with `IsLibrary`
  set, not deleted, are listed or importable. A library playbook that is
  missing, deleted, or on a non-library brain returns `404` with the same message. Never `403`.
- **One-shot copy, not a live link.** Later edits on the library brain do not
  flow through. The library brain is never written. The destination brain is
  the tenant for everything created.
- **Never copied:** connector tokens, secrets, `BrainEnvironmentVariables`, and
  Skill Book sync settings (`SyncMode`, `ApiKeyEnvVar`, `WebhookToken`). None
  of them appear in the catalogue or the preview.
- **Imported connectors still need Connect** in the destination brain before
  their tools can call the service.
- **Skill books** are created with sync off and no webhook token.
- **What is imported as schema:** System of Record connectors (with their
  tools), skill books (with their categories and skills), workflow or
  agent nodes that resolve to a live workflow on the library brain
  (`workflows/{code}.md`), blueprint nodes that resolve to a live blueprint
  (categories and entries), and journal nodes that resolve to a live journal
  definition. Journal notes are not copied.
- **What is not imported as schema:** System of Engagement connectors (Email,
  Slack, and other apps), connectors on other channels, and actions. The
  copied playbook YAML still pictures those nodes.
- **The playbook stays documentation.** Copied workflows and tools become live
  schema. They may stay disconnected from the canvas until you deploy or run
  Build Playbook.
- **Clash on new:**
  - Playbook: the destination name is taken → `409`. The server never
    overwrites and never auto-renames.
  - Connector, skill book, workflow, blueprint, or journal: an active one
    with the same name or code is left alone (`skipped`). A soft-deleted one
    is restored from the library copy (`updated`). Journal notes are not
    part of that restore.
- **Clash on existing:** nothing is copied. The copied playbook nodes are
  rewritten to name the chosen destination resource (`rebound`).
- **Workflow tools are copied when missing.** Every name in a new workflow's
  `tools`, `available-tools`, and `input-tools` must exist after the import.
  A name this brain does not have is copied from the library tool definition
  when that definition exists. An active tool with the same name is kept.
  A definition whose execution block is `workflow:` is copied as that tool,
  and the workflow it calls is copied too when this brain does not have it.
  A name with no library definition still needs a replacement, or the import
  is `400`. Tools of a connector being copied as new come with that connector.
  Replacements rewrite the copied workflow's frontmatter (and any matching
  input-tool names) and the playbook's connection labels.
- **Validated before writing.** The whole request is checked first. A `400`,
  `404`, or `409` writes nothing.
- Generic for every brain.

---

## 2. Catalogue

```http
GET /brains/acme/library-playbooks
X-Telos-Api-Key: tbk_...
```

`200 OK` with an array. Empty when no live library brain has a playbook. The
array is not paged. Catalogue fields only; the canvas YAML is not returned.

```json
[
  {
    "name": "invoice-chasing",
    "title": "Invoice chasing",
    "explanation": "Chase overdue invoices from the accounting system.",
    "libraryBrainId": "3f0c2a8e-6a3b-4d1e-9a52-6a8c0f1d2b77",
    "libraryBrainName": "Finance library"
  }
]
```

| Field | Meaning |
|---|---|
| `name` | Playbook file name (kebab-case) on the library brain. Pass it to the preview and import. |
| `title` | Display name. |
| `explanation` | Playbook explanation, or `null`. |
| `libraryBrainId` | Library brain id. Group by this. |
| `libraryBrainName` | Library brain name, for display. |

| Status | Meaning |
|---|---|
| `200 OK` | Array of playbooks |
| `401 Unauthorized` | No authenticated organisation |
| `403 Forbidden` | Not an Admin |
| `404 Not Found` | No brain named `{instance}` in the caller's organisation |

---

## 3. Preview

```http
GET /brains/acme/library-playbooks/3f0c2a8e-6a3b-4d1e-9a52-6a8c0f1d2b77/invoice-chasing
X-Telos-Api-Key: tbk_...
```

`{libraryBrainId}` must be a GUID. `{playbookName}` is the catalogue `name`.

```json
{
  "name": "invoice-chasing",
  "title": "Invoice chasing",
  "explanation": "Chase overdue invoices from the accounting system.",
  "libraryBrainId": "3f0c2a8e-6a3b-4d1e-9a52-6a8c0f1d2b77",
  "libraryBrainName": "Finance library",
  "connectors": [
    {
      "name": "Xero",
      "schemaName": "xero",
      "toolsCount": 2,
      "tools": ["xero_list_invoices", "xero_get_contact"],
      "existsInBrain": false
    }
  ],
  "skillBooks": [
    {
      "name": "Credit control",
      "schemaName": "CRD",
      "title": "Credit control",
      "skillsCount": 4,
      "existsInBrain": true
    }
  ],
  "workflows": [
    {
      "name": "Chase invoice",
      "schemaName": "WF-CHASE",
      "title": "Chase invoice",
      "channel": "action",
      "tools": ["xero_list_invoices", "send_reminder"],
      "availableTools": [],
      "existingTools": ["send_reminder"],
      "importTools": [
        { "name": "ask_question", "type": "Workflow", "workflowCode": "WF-ASK" }
      ],
      "existsInBrain": false
    }
  ],
  "skipped": [
    {
      "type": "connector",
      "name": "Email",
      "channel": "engagement",
      "reason": "System of Engagement app. It stays a canvas picture and is not imported."
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `connectors[]` | System of Record connectors. `name` is the canvas label, `schemaName` the library connector name, `tools` its tool names. |
| `skillBooks[]` | Skill books. `schemaName` is the skill book code. |
| `workflows[]` | Workflow and agent nodes that resolve to a live library workflow. `schemaName` is the workflow code. `tools` and `availableTools` come from the live `workflows/{code}.md`. |
| `existsInBrain` | An active resource with the same name or code is already in the destination brain. Copying it as new is skipped and that one is kept. Choose existing to point the playbook at a different one. |
| `existingTools` | The workflow's tool names that already exist in the destination brain. |
| `importTools` | Tool definitions this brain does not have and that will be copied with the workflow. `workflowCode` is set when the tool calls a workflow; that workflow is copied too when it is not already here. A name in neither `existingTools` nor `importTools`, and not on a connector copied as new, needs a replacement. |
| `blueprints[]` | Blueprint nodes that resolve to a live library blueprint. `schemaName` is the blueprint code. `entriesCount` is the entries copied with it. |
| `journals[]` | Journal nodes that resolve to a live library journal. `schemaName` is the journal code. Notes are not copied. |
| `skipped[]` | Nodes that stay canvas pictures, with a `reason`. Actions are left out of the preview. |

`schemaName` is the value to send as a mapping `name` on import.

| Status | Meaning |
|---|---|
| `200 OK` | Preview |
| `401 Unauthorized` | No authenticated organisation |
| `403 Forbidden` | Not an Admin |
| `404 Not Found` | No brain named `{instance}`, or `{ "error": "Library playbook was not found." }` for a missing, deleted, or non-library source |

---

## 4. Mapped import

```http
POST /brains/acme/playbooks/import-from-library
X-Telos-Api-Key: tbk_...
Content-Type: application/json
```

```json
{
  "libraryBrainId": "3f0c2a8e-6a3b-4d1e-9a52-6a8c0f1d2b77",
  "sourcePlaybookName": "invoice-chasing",
  "destinationPlaybookName": "Invoice chasing",
  "mappings": [
    { "type": "connector", "name": "xero", "mode": "new" },
    { "type": "skill-book", "name": "CRD", "mode": "existing", "existing": "CRC" },
    {
      "type": "workflow",
      "name": "WF-CHASE",
      "mode": "new",
      "toolReplacements": [{ "from": "send_reminder", "to": "send_email" }]
    }
  ]
}
```

| Field | Required | Meaning |
|---|---|---|
| `libraryBrainId` | Yes | Catalogue `libraryBrainId`. |
| `sourcePlaybookName` | Yes | Catalogue `name`. |
| `destinationPlaybookName` | No | Display name in this brain. It is stored as a kebab-case file name and must contain a letter or number (255 characters at most). Omitted or blank uses the library title. |
| `mappings[]` | Yes, one per preview item | Exactly one row for every entry in the preview's `connectors`, `skillBooks`, `workflows`, `blueprints`, and `journals`. No extra or repeated rows. |
| `mappings[].type` | Yes | `connector`, `skill-book`, `workflow`, `blueprint`, or `journal`. |
| `mappings[].name` | Yes | The preview `schemaName`. |
| `mappings[].mode` | Yes | `new` or `existing`. |
| `mappings[].existing` | When `existing` | Destination connector name, skill book code, workflow code, blueprint code, or journal code. Must be active in this brain. |
| `mappings[].toolReplacements[]` | No | Workflows only. `{ "from", "to" }`: `from` is a tool name in the library workflow, `to` a tool that exists in this brain after the import. |

`200 OK`:

```json
{
  "playbookName": "invoice-chasing",
  "items": [
    { "type": "playbook", "name": "invoice-chasing", "status": "created", "detail": "Copied from library playbook 'invoice-chasing' on Finance library." },
    { "type": "connector", "name": "xero", "status": "created", "detail": "Definitions and tools only. Tokens and secrets were not copied." },
    { "type": "skill-book", "name": "CRC", "status": "rebound", "detail": "Reused this brain's skill book instead of copying 'CRD'." },
    { "type": "workflow", "name": "WF-CHASE", "status": "created", "detail": "Copied as live schema. Deploy or Build Playbook connects it." }
  ]
}
```

`playbookName` is the destination file name. `items[]` lists the playbook
first. `type` is `playbook`, `connector`, `skill-book`, `workflow`,
`blueprint`, or `journal`.
`status` is `created`, `updated` (a soft-deleted resource was restored),
`skipped` (an active one was already there, with the reason in `detail`), or
`rebound` (an existing resource was reused; `name` is the destination
resource). Tools and skills are not separate rows.

| Status | Meaning |
|---|---|
| `200 OK` | Imported |
| `400 Bad Request` | Missing `libraryBrainId` or `sourcePlaybookName`; a name with no letter or number; a missing, repeated, extra, or wrong-mode mapping; an `existing` pick that is not active in this brain; a tool replacement on a non-workflow; a workflow tool that would not exist after the import; a failover workflow that would not resolve |
| `401 Unauthorized` | No authenticated organisation |
| `403 Forbidden` | Not an Admin |
| `404 Not Found` | No brain named `{instance}`, or `Library playbook was not found.` |
| `409 Conflict` | A playbook with that file name already exists |

Errors use the shared body `{ "error": "..." }` (**BRA301**).

---

## 5. How to import a playbook

1. `GET …/library-playbooks` and let the user pick one.
2. `GET …/library-playbooks/{libraryBrainId}/{name}` for its components.
3. For each connector, skill book, workflow, blueprint, and journal choose `new` or `existing`.
   Where `existsInBrain` is `true`, `existing` is usually right.
4. For each new workflow, a name in `importTools` is copied for you. Any other
   name in `tools` or `availableTools` that is not in `existingTools` and not
   provided by a connector you are copying as new needs a `toolReplacements`
   entry.
5. Pick a destination name that is free. On `409`, choose another name, for
   example `Invoice chasing (2)`, and post again.
6. After `200`, Connect any imported connectors, then deploy or run Build
   Playbook to wire the copied workflows into the canvas.
