---
name: "Workflow run variables & pre-called input-tools"
code: BRA409
version: 8
description: How harness apps pass string variables into a workflow run via the
  Execution API, or as X-Telos-Input-* headers on an MCP call. Those values
  surface as {{input.*}} template tags. Workflows can declare input-tools to
  call tools automatically at startup using those variables. Companion to
  BRA403 (run endpoints), BRA204 (input scope), and BRA217 (YAML schema).
---

# Workflow run variables & pre-called input-tools

This skill is the practical guide for **parameterising a workflow at run time**
from outside the brain schema:

1. Pass a `variables` map on the Execution API run body, or the same keys as
   `X-Telos-Input-{key}` headers on an MCP call.
2. Read those values in Instructions (and elsewhere) as `{{input.<key>}}`.
3. Optionally declare `input-tools` so tools run **before** the AI's first turn,
   with parameters filled from those same `{{input.*}}` tags.

See **BRA403** for the full run-endpoint contract, **BRA204** §3.6 for the
`input` scope taxonomy, and **BRA217** for the YAML field reference.

---

## 1. Mental model

```
Harness app
  └─ POST /workflows/{code}/run/sync|async
       body.variables  →  the run's variables (JSON)
                              ↓
                     Template `input` scope
                              ↓
              ┌───────────────┴───────────────┐
              │                               │
     {{input.key}} in                 input-tools parameters
     Instructions / prompts           "{{input.key}}" → tool call  
                                              ↓
                                   <pre_called_tool name="…">
                                   injected before first LLM turn
```

- **Variables** are caller-owned string key/value pairs for one run.
- They are **not** entity variables (BRA402), environment secrets (BRA202), or
  workflow-tool parameters (those are a separate source that merges into the
  same `input` bag — see BRA204 §3.6).
- `variables` is optional. Omit it and the run has no variables.

---

## 2. Passing variables via the Execution API

Both sync and async endpoints accept the same optional field:

```json
{
  "inputMessage": "Produce the briefing.",
  "variables": {
    "topic": "Telos Brain Execution API",
    "seed_question": "What is the Execution API used for in one sentence?"
  }
}
```

| Rule | Detail |
| --- | --- |
| Types | Keys and values are **strings** only — no coercion at the API boundary |
| Optional | Omit the field, pass `null`, or pass `{}` → no variables stored |
| Persistence | Non-empty maps are stored on the run before it starts |
| Nested runs | Parent variables propagate into `run_workflow` / workflow-tool children |
| Missing keys | `{{input.missing}}` renders blank — never an error |

### Sync example

```http
POST /workflows/WF-INPUT-VARIABLES/run/sync
Authorization: Bearer {brainApiKey}
Content-Type: application/json

{
  "inputMessage": "Produce the briefing.",
  "variables": {
    "topic": "Telos Brain Execution API",
    "seed_question": "What is the Execution API used for in one sentence?"
  }
}
```

### Async example

```http
POST /workflows/WF-INPUT-VARIABLES/run/async
Authorization: Bearer {brainApiKey}
Content-Type: application/json

{
  "variables": {
    "topic": "Telos Brain Execution API",
    "seed_question": "What is the Execution API used for in one sentence?"
  },
  "callbackUrl": "https://app.example.com/brain/callbacks/run-complete"
}
```

On the async path the same `variables` object is stored on the run before
execution starts — pass them on the request body only. `callbackUrl` is not a
variable: when the run finishes, the engine POSTs the result JSON to that URL
(see **BRA403**).

### MCP calls

An MCP `tools/call` has no `variables` field. Send each input param as its own
request header. The name is `X-Telos-Input-` plus the same key you would put
in the API `variables` object. The value is the string.

```http
POST /mcp
Authorization: Bearer tbk_…
X-Telos-Input-topic: Telos Brain Execution API
X-Telos-Input-seed_question: What is the Execution API used for in one sentence?
Content-Type: application/json
```

| Rule | Detail |
| --- | --- |
| Same bag | These headers are stored on the run as variables and read as `{{input.<key>}}`, including by nested workflow tools and `input:` bindings |
| Overlay | A header replaces a membership variable with the same key. Keys the call does not send stay |
| Ignored | `Authorization`, `X-Telos-Api-Key`, and any header that does not start with `X-Telos-Input-`. A blank value is ignored |
| Not arguments | A header does not become a tool argument. The model still supplies those |
| API-key scope | When the call authenticates with an organisation API key, `X-Telos-Input-entity_id`, `X-Telos-Input-unitofwork_id`, and `X-Telos-Input-user_id` also set the run's entity, unit of work, and acting user. Each value is a guid. `user_id` must already be a user of this brain. A value that is not a guid, or a user that is not on this brain, fails the tool call and creates no run. The same three values are still `{{input.*}}` |
| OAuth | With an OAuth token those three headers stay input params. They do not change the entity, unit of work, or acting user. The token's entity and the member's brain user still decide the scope |

---

## 3. Using variables in workflow Instructions

Once passed, every key is available as `{{input.<key>}}` anywhere templates
are rendered (Instructions, system-prompt workflow body, tool response /
error markdown, and `input-tools` parameter strings).

```markdown
# Instructions

Topic from the caller: **{{input.topic}}**

Write a short briefing on that topic.
```

Tips:

- Prefer stable, snake_case or kebab-free keys (`widget_reference`, `topic`).
- Document expected keys in the workflow `description` so harness authors know
  what to send.
- Combine with other scopes as usual (`{{entity.name}}`, `{{#unitOfWork.context}}`, …).

---

## 4. Declaring `input-tools` to pre-call tools

When the model should start with **already-fetched** context (instead of spending
a turn calling a tool), declare an `input-tools` block in the workflow
frontmatter:

```yaml
---
name: Input Variables Demo
code: WF-INPUT-VARIABLES
type: RUNNABLE
tools:
  - ask_question
input-tools:
  - variable: seed_answer
    tool: ask_question
    parameters:
      question: "{{input.seed_question}}"
---
```

| Field | Required | Meaning |
| --- | --- | --- |
| `variable` | yes | Injection name — becomes the `name` attribute on the result block |
| `tool` | yes | Declared tool name or system tool name |
| `parameters` | no | String map; values may include `{{…}}` tags (including `{{input.*}}`) |

### Runtime sequence

1. API `variables` are loaded into the template `input` scope.
2. Each `input-tools` entry runs in declaration order.
3. Parameter values are template-rendered, then the named tool is called.
4. Results are injected as a user-role context message **before** the first
   model turn:

   ```xml
   <pre_called_tool name="seed_answer">…tool result text…</pre_called_tool>
   ```

5. On failure, the run **continues** with a warning block:

   ```xml
   <pre_called_tool name="seed_answer" status="error">Tool call failed: …</pre_called_tool>
   ```

6. Results are capped at 200,000 characters (same limit as LLM-loop tool results).

Extract omits the `input-tools` key entirely when there are no rows — never
writes `input-tools: []`.

### Choosing tools for `input-tools`

- The tool must be routable by name (declared tool or system tool).
- Prefer cheap, deterministic tools for pre-calls; nested workflow tools (e.g.
  `ask_question`) work but start a full child run. They wait for that child
  unless the tool sets `execution-mode: async` (**BRA214**). Async stores the
  poll instruction as this pre-call's result, and the child keeps running
  after the parent has moved on.
- List tools the AI may still call mid-run under `tools:` / `available-tools:`
  as usual — `input-tools` does not replace that permission envelope.

---

## 5. End-to-end worked example

**Workflow** — `workflows/WF-INPUT-VARIABLES.md` (deployed in this brain schema):

1. Caller sends `topic` and `seed_question` in `variables`.
2. `input-tools` pre-calls `ask_question` with `question: "{{input.seed_question}}"`.
3. Instructions read `{{input.topic}}` and use the injected
   `<pre_called_tool name="seed_answer">` block to write a short briefing.

**Harness call:**

```bash
curl -sS -X POST "$TELOS_API_URL/workflows/WF-INPUT-VARIABLES/run/sync" \
  -H "Authorization: Bearer $BRAIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputMessage": "Produce the briefing.",
    "variables": {
      "topic": "Telos Brain Execution API",
      "seed_question": "What is the Execution API used for in one sentence?"
    }
  }'
```

**What the model sees (simplified):**

1. System prompt (if configured)
2. Invoking Instructions (with `{{input.topic}}` already resolved)
3. `<pre_called_tool name="seed_answer">…</pre_called_tool>`
4. User message: `Produce the briefing.`

---

## 6. Related skills & examples

| Resource | Role |
| --- | --- |
| **BRA403** | Run endpoints; `variables` on the shared request body |
| **BRA204** §3.6 | `input` scope taxonomy (API variables + tool params) |
| **BRA217** | YAML `input-tools` schema reference |
| `WF-INPUT-VARIABLES` | Live example workflow in `workflows/` |
| `WF-ASK-QUESTION` | Child workflow used by the `ask_question` tool (`{{input.question}}`) |
