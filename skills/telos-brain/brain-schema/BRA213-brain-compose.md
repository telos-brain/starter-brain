---
name: Brain Compose Manifest
code: BRA213
version: 9
description: How to author brain-compose.yml — name, models, entities, units of
  work, variables, journals, checkpoint strategy, and the outbound
  callback-domain allowlist. Load this when creating or editing the compose file.
---

# Brain Compose Manifest

The compose file is the deploy entry point. Anything not listed under
`connectors`, `tools`, `skills`, `blueprints`, `journals`, or `workflows` is not deployed,
even if the file exists on disk. Playbooks are listed under `playbooks:` by
snapshot and clone (**BRA219**). A `playbooks/{name}.yml` file in the bundle
is still deployed when that list omits it, and a path in the list must be
present. Overview, directory layout, deploy, and versioning: **BRA201**.
Connectors: **BRA209**. Environment variables: **BRA202**. Tool parameter
bindings that read entity / unit-of-work variables: **BRA214**.

```yaml
name: kappa                      # REQUIRED: the brain's name
# description: optional          # optional; used as the brain description on first deploy

# Optional brain-level settings (persisted on every `brain deploy`):
# embedding-model: voyage-3-lite # optional; defaults to voyage-3-lite when omitted
# embedding-model: local_1/nomic-embed-text # optional; uses LOCAL_LLM_1_BASE_URL
# learning-mode: off             # optional; off | low | medium | high (omit = off)
# llm-model: telosbrain/xai/grok-4.6  # optional; Telos-hosted Grok (2× xAI list on brain credit)
# llm-model: local_1/Qwen/Qwen3.6-35B-A3B, openrouter/qwen/qwen3.6-35b-a3b  # optional; used only when the workflow omits model:
# transcription-model: anthropic/claude-sonnet-5-5  # optional; vision model for image transcription (BRA410)
# checkpoint-strategy: Daily     # optional; see checkpoint strategy below (omit = Daily)
# allowed-callback-domains:      # optional; shared outbound host allowlist (see below)
#   - harness.example.com

# Entities: top-level things the brain reasons about.
entities:
  - name: Application            # REQUIRED
    code: application            # REQUIRED (referenced by scopes elsewhere)
    # variables: optional per-entity variables (see below)
    variables:
      - key: organisationId      # REQUIRED (the variable key)
        description: External CRM organisation ID.   # optional

# Units of work: scoped pieces of work. `scope` lists the entity/unit codes it
# operates across, in shorthand form.
unitsofwork:                     # also accepted as `unitsOfWork`
  - name: Ticket                 # REQUIRED
    code: ticket                 # REQUIRED
    scope: entity:application    # optional
    # variables: optional per-unit-of-work variables (see below)
    variables:
      - key: jobId               # REQUIRED (the variable key)
        description: External job ID for this ticket.   # optional

# Each of the following is a LIST OF PATHS to self-contained definitions.
connectors:
  - connectors/example-oauth2.yml

tools:
  - tools/tickets/tools.yml

skills:
  - skills/eng/skillbook.yml
  - skills/ops/skillbook.yml

blueprints:
  - blueprints/product-brain/blueprint.yml
  - blueprints/application/blueprint.yml

# Journals: any path. The code is declared inside the file, not taken from
# the path. Entries are runtime and are not part of this file. See BRA418.
journals:
  - ./memory/run-log.yml

workflows:
  - workflows/review-blueprint.md

# Playbooks: one file per job. Snapshot and clone write this list.
playbooks:
  - playbooks/accounts-payable.yml
```

Rules:

- `name` is the only required top-level field.
- `embedding-model` is optional (defaults to `voyage-3-lite` when omitted).
  `voyage…` uses `VOYAGE_API_KEY`. `text-embedding…` uses `OPENAI_API_KEY`.
  `local_N/<model>` (for example `local_1/nomic-embed-text`) uses that runner's
  `LOCAL_LLM_N_BASE_URL`. See **BRA210**.
- `learning-mode` is optional (`off` | `low` | `medium` | `high`; omit or null is
  treated as `off`). Persisted onto the Brain on every deploy.
- `llm-model` is optional. Same ordered comma-separated list string as
  workflow `model:` (empty entries ignored; a single id remains valid).
  Written to `DEFAULT_LLM_MODEL`. Compose wins over `.env` at deploy.
  Settings **Default LLM model** is a text field on that path.
  Used only when the workflow omits `model:`. A set workflow `model:` is
  the whole run and does not fall through to this default. Stepping,
  skip-on-missing-credential, and leftover-key rules: **BRA210**.
  Leave starter-brain commented so deploy does not stomp Settings.
  Deploy warns (does not fail) when executable workflows have no `model:` and
  no default is set.
- `transcription-model` is optional (a vision `provider/model` used for image
  transcription — **BRA410** / **BRA412**). Omit → auto-detect from
  `ANTHROPIC_API_KEY` / `OPENAI_API_KEY`.
- `checkpoint-strategy` is optional (see below).
- `allowed-callback-domains` is optional (see below) — shared host allowlist for
  async run callbacks and declared-tool webhook URLs.
- `entities` / `unitsofwork` are optional lists; each item needs `name` + `code`.
- `connectors`, `tools`, `skills`, `blueprints`, `journals`, `workflows` are optional lists of
  relative paths. Anything **not listed here is not deployed**, even if the file
  exists on disk. A journal file declares `code`, `name`, `description`, `scope`
  (`brain`, `user`, `entity` or `unitofwork`) and `prefix`. The path is not the
  code. How to write and read entries: **BRA418**.
- `playbooks` is the optional list of `playbooks/{name}.yml` paths. Snapshot
  and clone write it. A file in the bundle is still deployed when the list
  omits it. A path in the list must be in the bundle. A playbook missing from
  the bundle is left unchanged.

## 1. Entity and unit-of-work variables (per-instance key/value pairs)

An entity type can declare **variables** — named slots that each *instance* of
that type can fill with a scalar value (e.g. an external `organisationId`, an
account code, a region). The **keys** are schema (declared here, in
`brain-compose.yml`); the **values** are runtime data set per entity instance
via the Execution API (see BRA402).

```yaml
entities:
  - name: Customer
    code: customer
    variables:
      - key: organisationId                       # REQUIRED (the variable key)
        description: The external CRM organisation ID for this customer.  # optional
      - key: accountCode
        description: The billing account code.
```

Rules:

- `variables` is an optional list under an entity; each item needs a `key`
  (`description` is optional). Keys are unique per entity type.
- Deploying is **upsert-always** (like the entity type itself): new keys are
  added, existing ones refresh their description, and keys removed from the list
  are retired on the next deploy.
- The point of declaring a variable is so a **tool parameter can bind to it** and
  have the current entity's value injected automatically at dispatch — see the
  `entity:` parameter field in **BRA214**.

A **unit-of-work type** declares variables in exactly the same way, for data that
belongs to a single piece of work rather than to the entity behind it (e.g. the
external `jobId` the harness created for this ticket):

```yaml
unitsofwork:
  - name: Ticket
    code: ticket
    scope: entity:customer
    variables:
      - key: jobId                                # REQUIRED (the variable key)
        description: The external job ID for this ticket.   # optional
      - key: batchCode
        description: The processing batch this ticket belongs to.
```

The same rules apply — keys are unique per unit-of-work type, deploying is
upsert-always, and values are set per unit-of-work instance via the Execution API
(BRA402). A tool parameter binds to one with the `unitofwork:` field (**BRA214**).

Choose by lifetime: put a value on the **entity** when it is stable across every
piece of work for that record; put it on the **unit of work** when it is specific
to this job. A tool can bind to both at once.

## 2. Checkpoint strategy

Checkpoints are lightweight point-in-time markers for a Brain's schema (skills,
workflows, tools, blueprint entries). Creation is cheap. A checkpoint captures
the full `.md`/`.yml` file content of each component, so diffs and reverts
round-trip tools, parameters, and all frontmatter. Runtime data (workflow runs, entities,
units of work, inbox) is out of scope.

Configure the schedule in `brain-compose.yml` (persisted on every `brain deploy`).
Strategy is **not** editable via the Management API or Settings UI. Retention
(how many checkpoints are kept) is a system setting — not writable from the brain schema.

```yaml
# Scalar (single strategy):
checkpoint-strategy: Daily

# Comma-separated (multiple strategies):
checkpoint-strategy: Weekly,BeforeDeploy

# YAML list (equivalent):
checkpoint-strategy:
  - Weekly
  - BeforeDeploy
```

**`checkpoint-strategy`** — one or more of:

| Value | Kind | When a checkpoint is created |
| ----- | ---- | ---------------------------- |
| `BeforeDeploy` | Event | Immediately **before** `brain deploy` changes any schema (server-side). Captures the pre-deploy schema. |
| `AfterDeploy` | Event | Immediately **after** `brain deploy` has applied all schema changes (server-side). Marks the post-deploy schema as the restore baseline. |
| `Daily` | Schedule | Once per day. Equivalent aliases: `@daily`. |
| `Weekly` | Schedule | Once per week. Equivalent aliases: `@weekly`, `0 0 * * 0`. |
| *(cron)* | Schedule | Any other free-form cron expression (e.g. `0 30 9 * * 1-5`). |

Defaults: omit or blank → `Daily`. Multiple values are normalised to PascalCase
and stored comma-separated. **Every listed strategy is active** — they form a
union (a checkpoint fires when any strategy triggers). Event and schedule
strategies may be combined (e.g. `Weekly,BeforeDeploy` or
`Daily,Weekly,BeforeDeploy,AfterDeploy`).

Rules:

- Event strategies (`BeforeDeploy` / `AfterDeploy`) are handled **server-side**
  during deploy — the CLI does not create checkpoints. Both may be set together;
  each fires at its point in the deploy.
- Schedule strategies (`Daily` / `Weekly` / cron) are armed on deploy. The
  soonest next fire across **all** schedule entries is used. Multiple
  schedules are a union, not first-wins.
- Event-only strategies do not create a recurring schedule.
- Do not set `max-checkpoints` in `brain-compose.yml` — it is ignored on deploy.

## 3. Allowed callback / webhook domains (SSRF allowlist)

The Brain makes outbound HTTP calls to harness-owned URLs in two places:

1. **Async run callbacks** — optional `callbackUrl` on
   `POST /workflows/{code}/run/async`. On completion the engine POSTs a JSON
   body to that URL (`Content-Type: application/json`). See BRA403.
2. **Declared API tools** — `api.path` webhook URLs called during a run.

To prevent server-side request forgery (SSRF), both surfaces share one per-brain
host allowlist configured in `brain-compose.yml` and persisted on every
`brain deploy`. The field is **not** editable via Management API PATCH or the
Settings UI.

```yaml
# Scalar (single host):
allowed-callback-domains: harness.example.com

# Comma-separated:
allowed-callback-domains: harness.example.com, hooks.example.org

# YAML list (equivalent):
allowed-callback-domains:
  - harness.example.com
  - hooks.example.org
```

Rules:

- Hostnames are matched **exactly** (case-insensitive). No wildcards, no
  subdomain matching (`evil.harness.example.com` does not match
  `harness.example.com`).
- Ports are not part of the allowlist entry — match is on the DNS host only.
- Omit or blank → no host allowlist. Private / loopback / link-local / cloud
  metadata IP ranges are still blocked after DNS resolution in all environments.
- Schemes: `https` only in non-Development. In Development,
  `http://localhost` and `http://127.0.0.1` (any port) are also permitted for
  local harnesses.
- When the list is populated, a `callbackUrl` or tool `api.path` whose host is
  not listed is rejected (async run → `Failed`; tool call → error result, no
  outbound request). A `SYSTEM_CHANGE` inbox entry (status `PROCESSED`) is also
  created with the denied URL, reason, and the workflow/tool/run involved.
- Outbound webhook calls do not follow redirects, so a redirect chain cannot
  reach an internal target after the initial URL passed validation.

Configure every harness hostname that will receive async completion callbacks or
declared-tool webhooks before deploying tools / using async runs against those
hosts.

## 4. Workflow tool mode and deploy validation

A workflow file may set `tool-mode: tools | bash` (**BRA217**, **BRA424**). Omitted means `tools`, which is unchanged. Any other value fails the deploy with `invalid tool-mode`.

When a workflow sets `tool-mode: bash`, deploy also fails if one of its `tools` or `available-tools` has the same name as a bash command (for example `ls` or `cat`). A bash command wins at run time, so rename the tool. Tools-mode workflows are not checked.
