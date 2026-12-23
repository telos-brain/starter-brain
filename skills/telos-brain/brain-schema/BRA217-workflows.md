---
name: Workflows
code: BRA217
version: 27
description: How to author workflow markdown — frontmatter, types, triggers,
  tools / available-tools, tool-mode (tools or bash), input-tools, LLM
  execution settings, queue-timeout, session timeout, external agent
  deployment, the MCP server URL for a type MCP workflow, and how a workflow
  tool's execution-mode decides whether this run waits. Load this when creating
  or editing a workflow, or when you need that workflow's MCP URL.
---

# Workflows

A workflow is a **single, self-contained markdown file**. The frontmatter is the
header and the wiring (tools + skills); the markdown body is the instructions.
The conventional path is `workflows/{code}.md`; grouping folders are allowed
(`workflows/jobs/{code}.md`) and `create_schema_file` creates them on the fly.
Overview and versioning: **BRA201**. Models: **BRA210**. Inbox trigger runtime:
**BRA404**. Learning-eval authoring: **BRA207**. Skill-declared tool promotion:
**BRA215**. Template tags: **BRA204**. Run variables / input-tools how-to:
**BRA409**.

```markdown
---
name: Review Blueprint                 # REQUIRED (workflow title)
code: WF-REVIEW                        # REQUIRED (unique workflow code)
description: Reviews a blueprint submission and posts findings to the ticket.  # optional
version: 1.1                           # optional (see **BRA201** versioning)
type: RUNNABLE                         # optional; one of TOOL | RUNNABLE | TRIGGERED | EVAL | SYSTEM | SIMULATION | COMPACTION | PLAYBOOK | ONBOARDING | MCP | AUDITREVIEW | UOWEVAL (default RUNNABLE)
# trigger: inbox:SKILL_UPDATE           # optional; TRIGGERED only — scalar or YAML list
# trigger: inbox:SKILL_UPDATE:low      # optional learning-mode qualifier: low|medium|high
# trigger: inbox:SKILL_UPDATE:high:10  # optional weight threshold (positive integer)
# trigger: inbox:*:high:10:SKILL_UPDATE  # optional routing-code filter after weight
# trigger: workflowrun:complete:high    # EVAL only — automatic, any subject workflow at high
# trigger: workflowrun:complete:WF-REVIEW:high  # EVAL only — automatic, one subject workflow + mode
# trigger:
#   - inbox:SKILL_UPDATE
#   - inbox:WORKFLOW_UPDATE:medium
# model: anthropic/claude-sonnet-5-5   # optional; provider/model (see BRA210)
# failover-workflow: WF-BACKUP         # optional; other workflow code in this brain (§2a)
# queue-timeout: 300                   # optional; seconds to wait for each hosted-model slot before the next model (§2b)
# tool-mode: bash                      # optional; tools (default) | bash: one bash tool, tools in /bin (BRA424)
# model: openai/gpt-4o                 # OpenAI
# model: telosbrain/xai/grok-4.6       # Telos-hosted Grok (brain credit, 2× xAI list)
# model: xai/grok-4.5                  # xAI / Grok (your key)
# deployment-type: elevenlabs_conversational_ai  # optional; project this workflow as an external agent
# elevenlabs-agent-id: agt_xxx         # optional; written back after first ElevenLabs create — omit on first deploy

# Injected tools — included in the LLM tool declarations for every turn.
# Referenced by tool NAME (the tool's `name`).
tools:
  - find_available_skills
  - get_skill
  - find_available_tools
  - activate_tools
  - add_ticket_comment

# Available tools — in the workflow's searchable permission envelope only.
# Surfaced via find_available_tools. Promoted for this run when activate_tools
# is called with their names, or when get_skill loads a skill that lists them
# under its own tools: field (see **BRA215** and **BRA415**). Not injected by
# default. Omit the key entirely when unused (existing workflows stay valid).
available-tools:
  - list_schema_files
  - get_schema_file
  - update_schema_file
  - create_skill
  - create_schema_file

# Pre-called tools — executed automatically at run startup before the
# AI's first turn. Parameter values support template tags (BRA204) such as
# {{input.*}} (from the Execution API `variables` map). Omit entirely when unused.
# input-tools:
#   - variable: widget_information
#     tool: get_widget_details
#     parameters:
#       widget_reference: "{{input.widget_reference}}"

# Skills referenced by CODE.
#  - injected-skills are inlined into the prompt at run time.
#  - available-skills can be loaded on demand at runtime via skill tools.
injected-skills:
  - EP101
available-skills:
  - OP201
---

# Instructions

1. Load the ticket details for the referenced blueprint submission.
2. Assess the blueprint against the embedded skill guidance.
3. Summarise the findings clearly, calling out any issues or risks.
4. Post the summary back to the ticket as a comment using `add_ticket_comment`.
```

Rules:

- `name` and `code` are required; the markdown **body must not be empty** (it's
  the instructions).
- `type` (case-insensitive) must be one of `TOOL`, `RUNNABLE`, `TRIGGERED`, `EVAL`, `SYSTEM`, `SIMULATION`, `COMPACTION`, `PLAYBOOK`, `ONBOARDING`, `MCP`, `AUDITREVIEW`, `UOWEVAL`;
  omitted defaults to `RUNNABLE`. `TOOL` = callable by another workflow (e.g. exposed via a `workflow` tool), `RUNNABLE` = executed manually, `TRIGGERED` = fired when an inbox `trigger` matches, `EVAL` = workflow-run learning eval (the **Run eval** button; `trigger` is automatic-only — **BRA207**), `SYSTEM` = never invoked directly; referenced by other workflows via `system-prompt-code` to supply the system prompt. `SIMULATION` = tool-response synthesis for simulation interception; the active workflow of this type (not a specific code) handles intercepted API/MCP tools on a simulation run. `COMPACTION` = context summariser for auto-compaction and the `compact_context` system tool; at most one active per brain. `PLAYBOOK` = the **Build Playbook** button; resolved by type, not by code; at most one active per brain. `ONBOARDING` = the **Answer questions** survey; resolved by type, not by code; at most one active per brain. `MCP` = publishable Brain MCP endpoint (URL below). `AUDITREVIEW` = optional advisory review of a pending tool-call approval (Pro/Enterprise, `requires-approval` tools only); the platform starts it when the approval is recorded, passes the record as `{{input.title}}`, `{{input.body}}`, `{{input.parameters}}`, `{{input.toolName}}`, `{{input.initiatingMember}}` and `{{input.runId}}`, and stores the final reply as the approval's Review. It never approves, declines, or edits the approval. Resolved by type; when more than one is active the lowest code wins. `UOWEVAL` = unit-of-work learning eval (the unit of work **Run eval** button and bulk eval; every active one runs; `trigger: unitofwork:complete` also runs it automatically when a unit of work completes — **BRA207**).
- Well-known `trigger` values include `inbox:<RoutingType>` / `inbox:*` (inbox
  learning loop), `unitofwork:complete` (unit-of-work learning eval), and
  `workflowrun:complete[:<workflow-code>|*][:<learning-mode>]` (workflow-run
  learning eval, **BRA207**).
- **Inbox triggers** (two stages — full rules in **BRA404**):
  - **Entry create:** `inbox:<RoutingType>` or `inbox:*` (optional
    `:low|medium|high` learning-mode qualifier, optional `:<weight-threshold>`
    positive integer, optional `:<routing-code>`) selects which `TRIGGERED`
    workflows get a `PENDING` inbox task when an entry is created. Qualifiers
    use `off < low < medium < high` (brain mode must meet or exceed the
    qualifier; unqualified inbox triggers always fire). A weight threshold
    fires only when the entry's `Weight` meets or exceeds that value; absent
    defaults to no weight gate. Weight is evaluated at entry creation only —
    clustering that later raises a source entry's weight does not re-fire that
    entry's triggers. A fifth-segment routing code (only valid after a weight
    threshold) matches that `RoutingType` exactly; omit it or use `*` to match
    all routing types.
  - **Task auto-run:** once a task exists, the **workflow linked on that task**
    is authoritative. If that workflow has an inbox trigger whose learning-mode
    qualifier, optional weight threshold, and optional fifth-segment routing
    code are satisfied (weight / routing are the parent entry's **current**
    values), the task auto-runs (`PENDING → RUNNING`); otherwise it moves to
    `AWAITING_APPROVAL`. The second-segment routing pattern is not re-checked
    at this stage. `trigger-mode` does **not** control inbox task approval.
    Apply-learning workflows that should only auto-run on a well-evidenced
    signal use `inbox:*:high:10` (canonical: `WF-INBOX-ENTRY-CONTEXT`); add
    `:<RoutingType>` when the workflow should handle only one routing code.
- For `type: EVAL`, `trigger` is **automatic only**. A `low|medium|high`
  qualifier enables automatic enqueue (`workflowrun:complete:high`, or
  `workflowrun:complete:WF-REVIEW:high`). Unqualified patterns and an omitted
  trigger never auto-run. The admin **Run eval** button is type-based — it
  shows on every evaluable run when an `EVAL` workflow exists, and ignores
  the trigger. `trigger-mode` is ignored for eval. A third segment that is
  `low|medium|high` is the learning-mode qualifier with an implicit `*`
  workflow filter; any other third segment is a workflow code. Use a YAML
  list for several automatic patterns (OR). Use `{{run.telemetry}}` (BRA204)
  for OTEL GenAI telemetry of the subject run. Full authoring guide:
  **BRA207**. Canonical example: `workflows/WF-EVAL-RUN.md`.
- `tools` (injected) and `available-tools` (searchable / promotable) reference
  tools by their `name`. `injected-skills` / `available-skills` reference skills
  by their `code`. These lists accept a single string or a list. Make sure the
  referenced names/codes exist.
- A workflow with only `tools` and no `available-tools` is unchanged — every
  listed tool is treated as injected.
- On deploy, `tools` become the workflow's injected tools and `available-tools`
  become the searchable pool. Extracting the schema writes those two lists back
  out.
- `input-tools` (optional) declares tools to call automatically at run
  startup. See **Pre-called tools** below.

A `workflow:` tool starts another workflow in this brain (**BRA214**). Omit
`execution-mode` and this run waits; the tool result is the child's reply.
`async` returns at once with `manage_tool_call` instructions, adds that
tool for the rest of this run, and this run may finish while the child is
still going. `run_workflow` always waits. A child whose parent chain reaches
a bot-mode run stays open after a successful turn so it can take another
message (**BRA403**). A child of a sync or async run still finishes.

## MCP server URL

A workflow with `type: MCP` is reached at:

```
https://mcp.telosbrain.com/{orgCode}/{instanceName}/{workflowCode}
```

The Management API does not return this URL. Build it from the fields below.
A trailing `/mcp` is the same server. Any other workflow type does not resolve.

| Segment | Management API |
| --- | --- |
| `orgCode` | `GET /brains/{instance}` → `orgCode`. The organisation email-integration public key (16–20 letters and digits). Created on the first brain read when the organisation has none. |
| `instanceName` | Same response → `instanceName`. The brain slug, not the display `name`. |
| `workflowCode` | `GET /brains/{instance}/workflows/{code}` → `code`, and `type` must be `MCP`. `GET /brains/{instance}/workflows/mcp` lists those workflows (`id`, `name`, `code`). `GET /brains/{instance}/workflows?type=MCP` returns the same workflows with the full workflow fields. |

Authentication is the Management API (**BRA301**). The MCP host is
`https://mcp.telosbrain.com`, separate from the Management API host.
Percent-encode each path segment.

### Short URL for a template workflow

When the brain is a live template, the same workflow is also reached without
the organisation code:

```
https://mcp.telosbrain.com/{instanceName}/{workflowCode}
```

A trailing `/mcp` is the same server. It resolves only when a live template
with that `instanceName` has an MCP workflow with that `workflowCode`;
otherwise it returns 404. Sign-in is Telos Brain (Clerk) only, on a combined
sign-in or sign-up screen. OpenID Connect is not used on this URL. At consent
the person's current organisation is used: an existing brain with that
`instanceName` is reused, or an Admin gets a copy of the template (the same
copy as Add Brain from a template). A person with no organisation sets one up
first. If more than one live template has that `instanceName` and the person
has no brain of that name, consent returns 409. The issued token works only on
this URL and only for the person's own brain. The organisation-coded URL above
is unchanged.

The workflow body is also returned by `get_workflow_instructions`. The tool
takes no parameters and reads the workflow it was called from. On an MCP
workflow that is the MCP workflow, so a client that only forwards the tool
list can still read the instructions. Inject the tool on that workflow.

## 1. Pre-called tools (`input-tools`)

Use `input-tools` when a workflow needs structured context fetched before the
model's first turn — for example loading a record by a reference passed in the
Execution API `variables` map. Full how-to (API + schema + worked example
`WF-INPUT-VARIABLES`): **BRA409**. Run-body field: **BRA403**.

```yaml
input-tools:
  - variable: widget_information
    tool: get_widget_details
    parameters:
      widget_reference: "{{input.widget_reference}}"
  - variable: entity_summary
    tool: get_entity_details
    parameters:
      entity_id: "{{input.entity_id}}"
```

| Field | Required | Meaning |
| ----- | -------- | ------- |
| `variable` | yes | Name under which the result is injected |
| `tool` | yes | Tool name (declared tool or system tool) |
| `parameters` | no | String map of argument values; supports `{{…}}` tags |

**Runtime behaviour**

1. After run `variables` are available as `{{input.*}}`, each entry runs in
   declaration order.
2. Parameter values are rendered as templates, then the named tool is called.
3. Successful results are injected as a user-role context block:

   ```xml
   <pre_called_tool name="widget_information">…tool result…</pre_called_tool>
   ```

4. On failure (tool missing, dispatch error, or exception) the run **continues**.
   A warning block is injected instead:

   ```xml
   <pre_called_tool name="widget_information" status="error">Tool call failed: …</pre_called_tool>
   ```

5. Results are capped at 200,000 characters (same limit as LLM-loop tool
   results). Extract omits the `input-tools` key entirely when there are no
   rows — never writes `input-tools: []`.
6. A workflow tool in this list follows its `execution-mode` (**BRA214**).
   Omitted, the pre-call waits for the child. `async` injects the poll
   instruction, and the child keeps running after this run has moved on.

**Worked example — API variables → pre-called tool**

Caller:

```json
POST /workflows/WF-WIDGET/run/sync
{
  "variables": { "widget_reference": "WID-001" }
}
```

Workflow frontmatter:

```yaml
input-tools:
  - variable: widget_information
    tool: get_widget_details
    parameters:
      widget_reference: "{{input.widget_reference}}"
```

The model sees `<pre_called_tool name="widget_information">…</pre_called_tool>`
before its first turn, with no extra LLM tool call required to fetch the widget.

## 2. Choosing a model (`model`, see **BRA210**)

Set `model` to one `provider/model-name`, or an ordered comma-separated list
of interchangeable models (e.g.
`local_1/Qwen/Qwen3.6-35B-A3B, openrouter/qwen/qwen3.6-35b-a3b`).
A single id is a list of one. Providers, codes, credentials, and stepping
are in **BRA210**. Bare names (no prefix) default to Anthropic.
When `model:` is set, that list is the whole run — a missing credential
skips that entry; the brain default is not appended.
Omit `model` to use the brain default list (`llm-model` /
`DEFAULT_LLM_MODEL` / Settings). If that is also unset, the run fails —
leftover cloud keys are not a silent default.

## 2a. Fail over to another workflow (`failover-workflow`)

`failover-workflow` names another workflow **code** in the same brain. It is not a model, and it is not a second run.

Use it when the backup work needs a different prompt, tools, or instructions. Interchangeable models belong on `model:` as a comma-separated list (**BRA210**). A single model is a list of one.

The rewrite runs only after that list is exhausted on the **first** LLM attempt, and only when no assistant turn with tokens has been stored. The same `runId` is kept. The original input message, variables, entity, unit of work, caller JWT, initiation method, and callback URL stay. Messages from the failed attempt are deleted. The failover workflow then starts from scratch, including its own `input-tools`. Side effects those original input-tools already had are not rolled back.

One hop. If the failover workflow's list is also exhausted, the run fails. A missing code, or a code that names this same workflow, fails the run. There is no fall-through to `DEFAULT_LLM_MODEL` or a leftover provider key.

Omit the key when unused. Extract never writes `null`.

## 2b. Waiting for a free model slot (`queue-timeout`)

`queue-timeout` is how many seconds this run stays queued for a free slot on a model the organisation hosts before it tries the next model in the `model:` list.

Set it on a workflow whose list includes a hosted model (Organisation Settings → LLM Models). Those models have a slot count: only that many runs can use the model at once. Each hosted model in the list gets its own wait. Omit the key to wait 120 seconds. Set `0` to leave a full model at once. The longest wait is 86400 seconds (24 hours). A value outside `0` to `86400` fails deploy.

When the wait ends with still no slot, the run uses the next model. When that hosted model is the last in the list, the run fails. A `failover-workflow` is used at once in that case. A later turn on an open chat or bot session that still has no slot fails that turn and leaves the session open, so the caller can send another message.

Cloud providers have no slot queue. Numbered `local_N` runners use the server slot wait in **BRA106** §8 and **BRA210** §3.

## 3. LLM execution settings (optional)

A workflow may declare fine-grained control over how the model call runs.
All fields below are **optional** and **kebab-case**; omit any of them to keep
its default. Omitted `thinking` does not send a reasoning field, so Grok keeps
its API default of `high`.

`max-turns` and `output-tokens` apply to every supported provider. `caching`
applies on providers that support prompt caching (Anthropic, xAI); OpenAI
ignores it. `thinking` and `thinking-effort` apply on every provider (see
**BRA210** §6). `thinking-budget` applies on Anthropic and on OpenRouter
`extended`; other providers have no thinking token budget. All three are
validated on deploy. `temperature` applies on every provider: omit it to keep
that provider's own default (the field is not sent). `top-p`, `top-k`, `min-p`,
and `presence-penalty` are the same kind of optional sampling control: omit a
field to leave it off the request. A set value is sent only to providers whose
API has that parameter (**BRA210** §6). `auto-compaction` applies
on every provider: Claude uses server-side `compact_20260112`; OpenAI / xAI run
the brain's `COMPACTION` workflow client-side when the prompt-token threshold is
reached.

```markdown
---
name: Chat
code: WF-CHAT
type: RUNNABLE
model: anthropic/claude-sonnet-5-5

auto-compaction: 100000        # off (default) | input-token trigger (Claude server-side; OpenAI/xAI client-side via COMPACTION workflow)
output-tokens: 2048, 4096, 16384  # 4096 (default) | ordered per-attempt output caps (Claude max_tokens); each value is the next retry when a turn stops at the cap
caching: automatic             # (default: hand-crafted per-block markers) | none (suppress all) | automatic (provider automatic prompt cache)
max-turns: 50                  # 10 (default) | tool-use loop cap in turns
thinking: adaptive             # none (default) | adaptive (model decides) | extended (manual budget) | effort (adaptive + explicit effort)
thinking-budget: 24000         # per-mode default | thinking token budget (extended budget_tokens, or adaptive/effort headroom over the output cap)
thinking-effort: low           # low (default for effort mode) | medium | high | xhigh | max | adaptive-thinking effort (cost lever)
temperature: 0.2               # omit to keep the provider default | number from 0 to 2 inclusive
top-p: 0.9                     # omit | number from 0 to 1 inclusive (sent on every provider)
top-k: 40                      # omit | whole number from 0 to 10000 (Claude, OpenRouter, local)
min-p: 0.05                    # omit | number from 0 to 1 inclusive (OpenRouter, local)
presence-penalty: -0.5         # omit | number from -2 to 2 inclusive (OpenAI, Azure, OpenRouter, local)
max-recursion-depth: 5         # 5 (default) | max nesting depth for recursive workflow invocations
max-runs-per-hour: 120         # 120 (default) | max executions of this workflow per rolling hour
queue-timeout: 300             # 120 (default) | seconds to stay queued for a free slot on each hosted model before the next model (§2b). 0 moves on at once
bash-timeout-seconds: 1800     # 600 (default) | tool-mode bash only: default timeout_seconds, 1 to 3600 (BRA424)
bash-max-output-chars: 40000   # 20000 (default) | tool-mode bash only: default max_output_chars (auto-spill threshold)
bash-max-output-ceiling: 50000 # 100000 (default) | tool-mode bash only: most max_output_chars a call may ask for (lower only)
---
```

| Field | Default when omitted | Accepted values |
| ----- | -------------------- | --------------- |
| `auto-compaction` | off (no compaction) | a positive integer (input-token trigger; Claude API enforces a 50000 minimum; OpenAI/xAI use the same threshold client-side) |
| `output-tokens` | `4096` (a single attempt) | a positive integer, or an ordered comma-separated list of positive integers (e.g. `2048, 4096, 16384`) |
| `caching` | hand-crafted per-block markers | `none` \| `automatic` |
| `max-turns` | `10` | a positive integer |
| `thinking` | `none` | `none` \| `adaptive` \| `extended` \| `effort` |
| `thinking-budget` | per-mode default (extended `10000`; adaptive/effort `0`, i.e. no headroom) | a positive integer of at least `1024` (tokens) |
| `thinking-effort` | `low` for `effort` mode; `adaptive` omits it (API default `high`) | `low` \| `medium` \| `high` \| `xhigh` \| `max` |
| `temperature` | omit the field; each provider keeps its own default | a number from `0` to `2` inclusive (for example `0.2` or `1`) |
| `top-p` | omit the field | a number from `0` to `1` inclusive, at most three decimal places |
| `top-k` | omit the field | a whole number from `0` to `10000` inclusive |
| `min-p` | omit the field | a number from `0` to `1` inclusive, at most three decimal places |
| `presence-penalty` | omit the field | a number from `-2` to `2` inclusive, at most two decimal places |
| `max-recursion-depth` | `5` | a positive integer |
| `max-runs-per-hour` | `120` | a positive integer |
| `queue-timeout` | `120` (seconds) | a whole number from `0` to `86400`. `0` leaves a full model at once. See §2b |
| `bash-timeout-seconds` | `600` | a whole number from `1` to `3600` (the system maximum timeout) |
| `bash-max-output-chars` | `20000` | a whole number from `1` to the workflow's output ceiling |
| `bash-max-output-ceiling` | `100000` | a whole number from `1` to `100000` (a workflow can only lower it) |

Notes:

- `output-tokens` is an ordered list of per-attempt output caps: the first value
  is the initial attempt and each subsequent value is used for the next retry, so
  the number of values is the number of attempts (a single value means no
  retries). A retry fires only when a turn stops with Claude's
  `stop_reason: "max_tokens"` and another cap remains. Every attempt is recorded
  as its own assistant turn in run telemetry (each with its `stop_reason`, the
  output cap it ran with, and its consumed tokens), so a three-cap list that keeps
  truncating leaves two truncated attempt rows before the final one. Failed
  attempts' tokens count towards the run totals because they were genuinely
  billed.
- `thinking: extended` uses a manual thinking budget — prefer `adaptive` or
  `effort` on newer models where a manual budget is not accepted.
- `thinking-budget` only applies when a thinking mode is on and is otherwise
  ignored. For `extended` it is the manual `budget_tokens` (default `10000`). For
  `adaptive` / `effort` it is headroom added on top of `output-tokens` and defaults
  to `0` — because max_tokens caps thinking + response combined, by default
  thinking shares the `output-tokens` budget with the reply; set `thinking-budget`
  to reserve extra room so a large amount of thinking cannot truncate the reply.
- `thinking-effort` is the real thinking-cost lever (Anthropic bills tokens
  actually generated, not `output-tokens`, which is only a ceiling). It applies to
  the `adaptive` / `effort` modes and is ignored otherwise. Lower effort thinks
  less — cheaper, faster, and prioritises the response; higher effort reasons more.
  The `effort` mode defaults to `low`; `adaptive` omits it so the mapped effort
  is `high`. Omitted `thinking` sends nothing, so Grok stays at its API default
  of `high` (**BRA210** §6). Prefer `adaptive` + `thinking-effort` over `extended`
  on newer models, where a manual `budget_tokens` is rejected. Only Anthropic and
  OpenRouter `extended` send `thinking-budget`. Elsewhere `extended` maps to
  effort `high`.
- `caching` / `thinking` / `thinking-budget` / `thinking-effort` / `temperature` /
  `top-p` / `top-k` / `min-p` / `presence-penalty` are validated on deploy; an
  invalid value is a hard error.
- `temperature` is sent on every model call for that workflow when set, and
  omitted entirely when unset. Do not rely on a platform default being written
  into the request. Nested `run_workflow` children use their own workflow and
  do not inherit the parent's temperature. Claude accepts `0`–`1` and may
  reject a higher value at the API. Claude thinking may require temperature
  to be omitted or set to `1`; combining another value with
  `thinking` may fail at Anthropic. The field is still sent.
- `top-p`, `top-k`, `min-p`, and `presence-penalty` follow the same omit-when-unset
  rule, and `0` is a real value that is sent. They are not inherited by nested
  `run_workflow` children. A set value is included on a provider request only
  when that API has the parameter; otherwise it is left off that call and still
  stored, shown, and reported in telemetry. See **BRA210** §6. Claude 4.7 and
  later may reject non-default `top_p` / `top_k` at the API; the fields are
  still sent. A local runner that rejects an unknown sampling field may fail
  the call.
- `max-recursion-depth` caps how deep workflows may nest via `run_workflow` or
  workflow-typed tools. Depth starts at `1` for a top-level run and increments by
  `1` for each nested invocation. An invocation that would exceed the cap is
  refused before a child run is created.
- `max-runs-per-hour` caps how many times this workflow may execute in a rolling
  one-hour window. High-frequency system workflows (for example `WF-EVAL`) should
  set an elevated value so they are not throttled under load. Omit the field to
  use the default of `120`.
- `bash-timeout-seconds`, `bash-max-output-chars` and `bash-max-output-ceiling`
  apply only to `tool-mode: bash` (**BRA424**). They set the default
  `timeout_seconds`, the default `max_output_chars` (output over it is saved
  to `/_output/N.txt`) and the most `max_output_chars` one call may ask for. The
  bash tool's description shows the workflow's values. The maximum timeout of
  3,600 seconds is set by the system and cannot be changed per workflow, and the
  output ceiling can only be lowered. A value out of range fails the deploy.
  Lowering `bash-max-output-chars` means more outputs are saved to
  `/_output/N.txt` with a preview.

## 3a. Entity and unit-of-work scope (`entity`, `unit-of-work`)

Optional. These fields choose the client and job for the run from an incoming
value, before the instructions are rendered. Omit both and an Execution API
run stores `entity_id` / `unit_of_work_id` as supplied. An MCP `tools/call`
with neither field stays unscoped.

```yaml
entity: clients:slug:slug
unit-of-work: jobs:reference:reference
```

Each value is `type-code:parameter-name:match-key`. Two parts are allowed
(`clients:entityId`); the match key then defaults to `id`.

| Part | Meaning |
| ---- | ------- |
| `type-code` | Entity type or unit-of-work type code on this brain |
| `parameter-name` | Incoming key. The match is case-sensitive |
| `match-key` | `id` matches the entity id or unit-of-work id. Any other key, including `reference`, is an entity variable or unit-of-work variable. The built-in 8-character reference is not matched. Names are not used |

`entity: clients:slug:slug` reads a parameter named `slug` and selects the
`clients` entity whose variable `slug` equals that value.

**Where the parameter is read**

| Start | Parameter source |
| ----- | ---------------- |
| Execution API | `variables` |
| MCP `tools/call` | Tool-call arguments. They are not copied into the run's variables |
| `run_workflow` | Tool arguments overlaid on the parent run's variables. The same key uses the tool argument |
| `workflow:` tool | The tool call's arguments, keyed by parameter `name`. A resolved parameter fills a key the caller did not send. When the caller sent the key, that argument is the value |
| Heartbeat successor | The completed run's client and job. These fields are not read |

The client is resolved first. The job is then resolved only among that
client's jobs. When several match, the earliest created wins. A malformed
value fails deploy. An unknown type code matches nothing at run time.

A workflow that sets `entity:` or `unit-of-work:` fails when the caller
supplies a non-blank identifier and it does not resolve. No run is created.
A missing or blank parameter does not fail. Set `fail-if-no-match: false`
to keep the miss policy: the id is left unset at the top level, and a nested
child keeps the parent's id.

```yaml
fail-if-no-match: false
```

On an Execution API or MCP start, a supplied miss fails the run. With
`fail-if-no-match: false`, a missing, blank, or unmatched value leaves that
id unset. A caller-supplied id is not used for a side that has YAML.

On `run_workflow` or a `workflow:` tool, the child starts from the parent's
client and job. A match replaces the client, then the job. Omitting the
entity argument inherits the parent's entity and still resolves the job
among that entity's jobs. A supplied identifier that misses fails the child
and does not keep the parent's ids. With `fail-if-no-match: false`, a
missing, blank, or unmatched value keeps the parent's id. If the client
misses under that opt-out, the job YAML is not read and the parent's job
stays. If the client matches and the job misses, the parent's job stays
only when it belongs to that client.

A lookup that fails because the store is unavailable is not a miss. The
call fails as an unexpected error so the caller can retry. `{{#if entity}}`
and `{{#if unitOfWork}}` are false when that scope did not resolve.

These keys do not read an inbox entry. An inbox task that should keep the
entry's entity uses `scope` below, not `entity`.

## 3b. Inbox task scope (`scope`)

An inbox task run is brain-scoped unless its workflow opts in. Set this on the
one workflow that should see the entity blueprint. That is usually
`WF-REVIEW-BLUEPRINT`. Leave it off every other task on the same entry.

```yaml
scope: inherit-entry
```

The only accepted value is `inherit-entry`. Anything else fails deploy. Omit
the key and the task stays brain-scoped.

What the engine does:

1. `create_inbox_entry` stores the entity id and unit-of-work id already on the
   run that calls it. `entity_name` and `unit_of_work_name` stay labels. A name
   is never looked up, so two entities with the same name cannot be mixed up.
2. When the task runs, a workflow with `scope: inherit-entry` copies those ids
   onto the run. Blueprint tools then use the same tiers as any other scoped
   run. A unit-of-work blueprint for that type wins if one exists. Otherwise an
   entity blueprint for the entity's type. Otherwise the brain blueprints.
3. If the workflow opts in and the entry has no entity id, the task stays
   brain-scoped. That covers an older entry, and a creating run that was itself
   brain-scoped. The server logs a warning that names the entry and the task.
4. The run records where the scope came from. `inherited-entry` means the ids
   were copied. `none` means the task stayed brain-scoped. On the run page this
   shows as "Inherited from the inbox entry" or "Brain-scoped". Other runs leave
   the field empty.
5. Opting in does not write a blueprint entry. If that tier has more than one
   blueprint, `add_blueprint_entry` still needs `blueprint` (a code or a title).

Do not also set `entity` or `unit-of-work` on a workflow that uses
`scope: inherit-entry`. The inherited ids are the ones the run keeps.

Example. The brain has an entity type `projects`, a blueprint `projects` with
`scope: entity:projects`, and brain blueprints `company` and `memory`. The
review task is:

```markdown
---
name: Review blueprint
code: WF-REVIEW-BLUEPRINT
type: TRIGGERED
trigger: inbox:MEMORY_UPDATE
scope: inherit-entry
tools:
  - add_blueprint_entry
  - search_blueprint_entries
---
```

Complete a unit of work on a project. The eval run is already scoped to that
project, and `create_inbox_entry` stores the project id on the inbox entry.
The `WF-REVIEW-BLUEPRINT` task then sees the `projects` blueprint. A second
task workflow on the same entry, without `scope`, still sees only `company`
and `memory`.

If the entry shows `EntityName: Security` but has no entity id, the review task
still sees only `company` and `memory`. Check the warning, then re-run the eval
from a scoped run so the entry is created with an id. Renaming the entry does
not fix it.

## 4. Chat session settings (optional)

A workflow run started synchronously (`POST /workflows/{code}/run/sync`, see
BRA403) is left open as a **chat session** the caller can continue turn by turn.
`session-timeout` controls how long an open session may sit idle before it is
automatically closed. It is **optional** and **kebab-case**.

```markdown
---
name: Chat
code: WF-CHAT
type: RUNNABLE

session-timeout: 15            # 30 (default) | minutes an open chat session may idle before it auto-closes
---
```

| Field | Default when omitted | Accepted values |
| ----- | -------------------- | --------------- |
| `session-timeout` | `30` (minutes) | a positive integer (minutes) |

Notes:

- The timeout is measured from the end of the most recent turn and re-armed on
  every continuation, so an actively used session never times out; only an
  abandoned one is swept closed.
- Closing a session (by timeout or an explicit `complete`) transitions the run to
  `Completed`, at which point it becomes eligible for evaluation. An open session
  is not evaluated.

## 5. External agent deployment (optional)

A workflow may declare itself as a **deployable external agent**. These fields
are **optional** and **kebab-case**. Omit both keys for a normal Brain-only
workflow. Full connector authoring: **BRA209**.

```markdown
---
name: Voice agent
code: WF-VOICE
type: RUNNABLE
deployment-type: elevenlabs_conversational_ai
# elevenlabs-agent-id: agt_xxx   # omit on first deploy; extract after create
---
```

| Field | Default when omitted | Accepted values |
| ----- | -------------------- | --------------- |
| `deployment-type` | none (Brain-only) | free text; first convention value is `elevenlabs_conversational_ai` |
| `elevenlabs-agent-id` | none | the `agent_id` returned by ElevenLabs after first create |

Notes:

- `deployment-type` is free text, not a fixed list. The value
  `elevenlabs_conversational_ai` is what triggers the ElevenLabs deployment.
- The brain must have **one** connector with `type: elevenlabs` (BRA209). The
  deploy uses the `api-key` parameter's `secret:` when set, otherwise
  `CONNECTOR_{connectorId}_CLIENT_SECRET`, as the `xi-api-key`.
- On first deploy, omit `elevenlabs-agent-id`. The deploy `POST`s
  `/v1/convai/agents/create` and writes the returned id back on the workflow.
  Run `brain extract` afterwards so the id is in the YAML; later deploys
  `PATCH` the existing agent.
- A later YAML deploy that omits `elevenlabs-agent-id` will clear the stored
  id.
- Injected skill codes are resolved to full markdown at deploy time and
  appended to the instructions sent to ElevenLabs — ElevenLabs has no Telos
  skill codes.
- Omit both keys entirely when unused — never write `null` or empty string.

---
