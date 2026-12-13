---
name: Brain Schema Tools
code: BRA214
version: 29
description: How to author tool groups and tool YAML — caller-facing
  descriptions, api, mcp, system, workflow, and native tools, optional
  execution-mode (sync or async) on a workflow tool, manage_tool_call
  modes (response, message, abort — BRA403), optional roles, optional
  audit and approval, plus parameters (headers vs query vs body vs path,
  secrets, entity / unit-of-work / user / input bindings, URL path tokens, and
  outbound types). Covers baked JMESPath `query` and caller `query-mode`.
  The API returns the full JSON and does not take the expression. Load this
  when creating or editing a tool.
---

# Brain Schema Tools

Tools are organised into **groups**. The compose file points to a group
manifest (`tools.yml`); the manifest points to individual tool files. Overview
and versioning: **BRA201**. Compose entity / unit-of-work variables that
parameters can bind to: **BRA213**. Connectors used by API/MCP tools:
**BRA209**. Secrets: **BRA202**. Schema system tools: **BRA203**.

**Runtime schema tools (`create_schema_file` / `update_schema_file`):** create
the leaf tool file at `tools/{group}/{name}.yml`. A missing group folder is
created automatically and the generated `tools.yml` is wired for you. Do
**not** create or `str_replace` `tools/{group}/tools.yml` — it is a generated
group manifest. On-disk `brain deploy` still authors `tools.yml` as below.

## 1. Tool group manifest (`tools/<group>/tools.yml`)

```yaml
name: Tickets                          # REQUIRED
description: Tools for reading and updating tickets.   # REQUIRED
tools:
  - add-ticket-comment.yml           # paths relative to this manifest
```

## 2. Tool definition (one file per tool)

Every tool declares **exactly one** execution block: `api`, `mcp`, `system`,
`workflow`, or `native`. Declaring zero or more than one is a hard error.

Common fields for all tools:

```yaml
name: add_ticket_comment               # REQUIRED — the AI-facing tool name
version: 1.0                           # optional (see **BRA201** versioning); defaults to 1
description: >-                         # REQUIRED
  Adds a comment to an existing ticket…
# roles: Finance, Support              # optional — omit so every caller can use it
```

### Descriptions

The tool `description`, and the `description` on each parameter the model can
see, are how the caller decides to use the tool. Write that decision. The same
text sits in the cached prompt prefix (**BRA212**), so keep it short.

**Why and how the caller uses it.** Name the outcome the caller wants. When a
neighbouring tool is the better choice, say so in one clause. When a wrong
value fails the call, give the format or the allowed set, and one example.
When an empty result is success, say so in one clause so the caller does not
retry.

**Leave the mechanism out.** Case folding, trimming, substring matching, type
coercion, default limits, sort order, storage keys, and which service does the
work are resilience inside the tool. Publishing them invites the caller to
depend on an internal courtesy. Describe the value the caller should pass.

`required: true` already marks the argument mandatory. Leave "Required." out
of the description.

```yaml
# Weak — narrates the match and the payload
description: >-
  Searches schema files by matching the query (case-insensitive substring)
  against each file's code and title. Returns CSV with columns
  path,type,code,title.
parameters:
  - name: query
    description: >-
      Text to match against code and title (case-insensitive substring).

# Strong — the caller's job
description: >-
  Finds schema files when you know part of a code or title and need the
  path. Use list_schema_files for the full catalogue, and get_schema_file
  to read a path. An empty result is success — only the header row comes
  back.
parameters:
  - name: query
    description: >-
      Words from the file's code or title, e.g. "inbox" or "BRA214".
```

A parameter hidden with `value`, `secret`, `entity`, `unitofwork`, or `input`
is not shown to the caller. Its `description` is for authors. A short label
is enough.

### Roles

`roles:` is optional. It is a **comma-separated string**, not a YAML list.
Labels are stored as you type them. The case is not changed.

```yaml
roles: Finance, Support
```

- **Omit `roles`, or leave it blank or whitespace.** Every caller can list and call the tool. That includes members, organisation Admins, API keys, and legacy tokens.
- **Set `roles`.** The caller must hold at least one of those labels. Matching is case-insensitive, so `finance` matches `Finance`.
- The labels are the caller's **Roles** — the comma-separated list on their organisation membership. `Admin` and `Member` are a separate access role. An organisation Admin does not bypass `roles:`.
- A caller with no member (an organisation API key, or a run that was not started by a signed-in member) cannot use a tool that has Roles.
- There is no catalogue. An unknown label is allowed. It simply will not match until a membership holds it.
- A tool the caller may not use is left off every list: the workflow tool list, MCP `tools/list`, `find_available_tools`, skill promotion (`get_skill`), and `activate_tools`. Nothing tells the model that it was hidden.
- Calling it anyway is rejected as `The tool '{name}' was not found.` The error does not mention Roles.
- A nested `run_workflow` or workflow tool keeps the same caller, so the child run uses the same Roles.

### Audit

`audit:` is optional and separate from `roles:`. Roles decide who may call the
tool. Audit records the call, and can hold it for a person to approve. Full
behaviour, email, the audit log, and retention: **BRA218**.

```yaml
audit:
  title: Send invoice to {{arguments.customer}}
  body: |
    Amount: {{arguments.amount}}
  requires-approval: yes          # yes or no; true and false are accepted
  approver-role: Finance          # optional tag role
  approver-email: finance@example.com   # optional; must be an org member
```

- Omit `audit:`, or leave it empty, and nothing is recorded.
- The block is honoured only on **Pro** and **Enterprise**. PAYG, and an organisation with no plan, never writes a row and never pauses.
- Without `requires-approval: yes`, the call is stored as Recorded and then runs.
- With `requires-approval: yes`, the call is stored as Pending, the tool does not run, and the run waits at AwaitingApproval until someone approves or declines.
- `title` and `body` are markdown rendered before the call. `{{arguments.key}}` is that call's arguments. `{{result.*}}` is empty. Unresolved tags are blank.
- `approver-role` emails every member who holds that tag role. `approver-email` emails that address only when it belongs to an organisation member. Either, both, or neither is valid.
- A simulation run writes nothing.

**API tool** (executed by calling an HTTP endpoint):

```yaml
api:
  method: POST                         # optional (maps to httpMethod)
  path: https://go.telosready.com/tool-api/add-ticket-comment   # REQUIRED (the webhook URL)
```

Write `{parameter-name}` in `api.path` to put that parameter in the URL
(see Parameters below). Relative paths on a connector work the same way
(`path: /v5/entities/{code}`).

The `api.path` host must satisfy the shared outbound allowlist in **BRA213**
(`allowed-callback-domains`) when that list is configured. `https` is required
outside Development; private and metadata IP ranges are always blocked.

**MCP tool** (invoked via an MCP server tool):

```yaml
mcp:
  tool: search                         # REQUIRED — MCP tool name on the server
  # Provide at least one outbound target (connector and/or direct URL / server):
  connector: my-mcp-connector          # optional — named connector (BRA209)
  server-url: https://mcp.example.com  # optional — direct MCP server URL
  server: my-mcp-server                # optional — legacy server label (still accepted)
```

A tool may use a connector, a direct `server-url` / `server`, or both. Connector
auth and URL resolution are in **BRA209**.

**System tool** (executed by an in-brain system tool, not an external call):

```yaml
system:
  tool: find_available_skills          # REQUIRED (the system tool name)
```

The schema system tools — which let a running brain inspect and edit its own
configuration-as-code files — are documented in BRA203. The inbox system tools —
list / get / update entries and tasks by **reference** (never UUID) — are
documented in BRA405. Run grading (`set_run_grading`) and skill grading
(`set_skill_grading`) are documented in BRA406; learning-eval authoring that
uses them is in BRA207. Skill success criteria (`get_skill_success_criteria`)
are documented in BRA411, and the skill file field is in BRA215. Image URL transcription
(`transcribe_image`) is documented in BRA412. Product feedback
(`send_feedback`) is documented in BRA420. The current local date and time
(`get_current_date_and_time`) is documented in BRA423. The unit-of-work tools —
add / list / get context and data, plus `list_uow_runs` and `get_uow_run` for
the unit of work's workflow runs (BRA633), all by **reference** on the run's
active unit of work — are documented in BRA407; `set_unit_of_work_grading` in
BRA207.

**Workflow tool** (routes to another workflow in the same brain):

```yaml
workflow:
  code: WF-ASK-QUESTION                # REQUIRED (the target workflow's code)
  # execution-mode: async              # optional — sync | async (see below)

parameters:
  - name: question                     # AI-facing name → {{input.question}}
    description: The question to answer.
    type: string
    required: true
```

The tool's `parameters` are resolved and passed into a fresh workflow-run for the
target workflow as template variables. Each resolved parameter is available in
the target workflow's Instructions as `{{input.<name>}}` (see **BRA204** §3.6).
Hardcoded `value:` params and `entity:`-bound params are included; `secret:`
params are never forwarded into a child prompt. The same values are not repeated
as the child run's user message — read them with `{{input.*}}`.

That child run uses its own `model` and `tools`. It starts under the calling
run's brain, client, and job. When the target workflow sets `entity` or
`unit-of-work` (**BRA217** §3a), the tool call's argument for that parameter
`name` supplies the value. A resolved parameter is used only when the caller
did not send that key. A value that does not match leaves the caller's client
and job in place. Whether this tool's result is the child's reply depends on
`execution-mode` below. The target workflow is normally `type: TOOL`. Nesting
is capped (depth 5).

### `execution-mode`

Optional, on a `workflow:` tool only. `sync` or `async`. Omit the key to keep
the caller default. Any other value fails deploy. Extract omits the key when
it is unset.

| Caller | Omitted | `sync` | `async` |
| --- | --- | --- | --- |
| MCP `tools/call` | Returns immediately | Waits, and the result is the child's reply | Returns immediately |
| A parent workflow, including `input-tools` | Waits, and the result is the child's reply | Waits, and the result is the child's reply | Returns immediately |

`run_workflow` has no tool file, so this key does not apply. It always waits.

A call that returns immediately puts `manage_tool_call` instructions in the
tool result, including the run id. Pass `run_id` as the GUID from that message.
When the caller is a bot, or a workflow under a bot, the text says the result
will be posted back to the bot. Every immediate return also says
`manage_tool_call` can abort the run or send it another message. Call it again
while the text says the run is still going. The finished answer is the child's
final reply. An MCP host may abort a `tools/call` that stays open too long, so
`sync` on a tool exposed through MCP is an override that can hit that limit.

On MCP `tools/call`, that `run_id` is the shell created for the call.
`tools/list` already includes `manage_tool_call`. The shell stays open
until the child finishes, and mode `response` then returns the child's reply.

On a parent workflow, that `run_id` is the child. `manage_tool_call` is
added for the rest of that run, so the workflow does not declare it. The
parent may finish while the child is still running. The kick-off text is the
parent's tool result and is not replaced when the child finishes.

`manage_tool_call` takes an optional `mode`. Omitted, or `response`, reads
the result. `message` sends `text` to that run and starts its next turn.
`abort` stops its current turn. A workflow may address only its own child.
An MCP caller may address any run in that brain. The full contract, including
bot runs, is **BRA403**. `send_to_user` is **BRA419**. `set_reminder` is **BRA422**.

`requires-approval` still pauses before the child starts (**BRA218**). After
approval, this setting applies. Public `/run/sync`, `/run/async`, and
`/run/bot` are a different choice (**BRA403**).

**Example — target workflow Instructions using the param:**

```markdown
# Instructions

Answer this question directly and concisely:

{{input.question}}
```

**Native tool** (a built-in capability of the LLM, e.g. web access):

```yaml
native:
  type: web_search                     # REQUIRED — capability key (web_search | web_fetch)
```

A native tool is enabled directly on the model and executed by the provider. Unlike every other type it makes no outbound call and takes **no `parameters`**. Add it to a workflow's `tools` list by `name`. Supported keys: `web_search`, `web_fetch`.

Claude, including `telosbrain/anthropic/…`, receives them as server tools. A Grok run (`xai/…` or `telosbrain/xai/…`) that lists `web_search` or `web_fetch` sends one server-side `web_search` tool on `POST /v1/responses`. xAI has no separate fetch tool, so `web_fetch` uses that same tool, which searches and browses pages. Grok runs that do not list either tool stay on Chat Completions and do not send it. Live Search (`search_parameters`) is not sent. OpenAI Chat Completions receives `web_search_options` only when the model is a search model. Other OpenAI models, and OpenRouter, Azure, and local runners, leave the tools off the request. They are not sent as functions.

## 3. Worked example: `web_search` and `web_fetch`

Native tools are authored like any other tool — as a tool group with one file per tool — then referenced from `brain-compose.yml` and enabled on the workflows that need them.

**Step 1 — Create the tool group manifest** (`tools/native/tools.yml`):

```yaml
name: Native tools
description: Provider-native (built-in) LLM capabilities such as web access.
tools:
  - web-search.yml
  - web-fetch.yml
```

**Step 2 — Create one file per native tool.** Each declares only `name`, `description`, and the `native` block — no `parameters`.

`tools/native/web-search.yml`:

```yaml
name: web_search
version: 1.0
description: >-
  Searches the web for up-to-date information and returns relevant results.
native:
  type: web_search
```

`tools/native/web-fetch.yml`:

```yaml
name: web_fetch
version: 1.0
description: >-
  Fetches the contents of a specific URL so the model can read the page.
native:
  type: web_fetch
```

**Step 3 — Register the group in `brain-compose.yml`** (unlisted files are not deployed):

```yaml
tools:
  - tools/native/tools.yml
```

**Step 4 — Enable the tools on any workflow that should use them**, by `name`:

```yaml
tools:
  - web_search
  - web_fetch
```

No endpoints, credentials, or MCP servers are involved — the capability is executed by the model provider itself.

---

## 4. Parameters

```yaml
parameters:
  - name: ticketReference              # REQUIRED — the AI-facing param name
    param: ticketReference             # optional — underlying key the call expects
                                       #   (defaults to `name`; legacy aliases:
                                       #    `api-param`, `targetKey`)
    description: >-                     # REQUIRED
      The ticket reference, e.g. "XXX037".
    type: string                       # outbound value type (see below)
    required: true                     # omit or false = optional; true = required
                                       #   in the LLM input schema

  # A parameter with a hardcoded `value` is FIXED and hidden from the LLM.
  # (legacy aliases: `api-value`, `apiValue`)
  - name: skillbooks
    param: skillbooks
    value: "ENG,OPS"                   # presence of `value` => not exposed to the LLM
    description: The skillbooks to search within.
    type: string

  # Use a non-string type when the target API expects a typed JSON value.
  # Agents always supply strings; the brain coerces them before dispatch.
  - name: order
    description: Sort order for the action.
    type: int
```

Key behaviour: a parameter is **exposed to the LLM only when it has no `value`,
`secret`, `entity`, `unitofwork` or `input`**. `header:` chooses where the
value is sent; it does not hide the parameter. Set `value` to pin a param
and hide it. `name` and `description` are required on every parameter.
Exposed descriptions follow **Descriptions** above.

#### Where a parameter is sent

`header:` and `{name}` in `api.path` choose **placement**. Everything else
joins the request payload; the HTTP method decides the shape.

| Declaration | Outbound placement | Exposed to the LLM? |
|---|---|---|
| `header: Header-Name` | HTTP request header `Header-Name` | Yes, unless also `secret` / `value` / `entity` / `unitofwork` / `input` |
| `{name}` or `{param}` in `api.path`, or `path:` on the parameter | URL path token | Yes, unless also `secret` / `value` / `entity` / `unitofwork` / `input` |
| Neither of the above, `method: GET` | Query string (`?key=value`, url-encoded) | Yes if exposed |
| Neither of the above, `POST` / `PUT` / `PATCH` / … | JSON body field | Yes if exposed |

`param:` (aliases `api-param`, `targetKey`) is the **wire key** — the header
name is `header:`, the query/body/path key defaults to `name` unless `param:`
overrides it. Do not set both `header:` and `path:` on the same parameter.

A connector (`api.connector:`) injects **that connector's auth** (OAuth
Bearer, API key, or caller JWT — **BRA209**) plus any connector
`request-defaults` and `oauth-captures` → `header:` values. Extra headers
(organisation or tenant id, `Accept`, API version) belong on the **connector**
when every tool needs them. Declare them on a single tool only when that
call is special. A tool-level `header:` / payload key overrides the
connector default with the same name. An `oauth-captures` `header:` owns
that header — a `request-defaults` entry for the same name is ignored. A
missing header secret or capture value fails the tool before the HTTP call
(**BRA209**). A request-default can bind `secret`, `value`, `entity`,
`unitofwork`, `user`, or `input` the same way as a tool parameter. With
none of those it is a model parameter on every `api` and `mcp` tool that
uses the connector, placed the same way as a tool parameter.

Putting a name in `.env` does nothing by itself. The value is used only when
a tool `secret:`, a connector `request-defaults` `secret:`, or a capture
`store:` names that variable, **and** the value has been uploaded (**BRA202**).

#### Model-supplied headers (`header:` with no variable)

A header is hidden only when `secret`, `entity`, `unitofwork`, `input`, or
`value` supplies it — the same rule as a body or query parameter. With none
of those, the model sees the parameter and the value it supplies is sent as
that header.

```yaml
parameters:
  - name: tenantId
    description: The Xero organisation to query.
    header: Xero-Tenant-Id
    required: true
```

#### Fixed headers (`header:` + `value:`)

Use a hidden header when the API wants a constant (not a model argument and
not a secret):

```yaml
parameters:
  - name: accept
    description: Request JSON instead of the provider default (often XML).
    header: Accept
    value: application/json
  - name: api-version
    description: Provider API version header.
    header: X-Api-Version
    value: "2"
```

#### Putting a parameter in the URL

Any parameter can go in the URL. Write `{name}` in `api.path` — or `{param}`
if you set `param:`. The value is filled in when the tool runs and is **not**
also sent as a query string (GET) or JSON field (POST).

```yaml
name: get_nzbn_entity
description: Gets an NZBN entity by number.
api:
  method: GET
  path: https://api.business.govt.nz/gateway/nzbn/v5/entities/{nzbn}
parameters:
  - name: nzbn
    description: The NZBN number.
    required: true
```

At run time `{nzbn}` becomes the value the model supplied, e.g.
`…/entities/9429052360992`.

You can use more than one placeholder, including on a connector-relative path:

```yaml
api:
  method: GET
  connector: nzbn
  path: /v5/entities/{nzbn}/directors/{directorId}
parameters:
  - name: nzbn
    description: The NZBN number.
    required: true
  - name: directorId
    description: The director to return.
    required: true
```

If the URL token must differ from the AI-facing name, set `param:` to the
token:

```yaml
api:
  method: GET
  path: https://api.example.com/entities/{nzbn}
parameters:
  - name: nzbn_number
    param: nzbn
    description: The NZBN number.
    required: true
```

Optional: write `path: nzbn` on the parameter (instead of `param: nzbn`) to
mark that it belongs in the URL. Do not set both `path:` and `header:` on the
same parameter.

This works for ordinary parameters and for `secret:`, `entity:`,
`unitofwork:`, `user:`, and `input:` parameters — put `{name}` or `{param}` in
`api.path` and the resolved value is placed there.

`required` is **false when omitted**. Set `required: true` for parameters the
model must supply (for example `url` on `transcribe_image`). Leave it off — or
set `required: false` — for optional parameters (for example `prompt`). The
flag is presented to the LLM in the tool input schema; the server does not
reject a missing argument at dispatch.

#### Parameter `type` (outbound coercion)

`type` declares the value type the brain places on the outbound request
(POST JSON body or GET query string). Agents always emit strings; the brain
converts the resolved value (model argument **or** hardcoded `value`) before
dispatch so typed APIs receive numbers, dates, or nested JSON rather than `"1"`
or a quoted array.

| `type`     | Coercion                                                         | Default |
| ---------- | ---------------------------------------------------------------- | ------- |
| `string`   | No-op — value stays a string                                     | yes (also when omitted) |
| `int`      | Parsed as an integer; strips `$`/`£`/`€`/… and commas; truncates decimals (`1.9`→`1`, `$1,234.99`→`1234`) |         |
| `decimal`  | Parsed with invariant culture (`.` as decimal separator); strips currency symbols (`$3.14`→`3.14`) |         |
| `date`     | Calendar date — multiple formats (see below)                     |         |
| `datetime` | Instant — multiple formats; emitted as UTC ISO-8601              |         |
| `json`     | Parsed as JSON. A stringified object or array is written as nested JSON, not a quoted string. Invalid JSON is a conversion error |         |

`json` parses the agent string and places the root element on the body, so
serialisation emits a nested array or object. A stringified Xero
`ManualJournals` array is sent as a JSON array. Invalid JSON uses the same
conversion error as the other types, and the HTTP call is not made.

**Date / datetime formats and timezones**

- Accepted date shapes include `yyyy-MM-dd`, `dd/MM/yyyy`, `MM/dd/yyyy`,
  `yyyy/MM/dd`, and dotted/dashed variants. Ambiguous values prefer **day-first**
  (British): `01/02/2026` → 1 February 2026.
- Accepted datetime shapes include ISO-8601 with `T` or a space, with optional
  fractional seconds, and with or without a `Z` / `±HH:MM` offset.
- When a datetime includes an explicit `Z` or offset, that instant is honoured.
- When a datetime has **no** timezone, it is interpreted in the brain's
  `TIMEZONE` environment variable (IANA id, e.g. `Pacific/Auckland`) — the same
  source as `{{now.local*}}`. If `TIMEZONE` is unset or unrecognised, UTC is used.
- Outbound `datetime` values are always serialised as UTC.
- If a `date` parameter is given a datetime string, the calendar date is taken
  in the brain timezone after resolving the instant (so a late UTC evening can
  become the next local day).

Parse failures return a clear tool error to the agent (e.g. could not convert
parameter `order` to type `int`) and the HTTP call is not made. Headers always
remain strings regardless of `type`. `required` is omitted/`false` by default
and is presented to the model only — the server does not reject a missing
argument at dispatch.

#### Injecting a secret / API key (api tools)

An `api` tool can authenticate to its endpoint by injecting a **stored brain
environment variable** — without the secret living in the schema. Three extra
fields drive this (all hide the parameter from the LLM):

```yaml
parameters:
  - name: authorization
    description: API key injected as the Authorization bearer token.
    header: Authorization              # send as this HTTP HEADER
    secret: ACME_API_KEY               # value = this brain env variable, decrypted at dispatch
    value: "Bearer {secret}"           # optional template; {secret} => the decrypted value
```

- `secret:` names a brain environment variable (uploaded from `.env`); its
  decrypted value is injected at dispatch. If the variable is not set, the
  parameter is omitted (logged and skipped), never sent as a placeholder.
  The HTTP call **still proceeds**. Downstream APIs that require that header
  typically return 401/403 — Brain does not fail the tool for a missing
  header secret.
- `value:` (with `secret:`) is a template where `{secret}` is replaced by the
  decrypted value; with no `value:`, the raw secret is injected as-is.
- `header:` chooses **where** the value goes:
  - **with** `header:` → sent as that named HTTP header;
  - **without** `header:` → sent in the request payload, i.e. the **query
    string** for a GET tool or the **JSON body** for a POST tool — unless
    `api.path` contains `{name}` or `{param}`, in which case it goes in the
    URL instead (see **Putting a parameter in the URL** above).
- Do not set both `header:` and `path:` on the same parameter.

Only `api` tools inject secrets — `mcp`/`system`/`workflow`/`native` tools make
no authenticated outbound HTTP call, so these fields have no effect there.

See **BRA202** for how environment variables are uploaded/encrypted, the
well-known provider key names, resolution order, and full worked examples
(header, query and body).

#### Binding a parameter to an entity variable

A parameter can pull its value from the **current entity's** stored data rather
than a secret, a hardcoded value or the model. Declare an `entity:` field naming
a variable key that the entity's type declares in `brain-compose.yml` (**BRA213**):

```yaml
parameters:
  - name: organisation_id
    description: The external organisation id for the current entity.
    param: organisationId              # underlying key the endpoint expects
    entity: organisationId             # inject the current entity's value for this variable
```

- `entity:` names an **entity variable key**. At dispatch the brain looks up the
  value for that key on the run's current entity (the entity the workflow run is
  scoped to) and injects it under `param` (the target key).
- Like `secret` and `value`, an `entity`-bound parameter is **hidden from the
  LLM**.
- `header:` still chooses placement: with `header:` the value is sent as that
  HTTP header; without it, it goes in the query string (GET) or JSON body
  (POST) — or in the URL if `api.path` contains `{name}` or `{param}`.
- **If the current entity has no value for the key** (or the run has no entity
  in scope), behaviour depends on `required`. An optional binding (`required`
  omitted or `false`) is **omitted** from the request and the call continues.
  A required binding (`required: true`) **fails the call** with a clear error
  rather than sending the field blank. Set the value via the Execution API
  (BRA402) so a required binding resolves.

`api` / `system` tools inject the bound value into the outbound call / executor
arguments. `workflow` tools expose it as `{{input.<name>}}`. The binding is
ignored by `native` tools (which take no parameters).

#### Binding a parameter to a unit-of-work variable

A parameter can equally pull its value from the **current unit of work's** stored
data. Declare a `unitofwork:` field naming a variable key that the unit of work's
type declares in `brain-compose.yml` (**BRA213**):

```yaml
parameters:
  - name: job_id
    description: The external job id for the current unit of work.
    param: jobId                       # underlying key the endpoint expects
    unitofwork: jobId                  # inject the current unit of work's value for this variable
```

- `unitofwork:` names a **unit-of-work variable key**. At dispatch the brain
  looks up the value for that key on the run's current unit of work (the unit of
  work the workflow run is scoped to) and injects it under `param`.
- The parameter is **hidden from the LLM**. `header:` still chooses placement
  (or put `{name}` / `{param}` in `api.path` to send it in the URL).
- **If the current unit of work has no value for the key** (or the run has no
  unit of work in scope), behaviour depends on `required`. An optional binding
  (`required` omitted or `false`) is **omitted** from the request and the call
  continues. A required binding (`required: true`) **fails the call** with a
  clear error rather than sending the field blank.
- A single tool may mix `entity:`- and `unitofwork:`-bound parameters; each
  resolves against its own scope.

#### Binding a parameter to a workflow input variable

A parameter can pull its value from the **current run's input bag** — the same
keys as `{{input.*}}` (Execution API `variables` plus workflow-tool /
`run_workflow` parameters). Declare an `input:` field naming that key:

```yaml
parameters:
  - name: userId
    description: Acting user id injected from this workflow run.
    param: userId
    input: userId
```

- `input:` names a key in the merged input bag (case-insensitive). At dispatch
  the brain injects that value under `param`.
- Like `entity` and `unitofwork`, an `input`-bound parameter is **hidden from
  the LLM**.
- **If the run has no value for the key** (or the value is blank), behaviour
  depends on `required`. An optional binding (`required` omitted or `false`)
  is **omitted** and the call continues. A required binding (`required: true`)
  **fails the call** with a clear error — it is not sent empty. Pass the key
  as an Execution API `variables` entry or as a workflow-tool / `run_workflow`
  parameter when the binding is required.
- Resolution order when several bindings are set on one parameter: `secret` →
  `entity` → `unitofwork` → `user` → `input` → hardcoded `value` → model argument.

#### Binding a parameter to an acting user's variable

A parameter can pull its value from the **acting brain user** (**BRA416**).
Declare a `user:` field naming that user's variable. `secret:` on the same
tool is still a brain environment variable.

```yaml
parameters:
  - name: authorization
    description: Bearer token for the JBOP API. Hidden from the model.
    header: Authorization
    secret: JBOP_API_KEY
    value: Bearer {secret}
  - name: jollyApiKey
    description: Acting user's Jolly API key. Hidden from the model.
    param: jollyApiKey
    user: jollyApiKey
```

- `user: id` injects the acting user's id. Any other name is that user's
  encrypted variable, decrypted at dispatch. The plaintext is not stored on
  the run and is not logged.
- The parameter is **hidden from the LLM**. `header:` still chooses placement.
- The acting user is the Execute API `userId` when the caller sent one, or the
  brain user linked to the MCP member. A run with no acting user has nothing
  to inject.
- **If there is no acting user, or that user has no value for the key**,
  behaviour depends on `required`. An optional binding (`required` omitted or
  `false`) is **omitted** and the call continues. A required binding
  (`required: true`) **fails the call**.
- `user:` is also forwarded into a workflow tool or `run_workflow` child as
  an input value. `secret:` is not.

#### End-to-end example: an authenticated API tool that uses a variable

Putting the group manifest and parameter rules together — a complete, authenticated API tool from scratch.

**Step 1 — Declare the secret in `.env`** (uploaded on deploy, encrypted at
rest; never commit the real file):

```bash
# .env  (next to brain-compose.yml)
ACME_API_KEY=sk_live_xxx
```

**Step 2 — Create the tool group manifest** (`tools/acme/tools.yml`):

```yaml
name: Acme
description: Tools for creating and reading Acme widgets.
tools:
  - create-widget.yml
```

**Step 3 — Define the tool** (`tools/acme/create-widget.yml`). One injected
secret (hidden from the LLM) plus one model-supplied parameter:

```yaml
name: create_widget
version: 1
description: Creates a widget in Acme via its HTTP API.
api:
  method: POST
  path: https://api.acme.example.com/widgets
parameters:
  # Injected secret — hidden from the model, sent as the Authorization header.
  - name: authorization
    description: Acme API key, injected as the Authorization bearer token.
    header: Authorization
    secret: ACME_API_KEY
    value: "Bearer {secret}"
  # Exposed — the model supplies this in the JSON body.
  - name: name
    description: The display name of the widget to create.
    type: string
    required: true
```

**Step 4 — Register the group in `brain-compose.yml`** (unlisted files are not
deployed):

```yaml
tools:
  - tools/acme/tools.yml
```

**Step 5 — Enable the tool on a workflow**, by `name`:

```yaml
tools:
  - create_widget
```

At run time, when the model calls `create_widget` with `{ "name": "Sprocket" }`,
the dispatched request is:

```
POST https://api.acme.example.com/widgets
Authorization: Bearer sk_live_xxx

{ "name": "Sprocket" }
```

To authenticate via a query parameter instead (a GET endpoint keyed by
`?api_key=…`), drop `header:` and set `method: GET` — see BRA202 §3.3.

---

## Tools in bash tool mode

In a `tool-mode: bash` workflow (**BRA424**) each tool is a command in `/bin`:

- Each model-visible parameter is a flag: `list_invoices --status PAID`. A JSON object works too: `--json '{"status":"PAID"}'`, or as JSON on stdin from a pipe or a here-document.
- `<tool> --help` shows the description and the flags. Secret, entity, unit-of-work, input, user and fixed parameters are never shown and cannot be set by a flag.
- Success is exit 0 with the result on stdout. An error is exit 1 with `tool_name: message` on stderr.
- `response-markdown` applies only when the output reaches the terminal unredirected; piped output stays raw. `error-markdown` always applies.
- `query-mode` tools keep their `jmes_query` flag. `jq` queries saved output; the supported subset is **BRA424**.
- Do not name a tool after a bash command (`ls`, `cat`, `grep`). Deploy rejects it for bash-mode workflows.

---

## JSON result queries

The brain runs JMESPath. The API returns the full JSON document. The API does not take the expression, does not evaluate it, and does not treat a blank expression as "return the whole document".

`native`, `system`, and `workflow` tools cannot set `query` or `query-mode`. Deploy rejects those keys. They do not apply to `manage_tool_call`.

Use one of these. Deploy rejects `query` and `query-mode` together.

| What you want | What you write | What a call with no expression returns |
| --- | --- | --- |
| The caller picks a different slice each time | `query-mode: jmespath` | The learned schema and how to query. Not the document. |
| Every call returns the same slice | `query:` with a fixed expression | That slice. The caller cannot pass an expression. |
| The caller sees the API body | Neither key | The body, unchanged. |

Which rows the API loads stays a real parameter. JMESPath runs on the JSON after the API responds. A salon filter such as `salon_references` still selects the rows. An expression such as `salons[?name=='Test Salon A'].name` does not.

### Caller-chosen slice (`query-mode`)

```yaml
name: get_salon_snapshot
description: >-
  Returns the snapshot JSON. Pass query to slice it. Omit query on the
  first call to learn the shape, then call again with an expression.
query-mode: jmespath
query-param: query
api:
  method: POST
  path: /api/brain/tools/get_salon_snapshot/
parameters:
  - name: from_date
    description: First period end, YYYY-MM-DD.
    type: date
    required: true
  - name: salon_references
    description: Comma-separated SalonReferences. Omit for every salon.
    required: false
```

`query-param` is the argument name the caller sees. It defaults to `jmes_query`. It must match `^[A-Za-z_][A-Za-z0-9_]{0,63}$` and must not match any declared parameter, including hidden bindings. The only `query-mode` value is `jmespath`.

Do these four things:

1. Leave the expression off `parameters:`. The brain adds it to the model schema and removes it before the HTTP call. A `parameters:` entry with the same name is a deploy error.
2. The API returns the full document. It has no `query` argument and no JMESPath library.
3. Say so in the tool `description`. Omit the argument to learn the shape. Pass an expression to get that slice as JSON. Do not say that a blank query returns the document.
4. Keep selection parameters. `salon_references` chooses which salons are loaded. `query` then slices the JSON.

A call that omits the argument, or sends only whitespace, is schema-first:

- A stored schema is returned and the API is not called, even when required parameters are missing.
- With no stored schema, the API is called (required parameters still apply) and the schema is returned.
- The word `schema` is a normal expression. It is not reserved.

An expression calls the API, runs on the full body, and returns `{"count", "result"}`. `count` is the number of rows when `result` is a list. `count` 0 and `result` `[]` means the filter matched nothing. `count` null and `result` null means no data. A single object or value has `count` 1. `response-markdown` does not run. An invalid expression is an error from the brain. The error includes the expression, the top-level keys, and the schema. The API does not validate the expression.

Every successful JSON response is merged into the stored schema. A non-JSON body skips the query and schema learning and returns the raw body. A schema-first call with no stored schema and a non-JSON body returns: `This tool's response is not JSON, so no schema can be built.`

The schema has no values. Types are joined with `|`. A `?` on a key means it is not always present. Arrays show one merged element shape. The reply includes `schema`, `schemaNote`, `valueNote`, and `howToQuery`. `valueNote` lists the number fields, and the text fields that look numeric, such as rates, percentages and sales. Compare those text fields with quotes. A number comparison against them matches nothing.

### Fixed slice (`query`)

```yaml
query: |
  salons[].{reference: reference, name: name}
```

This expression runs on every response. It is not a sample, not a test value, and not a caller argument. Do not write a caller's salon name into it.

Quote the expression. JMESPath uses `[?`, `|`, backticks, and single quotes, which break an unquoted YAML scalar. A block scalar (`|`) or a single-quoted scalar is safe. A single-quoted scalar cannot contain an apostrophe; double the apostrophe or use a block scalar.

An invalid expression fails deploy. It is compiled then, not on the first call.

`query` together with `selective-context` is rejected. Both choose fields, and selective-context paths refer to the original document. `query-param` without `query-mode` is rejected.

A baked result can feed `response-markdown`. Object fields are `result.<field>`. An array is `result.items` and `result.count`. A scalar is `result.value`. A missing field is blank. See BRA204 §3.5.

### Common mistake: the API takes its own query

For `get_salon_snapshot`, `query-mode: jmespath` with `query-param: query` is the whole implementation. The caller passes `query` as `salons[].name`. The brain strips it and slices the JSON.

Do not also give the API its own `query` parameter, where a blank value returns the whole document and an invalid expression is an API error. Do not treat an example such as `query: salons[?name=='Test Salon A'].name` as the tool's query. Through the brain that parameter never arrives, a blank call returns the schema rather than the snapshot, and a baked expression naming one salon would run on every call and is rejected beside `query-mode`.

### Limits

Expression 2000 characters, evaluation 2 seconds, output 100,000 characters. Over the output limit the call returns an error and does not return truncated JSON. Suggest a slice (`[:50]`) or fewer fields. A result of JSON null is the literal `null`.

### Cheat sheet

```yaml
# The caller writes the expression. It is not a parameter.
# The first call, with no query, returns the schema.
query-mode: jmespath
query-param: query

# Every call returns this slice. The caller cannot pass an expression.
query: |
  salons[].name

# Baked slice, then a table.
query: salons
response-markdown: |
  {{#result.items}}{{result.reference}},{{result.name}}
  {{/result.items}}
```

`get_schema_file` returns this skill. There is no separate JSON Schema for tool YAML; this file is the contract.

---
