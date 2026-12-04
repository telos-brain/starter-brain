---
name: Updating a Brain from a Template
code: BRA206
version: 11
description: How to update an existing brain's configuration from a source
  (template) brain via the Management API — POST
  /brains/{targetInstance}/update-from/{sourceInstance} — including version
  precedence, what is synced (including connectors), embeddings, and the
  DeploySummary response.
---

# Updating a Brain from a Template

After a brain has been cloned from a template (see **BRA205**), the destination
may diverge — it can learn, bump versions, or receive ad-hoc deploys. When the
template itself gains new or newer configuration, use **update-from** to pull
those improvements into the destination **without overwriting** resources the
destination already holds at a higher version.

Update-from is a version-gated configuration sync. It mirrors CLI redeploy
precedence (BRA201) over an HTTP call between two brains in the same
organisation. Runtime data and destination environment variables are never
touched.

This is a Management API operation (deploy plane), not an Execution API call.
See BRA401 for the Management vs Execution distinction.

---

## 1. Endpoint

```http
POST /brains/{targetInstance}/update-from/{sourceInstance}
Authorization: Bearer <clerk-org-jwt>
# or
X-Telos-Api-Key: <organisation-api-key>
```

| Part | Meaning |
|---|---|
| `{targetInstance}` | Destination brain's **instance name** (the brain being updated) |
| `{sourceInstance}` | Source / template brain's **instance name** |
| Auth | Clerk org session or organisation API key; **Admin** role required |
| Tenant scope | Both brains must belong to the caller's organisation |
| Body | None — path parameters alone identify source and target |

Both path segments are organisation-scoped DNS slugs (the brain's instance name), not GUIDs.

### Response `200 OK` or `409 Conflict`

The body is a **DeploySummary** — the same shape returned by the versioned upload
endpoints (`/skills`, `/workflows`, `/tools`, `/memory`, `/schema`):

```json
{
  "items": [
    {
      "resourceType": "Skill",
      "code": "BRA201",
      "action": "Updated",
      "incomingVersion": 3,
      "storedVersion": 2,
      "message": null
    },
    {
      "resourceType": "Workflow",
      "code": "WF-CHAT",
      "action": "VersionConflict",
      "incomingVersion": 1,
      "storedVersion": 4,
      "message": "Workflow 'WF-CHAT' not updated: incoming version 1 is less than stored version 4."
    },
    {
      "resourceType": "Connector",
      "code": "example-oauth2",
      "action": "Created",
      "incomingVersion": 0,
      "storedVersion": 0,
      "message": null
    },
    {
      "resourceType": "Tool",
      "code": "list_inbox_entries",
      "action": "Created",
      "incomingVersion": 1,
      "storedVersion": 0,
      "message": null
    }
  ]
}
```

| Field | Notes |
|---|---|
| `action` | `Created`, `Updated`, or `VersionConflict` |
| `incomingVersion` | Version on the source (template) |
| `storedVersion` | Version on the destination before the operation (0 when Created) |

**Non-conflicting resources are always applied**, even when the response is
`409`. Treat `409` as a warning (same as CLI redeploy), not an abort.

### Status codes

| Status | Meaning |
|---|---|
| `200 OK` | Sync succeeded with no version conflicts |
| `400 Bad Request` | Source and target are the same instance |
| `401 Unauthorized` | No authenticated organisation |
| `403 Forbidden` | Caller lacks Admin role |
| `404 Not Found` | `{targetInstance}` or `{sourceInstance}` not found in the caller's organisation |
| `409 Conflict` | At least one resource was a `VersionConflict`; all other applicable resources were still applied |
| `500 Internal Server Error` | Unexpected failure; the whole operation is rolled back (no partial state) |

Errors (other than the DeploySummary `409` body) use the standard Management API
shape: `{ "error": "message" }`.

---

## 2. Version precedence

Applied independently per versioned resource (same rule as BRA201 / CLI
redeploy):

| Condition | Outcome |
|---|---|
| Resource absent on destination | **Created** (always) |
| Source version **≥** destination version | **Updated** |
| Source version **<** destination version | **VersionConflict** — destination left untouched |

### Versioned resources

| Layer | Matched by | Notes |
|---|---|---|
| Skill books | `code` | Categories reconciled even when the book itself conflicts (skills are independently versioned) |
| Skills | `code` | Embeddings copied or cleared — see §4 |
| Tool groups | `name` | Upserted by name (not independently versioned) |
| Tools | `name` | Parameters replaced wholesale when the tool is Created/Updated |
| Workflows | `code` | Tool lists replaced wholesale when the workflow is Created/Updated; tools re-linked by **name** on the destination |
| Blueprints | `code` | Header and categories are updated when the blueprint is Created/Updated, and entries are merged by title. An entry that exists only on the destination is kept, with its chunks. If the destination has entries in a category the template no longer lists, the blueprint is left unchanged. A VersionConflict also leaves it untouched. |

### Versionless resources (upsert-always)

Connectors, entity types, entity variable keys, and unit-of-work types have no
version field. They are always created or refreshed. They never produce
`VersionConflict`. Versions in the summary are reported as `0`. Journals are
also versionless. A journal that already has entries is reported as
`VersionConflict` and left unchanged, so the upgrade does not rewrite it.

| Layer | Matched by | Notes |
|---|---|---|
| Connectors | `name` | Parameters replaced wholesale. Destination-only connectors are left alone. Runtime-discovered OAuth endpoints (`authorization-url` / `token-url` / `oauth-scope`) are kept when the source omits them. |
| Entity types | `code` | Variable keys reconciled (keys absent from the source are removed) |
| Unit-of-work types | `code` | Variable keys reconciled (keys absent from the source are removed) |
| Journals | `code` | Definition (name, description, scope, prefix) is updated only when the destination journal has no entries. A journal that has entries is left unchanged. The journal's entry counter is never taken from the template. Destination-only journals are left alone. |

---

## 3. What is synced / what is not

### Synced (configuration layer only)

- Connectors (definitions and declared parameters; upserted by name before tools)
- Tools (groups, tools, and parameters)
- Workflows (tool lists re-linked by name on the destination)
- Skills (books, categories, and skills)
- Memory (blueprint headers, categories, and entries that exist on the source; destination-only entries are kept)
- Journals (definition only)
- Schema types (entity types and variable keys; unit-of-work types)

### Not touched

| Layer | Why |
|---|---|
| **Environment variables** | Not versioned; destination secrets stay as-is (unlike clone, which copies/merges them and remaps `CONNECTOR_{id}_*` keys — BRA205). Newly created connectors need secrets supplied separately. |
| **Brain header** | Instance name, API key, embedding model, display name — left unchanged on the destination |
| **OAuth tokens** | Runtime Connect state; the destination must reconnect. Tokens are also excluded from clone. |
| **Brain users** | Names, emails, and user variables stay on the destination. `users.yml` is not copied (**BRA416**). |
| **Playbooks** | `playbooks/{name}.yml` stays on the destination. Update-from does not copy playbooks (**BRA219**). |
| **Blueprint with entries in a removed category** | The blueprint, its categories and its entries stay as they are. The summary reports it as not updated. |
| **Journal that already has entries** | The definition and the notes stay as they are. The summary reports the journal as not updated. |
| **Blueprint entries written on the destination** | When the blueprint is updated, a title that is not on the source stays, including its chunks. A title that is on the source is updated when the blueprint version is accepted. |
| **Journal entries** | Append-only notes. Update-from never deletes or rewrites them, and does not reset the journal's entry counter. |
| **Runtime data** | Workflow runs, entities, units of work, inbox entries and tasks, etc. |

### Transactionality

The whole sync is **all-or-nothing**. A failure leaves the destination unchanged.

---

## 4. Embeddings

Skills, tools, and blueprint chunk embeddings are portable only when both brains
share the same `embedding-model`.

| Condition | Behaviour |
|---|---|
| Same embedding model | Copy embeddings from source |
| Models differ | Clear skill/tool embeddings so the destination can regenerate them on a later index/deploy |

Update-from does **not** change the destination's `embedding-model`.

---

## 5. Typical lifecycle

```text
1. Clone template → new instance          POST /brains/{template}/clone
2. Destination diverges                   (learning, deploys, version bumps)
3. Template gains newer config            (authors bump versions on the template)
4. Pull template improvements forward     POST /brains/{destination}/update-from/{template}
```

```bash
# Pull newer template config into a previously cloned staging brain
curl -X POST "$TELOS_API_URL/brains/salesmate-staging/update-from/salesmate" \
  -H "X-Telos-Api-Key: $TELOS_ORG_API_KEY"
```

Inspect the DeploySummary: `Created` / `Updated` rows were applied;
`VersionConflict` rows mean staging already had a newer version and was left
alone. Destination `.env` / environment variables are unchanged — keep managing
those via deploy or `POST /brains/{instance}/environment-variables` (BRA202).

---

## Related skills

- **BRA201** — schema authoring and deploy versioning (same precedence rule)
- **BRA202** — environment variables (left untouched by update-from)
- **BRA205** — cloning a brain (creates the destination twin this endpoint updates; clone *does* copy connectors and remap their secret keys)
- **BRA209** — connector YAML authoring
- **BRA401** — Management vs Execution API authentication
