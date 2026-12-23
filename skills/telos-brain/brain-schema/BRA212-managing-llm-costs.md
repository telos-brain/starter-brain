---
name: Managing LLM Costs
code: BRA212
version: 16
description: How to keep LLM spend down in a Telos Brain — aim for 80% cache
  reads (or turn on automatic caching), convert JSON tool data to markdown or
  CSV, treat tool definitions as mini-skills to cut retries, compact older
  context, pick a cheaper model (Grok), enforce token budgets plus daily spend
  and run/turn caps, and use progressive disclosure so the agent discovers
  skills and tools as needed. Use when authoring or reviewing workflows, tools,
  or brain-compose.yml for cost, tokens, cache, compaction, or model choice.
tools:
  - list_schema_files
  - get_schema_file
  - update_schema_file
---

# Managing LLM Costs

Tokens are an allocation, not an entitlement (**BRA105**). The schema is how
you enforce that: workflow frontmatter, tool YAML, and `brain-compose.yml`.
Seven levers do most of the work. Apply them together — a cheap model with
uncached, JSON-heavy, retry-prone tools still burns money.

Measure after you change something. For a daily chart of one Brain (LLM cost,
brain-minute cost, tokens, minutes, embeddings), call the Management API cost
series (**BRA302**). Run telemetry (**BRA403**) reports
input tokens, output tokens, cache-read tokens, cache-write tokens, turns
used and the turn cap, and the run's LLM cost (`costUsd` on an exported
run). For OpenRouter, that cost is the sum of billed `usage.cost`
when every token-bearing message has one; otherwise it uses the organisation
price list and is unset when that list has no row for the model. Spend limits only
accumulate when prices exist (or the provider reported a billed cost).

---

## 1. Aim for 80% cache reads (or at least turn on automatic caching)

Cache-read tokens are billed at a small fraction of uncached input. Cache
*writes* cost more than a normal input token. The first turn of a run creates
the cache; later turns should *read* it. **Aim for 80% of prompt tokens to be
cache reads** on multi-turn workflows:

```
cache_read / (input + cache_read + cache_creation) ≥ 0.80
```

Those fields are the BRA403 span attributes `gen_ai.usage.input_tokens`,
`cache_read_input_tokens`, and `cache_creation_input_tokens`.

### Schema

On every multi-turn / conversational workflow, set:

```yaml
caching: automatic
```

| `caching` value | Behaviour |
|---|---|
| `automatic` | Provider automatic prompt cache. **Use this.** |
| omitted | Per-block `cache_control` markers placed by the platform |
| `none` | Suppress all cache markers — only for short, one-shot jobs (e.g. `WF-COMPACT`) |

Applied on Anthropic and xAI; OpenAI ignores it (**BRA210** §6).

- **Claude:** top-level `cache_control` — the API places the breakpoint.
  `caching: automatic` is required; omitted uses per-block markers instead.
- **xAI / Grok:** the API caches by itself. Later turns of the same run stay
  tied to that run unless `caching: none`. Without that tie a follow-up
  often pays full input price. Later turns append to the previous messages
  and send the previous reasoning back. See
  [What Breaks Caching](https://docs.x.ai/developers/advanced-api-usage/prompt-caching/multi-turn).

### How to actually hit 80%

The cache prefix must be **byte-stable** across turns of the same run:

- Keep `system-prompt-code`, `tools`, and `injected-skills` fixed. Changing
  any of them busts the prefix and forces a cache write.
- Prefer `available-skills` / `available-tools` over stuffing the prefix
  (see §7). Discovery tools load depth on demand; the prefix stays small
  and stable.
- Fetch structured context with `input-tools` (**BRA217**) rather than
  rewriting the system prompt per run. Pre-called results land in a user
  block *after* the cacheable prefix.
- Reuse chat sessions (`POST /workflows/{code}/run/sync`, then continue the
  same run — **BRA403**). A new run starts a new cache.
- Do not set `caching: none` on chat or agentic loops.
- Put volatility last: the latest user message and fresh tool results. The
  platform already orders messages for cache; do not fight that by
  injecting changing text into the system prompt.

If cache-read share stays low after `caching: automatic`, the prefix is
churning — look at injected skills, tool lists, and per-run system text
before blaming the provider.

---

## 2. Convert JSON data to markdown or csv

JSON is expensive in context: braces, quotes, and repeated keys are billed
on the turn they arrive *and* on every later turn they remain in history.
These APIs are for an LLM, not a SPA (**BRA211**).

### Host tool APIs (preferred)

Return the shape the model should see:

| Payload | Format |
|---|---|
| A list of records | **CSV** (header row + one row per item). References, not UUIDs. |
| A single detailed object | **Markdown** (headings, labelled fields, short prose). |
| An error | One or two sentences, plus the skill code to load. |

Do not default to JSON “because it is an API”.

```
# List — CSV
US1,Jane Chen,jane@acme.com,Director
US2,Sam Reid,sam@acme.com,Engineer

# Detail — markdown
## Ticket TK41
**Status:** Open
**Owner:** US1
```

### Tool `response-markdown` (when the API still returns JSON)

Declared tools can reshape the JSON body before the model sees it
(**BRA204** §3.5). Use YAML block scalars. Dots walk nested objects and
`{{#result.items}}` loops arrays. A missing field is a silent blank:

```yaml
name: list_widgets
description: >-
  Lists widgets for the current entity as a compact table. Use when you
  need names and references, not a full dump.
api:
  method: GET
  path: https://api.example.com/widgets
parameters:
  - name: organisation_id
    param: organisationId
    entity: organisationId
    description: Injected organisation id — hidden from the model.
response-markdown: |
  | Reference | Name | Status |
  |---|---|---|
  | {{result.reference}} | {{result.name}} | {{result.status}} |
error-markdown: |
  Could not list widgets: {{result.error}}

  Load **BRA214** if the call shape looks wrong. Do not retry with a
  different parameter name.
```

Rules:

- Omit `response-markdown` / `error-markdown` only when the HTTP body is
  already markdown or CSV.
- Never echo the raw JSON blob “for completeness”.
- `input-tools` results also sit in context and are capped at 200,000
  characters — format those payloads the same way, or the first turn is
  already bloated.
- A document the caller slices differently each time uses `query-mode` on
  the tool (**BRA214**). The API still returns the full JSON. It does not
  grow a `query` parameter, and a blank expression does not mean "return
  the document". The brain returns the learned schema when the caller
  omits the expression.

---

## 3. Improve tool definitions to reduce failures/retries

**Tool definitions are mini-skills.** They sit in the system prompt (and
therefore in the cache prefix). Prefer fixing the tool YAML — description,
parameter names/descriptions, `response-markdown`, `error-markdown` — over
teaching the tool only in a skill (**BRA105**, **BRA214**).

Every failed call is a billed turn (full prompt + output) plus another billed
turn for the retry. A vague tool that the model mis-invokes twice can cost
more than the successful work.

### What to put on the tool

| Field | Cost job |
|---|---|
| `description` | Why the caller uses this tool, and which neighbouring tool to choose instead. Tight. Full writing rules: **BRA214**. |
| Parameter `description` | The value to pass. A format, allowed set, or example only when a wrong value fails the call. Leave out case folding and other internals. |
| Parameter `type` | `int` / `decimal` / `date` / `datetime` so the value is converted before the call — parse failures become a clear tool error instead of a bad HTTP call. |
| Hidden bindings | Tenant ids, API keys, and run inputs are **not** LLM-facing. Bind them; do not ask the model to copy a UUID. |
| `response-markdown` | Compact success text. Tell the model what happened and the reference to use next. |
| `error-markdown` | Name the skill to load (`get_skill BRA215`), then stop. Do not invite a guessed retry. |

Canonical pattern — `create_skill` (**BRA203**): success returns the new
code; failure points at **BRA203** / **BRA208** / **BRA215** instead of
dumping a parser stack.

```yaml
error-markdown: |
  Could not create skill: {{result.result}}

  Before retrying, load with `get_skill`:

  - **BRA203** — `create_skill` parameters
  - **BRA208** — categories and ranges
  - **BRA215** — skill file format

  Do not pass `brain_id` — the platform supplies it.
```

### Authoring checks

- One clear `name` the model will actually emit (`list_widgets`, not
  `widgetSvc_listV2`).
- Hide everything the model cannot know or must not see.
- Keep the description short — it is billed on every cache write of the
  prefix. Describe the caller's job. Leave matching rules and other
  resilience (for example that a parameter accepts any case) in the
  implementation (**BRA214**).
- If evals show the same argument mistake, fix the parameter description
  or `error-markdown`, not the workflow instructions. Add the constraint
  the caller must satisfy. Do not document behaviour the tool already
  forgives.

---

## 4. Use compaction to summarise older context and tool use

Long runs re-send the whole transcript, including bulky tool results.
Compaction summarises **older turns and tool use** and keeps recent turns
intact so the active prompt stays inside the window — and inside the bill.

### Automatic (preferred on chat / agentic loops)

```yaml
auto-compaction: 100000
```

| Field | Default | Meaning |
|---|---|---|
| `auto-compaction` | off | Positive integer = input-token trigger. Claude API enforces a **50,000** minimum; OpenAI / xAI use the same threshold client-side. |

- **Claude:** server-side `compact_20260112`.
- **OpenAI / xAI:** client-side — the brain's `COMPACTION` workflow runs
  when the prompt-token threshold is reached (**BRA210** §6).

### On demand

Expose the `compact_context` system tool on long conversational workflows.
It has no parameters; it summarises the current run's history. Failure is
fail-open (context unchanged). The tool definition lives at
`tools/system-tools/compact-context.yml`.

### The COMPACTION workflow

At most **one** active `type: COMPACTION` workflow per brain. Canonical
file: `workflows/wf-compact.md` (`WF-COMPACT`). Author it as a cheap,
one-shot summariser:

```yaml
name: Compact Context
code: WF-COMPACT
type: COMPACTION
model: anthropic/claude-haiku-5-5   # or xai/grok-4.3 — keep this cheap
output-tokens: 4096
max-turns: 1
caching: none
```

Instructions should preserve goals, decisions, identifiers, tool outcomes
that changed state, and open questions — and return **plain text**, not
fenced markdown. No tools. `4096` leaves room for a local reasoning model,
where thinking shares the cap. A Qwen summary of a large span used 2,370
tokens and returned nothing at 2,048. Haiku still stops when the summary
is finished.

Without this workflow, OpenAI / xAI auto-compaction and `compact_context`
have nothing to call.

---

## 5. Use a cheaper model (Grok is a great choice for cheaper without compromising quality)

Workflows choose a model with `model: provider/model-name` (**BRA210**).
Omit it and the run uses the brain's default model; with no default set, the
run fails. Choose the model deliberately rather than defaulting to Claude
Sonnet, which is strong but not cheap.

**Grok is a great choice for cheaper without compromising quality.** On
Telos Cloud, use:

```yaml
model: telosbrain/xai/grok-4.6
```

That string uses the **platform Grok key** — do not put `XAI_API_KEY` on the
brain. Token cost is priced at **double** the official
xAI grok-4.6 short-context API rate (input, output, and cache-read) and
debited from the organisation's **brain credit**, the same ledger as run
minutes. Do not add your own price for `telosbrain`. Direct `xai/grok-4.6` on your
own key is **not** marked up.

Local Docker has no platform key. Use `xai/grok-4.6` (or `xai/grok-4.5`)
with `XAI_API_KEY`, or a `local_N/…` runner (**BRA106**).

| `model` | Typical use |
|---|---|
| `telosbrain/xai/grok-4.6` | Telos-hosted Grok 4.6 — brain credit at 2× official xAI grok-4.6 API rate |
| `xai/grok-4.6` | Same model on **your** xAI key — you pay xAI at list |
| `xai/grok-4.5` | Flagship Grok — agentic / coding, usually cheaper than Claude Sonnet at similar quality |
| `xai/grok-4.3` | Lower-cost long-context Grok — good for COMPACTION, classification, simple `TOOL` workflows |
| `anthropic/claude-haiku-5-5` | Fast, cheap Claude turns (compaction, short Q&A) |
| `anthropic/claude-sonnet-5-5` | Hard agentic work that still needs Claude |
| `anthropic/claude-opus-5-5` | Rare — highest Claude capability, highest spend |

Match the model to the workflow, not the brain:

- Chat / general agent: `telosbrain/xai/grok-4.6` on Telos Cloud, or
  `xai/grok-4.5` / `xai/grok-4.6` with your own key. Native `web_search` and
  `web_fetch` work on that Grok path and on Claude.
- Compaction, ask-question, routing: Haiku or `xai/grok-4.3`.
- Do not put Opus on a heartbeat or eval loop.

Native `web_search` and `web_fetch` run on Claude as server tools. On Grok
(`xai/…` and `telosbrain/…`) they run as the server-side `web_search` Agent
Tool, for any workflow that lists them. A Grok run that does not list them
does not send that tool. OpenAI sends `web_search_options` only on a search
model. OpenRouter, Azure, and local runners skip them. If a workflow needs
the web on a provider that skips it, keep Claude for that workflow (**BRA210** §7).

Organisation prices must include the model you pick. A missing price
row leaves LLM cost unset — telemetry still shows tokens, but daily /
monthly spend limits cannot see the spend. For OpenRouter, add rows with
**provider** `openrouter` and **model** the catalogue id
(`anthropic/claude-sonnet-5.5`, not the native Anthropic hyphenated id).
OpenRouter runs that report billed `usage.cost` do not need a matching row
for cost to populate. Local runners and Azure OpenAI are bring-your-
own-billing: do not add prices for them; LLM cost stays unset.
Platform credits still apply via runtime minutes. `telosbrain/…` is the
exception: token cost (2× the official list rate) is also debited from brain
credit. Do not add your own price row for `telosbrain`. Telos prices it.

---

## 6. Use token budgets, daily cost limits and run+turn limits

Give every workflow a budget and refuse work that exceeds it. Raise a
limit only when the work needs more, never because the model asked
(**BRA105**).

### Per-workflow (frontmatter — **BRA217**)

```yaml
model: xai/grok-4.5
caching: automatic
auto-compaction: 100000
output-tokens: 2048, 4096          # start small; retry only if truncated
max-turns: 10                      # 10 is the engine default — do not raise to 50 without cause
thinking: adaptive
thinking-effort: low               # real thinking-cost lever on Claude (billed tokens, not the ceiling)
# thinking-budget: 1024            # only if thinking must not steal the reply budget
max-runs-per-hour: 120             # rolling hour; raise only for batch system workflows (e.g. WF-EVAL)
max-recursion-depth: 5
```

| Field | Default | Cost role |
|---|---|---|
| `output-tokens` | `4096` (one attempt) | Ceiling per attempt. A list (`2048, 4096, 16384`) is ordered retries when a turn stops at `max_tokens`. Failed truncated attempts are still billed. Prefer a short first cap. |
| `max-turns` | `10` | Tool-use loop cap. The run **Fails** when it is exhausted. Chat (`WF-CHAT`) may need more; a lookup workflow should stay at 3–8. |
| `thinking` / `thinking-effort` / `thinking-budget` | thinking omitted (provider default; Grok `high`) | Applied on every provider (**BRA210** §6). `thinking-effort` is the spend lever — billed tokens *generated*, not `output-tokens`. Omitted `thinking` does not override Grok's default of `high`. `thinking-budget` is Claude and OpenRouter `extended` only. Prefer `adaptive` + `low` over `extended`. |
| `max-runs-per-hour` | `120` | Rolling-hour cap per workflow. Heartbeats and eval batches set this *up*; user-facing tools should stay low. |
| `max-recursion-depth` | `5` | Caps `run_workflow` / workflow-tool nesting before a child run is created. |
| `session-timeout` | `30` (minutes) | Closes idle chat sessions so they stop accruing and become eligible for eval (**BRA217**). |

`output-tokens` and `max-turns` apply on every provider. Do not copy
`WF-CHAT`'s `max-turns: 50` onto a triggered or tool workflow.

### Per-brain spend ceilings (`brain-compose.yml`)

Daily and monthly LLM spend limits are optional compose fields. Values are
**USD**. Omit or leave blank for no limit.
Omitted keys on a later deploy **clear** a previously set limit.

```yaml
name: kappa
daily-limit-usd: 5.00
monthly-limit-usd: 50.00
```

| Field | Effect |
|---|---|
| `daily-limit-usd` | Refuse new runs when today's UTC LLM spend meets or exceeds the ceiling. Error `daily_spend_limit_reached`. |
| `monthly-limit-usd` | Same for the UTC calendar month. Error `monthly_spend_limit_reached`. Daily is checked first. |

Null ceilings are skipped (not treated as zero). Limits apply at run
start — a run already in flight is not killed mid-turn. They only work
when the organisation price list can price the models you use.

There is no per-minute run cap in the schema today; use `max-runs-per-hour`
for rate.

---

## 7. Use progressive disclosure to allow the agent to discover skills and tools as needed

Injecting every skill and every tool on every turn is the most expensive
default. Descriptions live in the system prompt (and the cache prefix). A
chat workflow with thirty tools and ten injected skills pays that tax on
**every** cache write — and the model still has to read it all.

Progressive disclosure (**BRA103**, **BRA105**) is the opposite: put a
short catalogue in reach, load the full body only when the work needs it.

### Skills

| Frontmatter | What the model sees | Cost |
|---|---|---|
| `injected-skills` | Full skill body inlined into the prompt on every turn | High — reserve for principles you always want (e.g. `BRA105`) |
| `available-skills` | Code is in the searchable pool; body loads only via `get_skill` | Low until loaded |

Discovery tools — inject these, they are small (**BRA411**):

| Tool | Use |
|---|---|
| `find_available_skills` | Semantic search: natural-language `query` → top matching codes |
| `list_skills` | Full list of skills as CSV, or a list of skill books and categories |
| `get_skill` | Load the full markdown body for one `code` |
| `get_skill_success_criteria` | Eval only: a short JSON of code, name, description, and `success_criteria`. It does not load the skill body |

Skill content should itself disclose progressively: keep each skill short,
split when it covers too much, and point at related codes (`see **BRA201**
§6`) instead of inlining. That is how further depth is loaded on demand.

### Tools

Tool definitions sit in the system prompt. A workflow with only `tools:`
and no `available-tools` injects **every** listed tool on every turn
(**BRA217**).

| Frontmatter | What the model sees | Cost |
|---|---|---|
| `tools` | Full tool schema (name, description, parameters) every turn | High — inject only discovery tools plus tools used on most turns |
| `available-tools` | Permission envelope only — not in the prompt until surfaced | Low until discovered or promoted |

How an available tool becomes callable (**BRA215**, **BRA415**):

1. **`find_available_tools`** — semantic search over the workflow's
   `available-tools` pool (`query` → names and descriptions). Inject this
   tool. The result does not make a tool callable.
2. **`activate_tools`** — comma-separated names from that search. Matching
   names in `available-tools` are promoted for the rest of **this run
   only**, and the definitions arrive on the next step. Inject this next
   to `find_available_tools`.
3. **`get_skill` promotion** — if the loaded skill lists the tool under
   its own `tools:` **and** the workflow lists it under `available-tools:`,
   it is promoted for the rest of **this run only**. The workflow still
   owns the permission envelope: a skill cannot grant a tool the workflow
   did not list.
4. A tool in the skill but missing from `available-tools` is silently
   skipped. `activate_tools` reports a name it cannot promote.

Canonical pattern: `WF-SKILL-UPDATE` injects `find_available_skills`,
`get_skill`, `find_available_tools`, and `activate_tools`; schema edit
tools stay under `available-tools` until `BRA203` is loaded or you
activate them.

```yaml
tools:
  - find_available_skills
  - get_skill
  - find_available_tools
  - activate_tools
available-tools:
  - list_schema_files
  - get_schema_file
  - update_schema_file
  - create_skill
injected-skills:
  - BRA105
available-skills:
  - BRA201
  - BRA203
  - BRA208
  - BRA212
```

### Authoring checks

- Inject discovery tools on conversational / edit workflows. Without them,
  `available-*` pools are unreachable.
- Inject a skill only when it must be in every turn (`BRA105` on schema
  edit). Everything else is `available-skills`.
- Inject a tool only when most turns will call it. Domain tools belong in
  `available-tools` and on the skill that needs them.
- Do not give every workflow every tool. Narrow `available-tools` is still
  a permission boundary, not a prompt dump.
- Skills that need tools must declare them in frontmatter `tools:` or
  promotion never happens.

---

## 8. Worked example — a cost-aware chat workflow

```yaml
---
name: Chat
code: WF-CHAT
type: RUNNABLE
model: xai/grok-4.5
caching: automatic
auto-compaction: 100000
output-tokens: 2048, 4096
max-turns: 20
max-runs-per-hour: 120
session-timeout: 15
system-prompt-code: WF-SYSTEM-PROMPT
tools:
  - find_available_skills
  - get_skill
  - find_available_tools
  - activate_tools
  - compact_context
available-tools:
  - list_schema_files
  - get_schema_file
  - update_schema_file
available-skills:
  - BRA212
---
```

And in `brain-compose.yml`:

```yaml
daily-limit-usd: 10.00
monthly-limit-usd: 100.00
```

Checklist when reviewing a brain for cost:

- [ ] Multi-turn workflows have `caching: automatic` (not `none`)
- [ ] Cache-read share on busy chats is trending toward 80% (**BRA403**)
- [ ] List tools return CSV; detail tools return markdown (or
      `response-markdown` reshapes JSON)
- [ ] Tool `error-markdown` names a skill to load — no blind retries
- [ ] Hidden bindings for secrets, entity, unit-of-work, and input
- [ ] One `type: COMPACTION` workflow exists; chat sets `auto-compaction`
- [ ] `model` is Grok / Haiku unless Claude is required (`telosbrain/xai/grok-4.6` on Telos Cloud)
- [ ] `output-tokens` starts small; `max-turns` matches the job
- [ ] `daily-limit-usd` / `monthly-limit-usd` are set on the compose file
- [ ] Organisation prices include every BYO model the brain calls (OpenRouter: provider `openrouter`, catalogue id as the model). Skip `telosbrain` — Telos prices it at 2× the official list rate.
- [ ] Conversational workflows inject discovery tools (`find_available_skills`,
      `get_skill`, `find_available_tools`, `activate_tools`) and keep domain
      skills/tools in `available-skills` / `available-tools`

---

## 9. Related skills

- **BRA103** — skill codes and progressive disclosure
- **BRA105** — budget principle and “keep each skill short” (always inject when editing the brain)
- **BRA214** — tool YAML
- **BRA215** — skill-declared tool promotion
- **BRA415** — `activate_tools`
- **BRA217** — workflow `tools` / `available-tools`, `input-tools`, LLM execution settings
- **BRA202** — `XAI_API_KEY` / `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` (`telosbrain/…` needs none of these)
- **BRA203** — schema tools (`update_schema_file` to apply these fields)
- **BRA204** §3.5 — `{{result.*}}` in `response-markdown` / `error-markdown`
- **BRA210** — provider / model strings and which settings each provider honours
- **BRA211** — token-efficient host APIs (CSV / markdown, references not UUIDs)
- **BRA403** — telemetry for tokens, cache, turns, and cost
- **BRA411** — `list_skills`, `find_available_skills`, `get_skill`
