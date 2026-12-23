---
name: LLM Providers and Models
code: BRA210
version: 32
description: Supported AI providers for workflow runs, the provider/model string
  format, example model codes, credential variable names, the Telos Brain
  platform aggregator (telosbrain/xai/grok-4.6 and
  telosbrain/anthropic/claude-haiku-5-5, claude-sonnet-5-5, claude-opus-5-5),
  OpenRouter, Azure OpenAI, local OpenAI-compatible runners (Ollama /
  llama.cpp / NIM, optional Cloudflare Access pair), and which LLM
  execution settings apply per provider.
---

# LLM Providers and Models

Workflows choose an LLM with the optional frontmatter field `model`. The value
is a **`provider/model`** string. The platform resolves the provider prefix and looks up credentials from brain
environment variables (see **BRA202**).

This skill is the authoring reference for which providers are supported and
which model codes are known to work. Pricing for cost calculation is managed
in organisation settings as a fallback. OpenRouter runs prefer
the billed `usage.cost` on each API response when every token-bearing message
has one; otherwise a missing organisation price leaves cost unset rather
than failing the run. OpenRouter catalogue ids use dots
(`anthropic/claude-sonnet-5.5`); native Anthropic ids use hyphens
(`claude-sonnet-5-5`).

---

## 1. Model string format

```yaml
model: provider/model-name
```

| Form | Behaviour |
| ---- | --------- |
| `anthropic/claude-sonnet-5-5` | Calls Anthropic with `ANTHROPIC_API_KEY` |
| `openai/gpt-4o` | Calls OpenAI with `OPENAI_API_KEY` |
| `xai/grok-4.5` | Calls xAI (Grok) with `XAI_API_KEY` |
| `telosbrain/xai/grok-4.6` | Telos-hosted Grok. No brain `XAI_API_KEY`. Billed to organisation brain credit at **2×** the official xAI grok-4.6 API rate (**BRA212**) |
| `telosbrain/anthropic/claude-haiku-5-5` | Telos-hosted Haiku. No brain `ANTHROPIC_API_KEY`. Billed at **2×** the official Claude API list rate. Sonnet 5.5 and Opus 5.5 use the same prefix |
| `openrouter/anthropic/claude-sonnet-5.5` | Uses OpenRouter (`OPENROUTER_API_KEY`). Remainder is the OpenRouter model id |
| `openrouter/auto` | OpenRouter Auto Router — OpenRouter picks a model per turn |
| `azure/gpt-4o-prod` | Uses Azure OpenAI (`AZURE_OPENAI_API_KEY` + `AZURE_OPENAI_ENDPOINT`). Remainder is the **deployment name** |
| `local_1/qwen3:8b` | Uses runner 1 (`LOCAL_LLM_1_BASE_URL`). Remainder is the runner's model id |
| `local_2/gemma4:e4b` | Uses runner 2 (`LOCAL_LLM_2_BASE_URL`) |
| `claude-sonnet-5-5` (no prefix) | Treated as **anthropic** (default provider for unprefixed names) |
| `local_1/qwen3:8b, openrouter/qwen/qwen3-coder` | Ordered list. The run tries each model in order. A permanent provider error, or a missing credential, skips that entry. |
| omitted / null | Brain default list (`llm-model` / `DEFAULT_LLM_MODEL` / Settings) when set; otherwise the run **fails**. A set `model:` is the whole run and does not continue into the brain default. Leftover cloud keys are not an extra entry. |

Both `/` and `\` are accepted as the separator. The provider prefix is
case-insensitive (`OpenAI/gpt-4o` → `openai`). The alias `claude/…` folds to
`anthropic`.

Named cloud providers require `<PROVIDER>_API_KEY` on the brain. Azure OpenAI
is the exception: it needs `AZURE_OPENAI_API_KEY` **and**
`AZURE_OPENAI_ENDPOINT` (not `AZURE_API_KEY`). Local runners require
`LOCAL_LLM_N_BASE_URL` instead (not `LOCAL_1_API_KEY`). If the matching
variable is missing, that list entry is skipped. The next name in the same
list is tried. A missing key is not a reason to invent a model that was not
named.

`model:` and the brain default accept one id or a comma-separated list (a YAML
list is also accepted). Models in one list must be interchangeable: same
instructions and tool-call format. A permanent error (401, 403, or the provider
account being out of credit) moves to the next entry on the same run. Temporary
errors keep the existing retries, and a model whose retries are exhausted is
then skipped. Organisation `out_of_credit` and brain spend ceilings are checked
before the run and do not hop.

### Resolution order

1. Simulation `modelOverride` (this run only), if set. Missing credential
   fails the run. No silent fallback. `settingsOverride.model` is also
   accepted; `modelOverride` wins when both are present.
2. Workflow frontmatter `model:`, when set. That list is the whole run, in
   order. A missing credential skips that entry. The brain default is not
   appended.
3. Brain default: Settings, compose `llm-model`, or `DEFAULT_LLM_MODEL`, when
   the workflow omits `model:`. Same list rules. Compose `llm-model` wins over
   the env key at deploy time.
4. **Fail**. There is no silent Anthropic/OpenAI/OpenRouter/Azure/Telos Brain platform default. A leftover
   `ANTHROPIC_API_KEY` (or OpenAI / xAI / OpenRouter / Azure key) is not used just because it is
   present. Overnight / heartbeat runs must not spend cloud tokens by accident.
   `telosbrain/…` never reads a brain env var. Telos holds the provider key.
   It is not the brain's `ANTHROPIC_API_KEY` or `XAI_API_KEY`.

A different prompt or tool set is `failover-workflow:` on the workflow (**BRA217**), not another entry in this list and not a silent cloud default. That hop runs only after this list is exhausted, on the same run, and still does not fall through to `DEFAULT_LLM_MODEL` or a leftover provider key.

A model the organisation hosts (Organisation Settings → LLM Models) has a slot count. When every slot is taken, the run stays queued for `queue-timeout` seconds on that model, then tries the next model in this list (**BRA217** §2b). The default is 120 seconds. `0` tries the next model at once. When the hosted model is the last in the list, the run fails after the wait. A `failover-workflow` is used at once when the list has ended.

If none of those candidates have a credential, the run does not start and the
error lists what was tried (or explains that no model is configured). Set a
brain default for workflows that omit `model:`. A workflow that sets `model:`
uses that list instead. Deploy warns (does not 409) when executable workflows have no
`model:` and no default is set. SYSTEM workflows are skipped for that warning.

---

## 2. Supported providers

| Provider prefix | Client | Credential (`.env`) | Notes |
| --------------- | ---------- | ------------------- | ----- |
| `anthropic` (alias `claude`) | Claude | `ANTHROPIC_API_KEY` | Default provider for **unprefixed** model names |
| `openai` | OpenAI Chat Completions | `OPENAI_API_KEY` | Also used for OpenAI embedding models when configured |
| `xai` | OpenAI-compatible Chat Completions at `api.x.ai` | `XAI_API_KEY` | Bring-your-own Grok. Token cost uses an organisation price for provider `xai` and the model id. The customer's xAI invoice is separate. |
| `telosbrain` | Grok for `xai/…`. Claude for `anthropic/…` | None on the brain | Telos holds the provider key. Remainder after the first `/` must be `xai/<model>` or `anthropic/<model>`. Name Claude as `claude-haiku-5-5`, `claude-sonnet-5-5`, or `claude-opus-5-5`. The starter default is `telosbrain/anthropic/claude-haiku-5-5`. Unavailable in local development — use `xai/grok-4.6` with `XAI_API_KEY`, or `anthropic/<id>` with `ANTHROPIC_API_KEY`. Billed to brain credit at double the official list price. Claude settings (caching, thinking, compaction, server tools) apply to an `anthropic/…` remainder. Grok settings apply to an `xai/…` remainder. See **BRA212**. |
| `openrouter` | OpenAI-compatible Chat Completions at `openrouter.ai/api` | `OPENROUTER_API_KEY` | Aggregator. Remainder after the first `/` is the OpenRouter model id (`anthropic/claude-sonnet-5.5`, `openai/gpt-4o`, …). Settings lists a capped catalogue from `/v1/models` when the key is present. |
| `azure` | Azure OpenAI Chat Completions | `AZURE_OPENAI_API_KEY` and `AZURE_OPENAI_ENDPOINT` (optional `AZURE_OPENAI_API_VERSION`) | The remainder after the first `/` is the Azure **deployment name**, not the underlying model name. API key auth only (Managed Identity is not supported). Do not add an organisation price — Azure bills the customer's Azure subscription; LLM cost stays unset (UI `—`). Platform credits still apply via runtime minutes. See §3a. |
| `local_N` (e.g. `local_1`) | Local OpenAI-compatible | `LOCAL_LLM_N_BASE_URL` (required), `LOCAL_LLM_N_API_KEY` (optional), `LOCAL_LLM_N_CF_ACCESS_CLIENT_ID` / `LOCAL_LLM_N_CF_ACCESS_CLIENT_SECRET` (optional pair) | Ollama, llama.cpp, NVIDIA NIM, or any OpenAI-compatible local server. Also the embedding endpoint when `embedding-model` is `local_N/…`. See §3. |

Any other prefix is rejected at run time.

---

## 3. Local runners (Ollama / llama.cpp / NIM)

Numbered env vars register one or more OpenAI-compatible local endpoints.
`local_1/qwen3:8b` uses `LOCAL_LLM_1_BASE_URL`; `local_2/…` uses runner 2, and
so on. The remainder after the first `/` is the runner's model id, passed
verbatim (`local_1/meta/llama-3.1-8b-instruct` for NVIDIA NIM).

```env
# Brain in Docker talking to Ollama on the host:
LOCAL_LLM_1_BASE_URL=http://host.docker.internal:11434/v1
# Native Brain (not Docker) talking to Ollama on the same machine:
# LOCAL_LLM_1_BASE_URL=http://localhost:11434/v1
# llama.cpp server:
# LOCAL_LLM_1_BASE_URL=http://localhost:8080/v1
# LOCAL_LLM_1_API_KEY=  # optional; omit for unsecured Ollama

# Cloudflare Tunnel + Access (optional pair). Both or neither.
# HTTPS base URLs work the same way as LAN URLs. Access headers are sent in
# addition to Authorization: Bearer; do not put the Access token in Authorization.
# LOCAL_LLM_1_BASE_URL=https://<access-hostname>/v1
# LOCAL_LLM_1_API_KEY=the-proxy-bearer
# LOCAL_LLM_1_CF_ACCESS_CLIENT_ID=
# LOCAL_LLM_1_CF_ACCESS_CLIENT_SECRET=
```

`LOCAL_LLM_N_BASE_URL` is still the gate. The Access pair is optional: both
set → `CF-Access-Client-Id` and `CF-Access-Client-Secret` on every local-runner
request; one without the other → the run fails (the secret is never logged or
put in the error); neither → no Access headers are sent. Cloudflare can see prompt bodies at the
edge, so only use this where that is acceptable for the brain's data.

How many calls one runner may have open, and how long an interactive call waits for a slot, are set on the machine before `brain start` (`LOCAL_LLM_MAX_IN_FLIGHT`, default 4, and `LOCAL_LLM_PRIORITY_SLOT_WAIT_SECONDS`, default 15). They are not brain environment variables. Local auto-compaction is off until `LOCAL_LLM_N_AUTO_COMPACTION` or `LOCAL_LLM_DEFAULT_AUTO_COMPACTION_TOKENS` is set. **BRA106** §8.

A model the organisation hosts uses `queue-timeout` on the workflow (**BRA217** §2b).

How to wire this on a local Docker stack (including `host.docker.internal`):
**BRA106** §8. After changing `.env` runner URLs, Access vars, `DEFAULT_LLM_MODEL`, compose
`llm-model`, `embedding-model`, or workflow `model:`, run `brain deploy` so the brain picks them
up. `ollama pull` of a new model on an already-stored runner URL does not
need a redeploy — Settings lists models from the runner live.

Do not add organisation prices for local runners. Cost stays unset (UI `—`).

The same runner can embed. Set `embedding-model` to `local_N/<model>`, for
example `local_1/nomic-embed-text`. The call is
`POST {LOCAL_LLM_N_BASE_URL}/v1/embeddings`. The model id in the body is the
remainder after `local_N/`, so that example sends `nomic-embed-text`. The
optional API key and Cloudflare Access pair are the chat variables for that
runner. A missing base URL, or one Access variable without the other, skips
the embedding. It does not call Voyage or OpenAI, and it does not take a local
chat slot. `voyage…` and `text-embedding…` models call Voyage and OpenAI. Search only
compares vectors stored for the current `embedding-model`. After a change,
skills, tools, and blueprint entries keep their old vectors until that content
is saved again (a version-only redeploy does not rewrite them, and search
ignores them). Deploy does not require `VOYAGE_API_KEY` or `OPENAI_API_KEY`
when the embedding model is local.

---

## 3a. Azure OpenAI

Azure OpenAI cannot be reached by pointing the OpenAI Chat Completions path at
a custom base URL. The Azure REST API uses:

```
POST {AZURE_OPENAI_ENDPOINT}/openai/deployments/{deployment}/chat/completions?api-version=2024-10-21
api-key: {AZURE_OPENAI_API_KEY}
```

The `model` field in workflow YAML is the customer's **deployment name**
(e.g. `azure/gpt-4o-prod`). That name is chosen in Azure and may not match the
underlying model (`gpt-4o`). Telos Brain treats it opaquely.

```env
AZURE_OPENAI_API_KEY=your_azure_openai_api_key
AZURE_OPENAI_ENDPOINT=https://YOUR-RESOURCE.openai.azure.com
# Optional. Defaults to 2024-10-21 when omitted.
# AZURE_OPENAI_API_VERSION=2024-10-21
```

Only API key auth is supported. Managed Identity / Microsoft Entra ID is not
supported.

Do not add organisation prices for `azure`. Azure bills the customer's Azure
subscription directly. LLM cost stays unset (UI `—`). Platform credits are still
charged from runtime minutes times the brain's cents-per-minute rate — Azure runs are not free.

---

## 4. Example model codes

These are example workflow `model` values. Provider catalogues change over time —
use a model id your API key can call. Prefer an explicit `provider/` prefix.

### Anthropic / Claude

| `model` value | Typical use |
| ------------- | ----------- |
| `anthropic/claude-haiku-5-5` | Faster / cheaper turns |
| `anthropic/claude-sonnet-5-5` | Strong general / agentic workflows |
| `anthropic/claude-opus-5-5` | Highest capability Claude |

### OpenAI / ChatGPT

| `model` value | Typical use |
| ------------- | ----------- |
| `openai/gpt-4o` | Flagship multimodal chat / tools |
| `openai/gpt-4o-mini` | Cost-efficient general work |
| `openai/gpt-4.1` | Strong code / instruction following |
| `openai/o3` | Extended reasoning |

### xAI / Grok

| `model` value | Typical use |
| ------------- | ----------- |
| `telosbrain/xai/grok-4.6` | **Telos-hosted Grok 4.6.** No brain API key. Billed to brain credit at 2× the official xAI grok-4.6 API rate. Preferred on Telos Cloud when you do not want to supply `XAI_API_KEY`. |
| `xai/grok-4.6` | Same Grok 4.6 on **your** xAI key (`XAI_API_KEY`). You pay xAI at list; Telos does not mark this up. |
| `xai/grok-4.5` | Flagship Grok coding / agentic |
| `xai/grok-4.3` | Lower-cost long-context Grok |
| `xai/grok-build-0.1` | Coding-focused early access |
| `xai/grok-4.20-0309-reasoning` | Reasoning-oriented Grok 4.20 |
| `xai/grok-4.20-0309-non-reasoning` | Non-reasoning Grok 4.20 |
| `xai/grok-4.20-multi-agent-0309` | Multi-agent long-context |

### Telos-hosted Anthropic

No brain API key. Billed to brain credit at 2× the official Claude API list rate (standard global, 5-minute cache write). On Telos Cloud these names appear in the simulate-run model list.

| `model` value | Typical use |
| ------------- | ----------- |
| `telosbrain/anthropic/claude-haiku-5-5` | Telos-hosted Haiku 5.5. Starter default. 2× list, higher band above 100,000 prompt tokens |
| `telosbrain/anthropic/claude-sonnet-5-5` | Telos-hosted Sonnet 5.5 |
| `telosbrain/anthropic/claude-opus-5-5` | Telos-hosted Opus 5.5 |

### OpenRouter

OpenRouter model ids already include a provider path. Prefix with `openrouter/`.
The remainder after the first `/` is the OpenRouter catalogue id — those ids
use dots (`anthropic/claude-sonnet-5.5`), not the hyphen Anthropic uses on its
own API.

| `model` value | Typical use |
| ------------- | ----------- |
| `openrouter/anthropic/claude-sonnet-5.5` | Claude via OpenRouter |
| `openrouter/openai/gpt-4o` | GPT-4o via OpenRouter |
| `openrouter/google/gemini-2.5-pro` | Gemini via OpenRouter |
| `openrouter/auto` | Auto Router — OpenRouter picks a model from market spend |
| `openrouter/auto-beta` | Auto Router early-access track |

Use a model id your OpenRouter key can call. Settings lists a capped catalogue from `/v1/models` when `OPENROUTER_API_KEY` is set, and always offers `openrouter/auto`.

A bare `openrouter` (no `/`) is treated as an Anthropic model name and does
**not** auto-route. Prefer the alias `openrouter/auto`. The long form
`openrouter/openrouter/auto` also works (remainder is the catalogue id).

**Auto Router.** Chat Completions sends `model: openrouter/auto`. Every
OpenRouter call (Auto and pinned models) also sends `session_id` = the
workflow run id so later turns can sticky-route to the same provider, and Auto
can prefer the same model when the task type is unchanged. `cost_tier` /
`allowed_models` plugins are not schema fields yet — OpenRouter's default
band applies (roughly `low`). After each turn the run stores the model that
actually answered (`openrouter/{response.model}`).

**Cost.** Each OpenRouter response includes billed `usage.cost` (USD). When
every token-bearing message has a billed amount, run cost is the sum —
that is what spend limits see. Otherwise cost uses the organisation price
list: provider `openrouter`, model the catalogue id. Do not reuse native
Anthropic / OpenAI prices. Auto Router has no fixed list price; do not
price `openrouter/auto` on the organisation list. Pin a model when you need a
predictable fallback rate.

### Azure OpenAI

| `model` value | Typical use |
| ------------- | ----------- |
| `azure/gpt-4o-prod` | Customer's Azure deployment named `gpt-4o-prod` |
| `azure/my-deployment-name` | Any deployment name from the Azure resource |

Use the deployment name from the Azure portal / AI Foundry, not the underlying
model id.

### Local runners

| `model` value | Typical use |
| ------------- | ----------- |
| `local_1/qwen3:8b` | Ollama (or llama.cpp) model on runner 1 |
| `local_2/gemma4:e4b` | Second parallel local runner |

Use the model id your runner actually serves (`ollama list`, llama.cpp `--model`).

---

## 5. Workflow frontmatter examples

```yaml
# Claude (explicit)
model: anthropic/claude-sonnet-5-5

# OpenAI
model: openai/gpt-4o

# Telos-hosted Grok (brain credit, 2× xAI list)
model: telosbrain/xai/grok-4.6

# Grok on your own xAI key
model: xai/grok-4.5

# OpenRouter (remainder is the OpenRouter model id)
model: openrouter/anthropic/claude-sonnet-5.5

# OpenRouter Auto Router
model: openrouter/auto

# Azure OpenAI (remainder is the deployment name)
model: azure/gpt-4o-prod

# Local Ollama / llama.cpp (runner 1)
model: local_1/qwen3:8b
```

```yaml
# Bare model name → anthropic (default provider)
model: claude-haiku-5-5
```

---

## 6. LLM settings by provider

Optional LLM execution fields on the workflow (`max-turns`, `output-tokens`,
`caching`, `thinking`, `temperature`, `top-p`, `top-k`, `min-p`,
`presence-penalty`, …) are documented in **BRA217**.

| Setting | Anthropic | OpenAI | xAI | Telos Brain | OpenRouter | Azure | Local |
| ------- | --------- | ------ | --- | ----------- | ---------- | ----- | ----- |
| `max-turns` | Applied | Applied | Applied | Applied on both remainders | Applied | Applied | Applied |
| `output-tokens` (retry caps) | Applied (`max_tokens` / `max_tokens` stop) | Applied (`max_tokens` / `finish_reason=length`) | Applied (same as OpenAI) | `xai/…` same as xAI; `anthropic/…` same as Anthropic | Applied (same as OpenAI) | Applied (same as OpenAI) | Applied (same as OpenAI) |
| `caching` | Applied | Ignored | Applied | `xai/…` same as xAI; `anthropic/…` same as Anthropic | Ignored | Ignored | Ignored |
| `thinking` / `thinking-effort` | Applied | Applied (`reasoning_effort`) | Applied (`reasoning_effort`) | `xai/…` same as xAI; `anthropic/…` same as Anthropic | Applied (`reasoning`) | Applied (`reasoning_effort`) | Applied (`reasoning_effort`) |
| `thinking-budget` | Applied | Ignored (no token budget) | Ignored (no Grok equivalent) | `xai/…` ignored; `anthropic/…` applied | Applied for `extended` (`reasoning.max_tokens`) | Ignored (no token budget) | Ignored (no token budget) |
| `auto-compaction` | Applied (server-side) | Applied (client-side via COMPACTION workflow) | Applied (client-side via COMPACTION workflow) | `xai/…` client-side; `anthropic/…` server-side | Applied (client-side via COMPACTION workflow) | Applied (client-side via COMPACTION workflow) | Applied (client-side via COMPACTION workflow) |
| `temperature` | Not sent | Applied | Applied | `xai/…` applied; `anthropic/…` not sent | Applied | Applied | Applied |
| `top-p` | Not sent | Applied | Applied | `xai/…` applied; `anthropic/…` not sent | Applied | Applied | Applied |
| `top-k` | Not sent | Ignored | Ignored | Not sent on `anthropic/…`; ignored on `xai/…` | Applied | Ignored | Applied |
| `min-p` | Ignored | Ignored | Ignored | Ignored on both remainders | Applied | Ignored | Applied |
| `presence-penalty` | Ignored | Applied | Ignored | Ignored on both remainders | Applied | Applied | Applied |

`temperature`, `top-p`, and `top-k` are not sent to Claude, including
`telosbrain/anthropic/…`. A set value is logged and dropped. Omit them to
keep the provider default. Other providers in the table send `temperature`
when the workflow sets it.

`top-p`, `top-k`, `min-p`, and `presence-penalty` are optional the same way
on providers that accept them: omit a field and it is not sent; `0` is sent
when the workflow set `0`. A set value is included only when that provider's
API has the parameter (Ignored rows above are left off the request, so
OpenAI is not sent `top_k` and xAI is not sent `presence_penalty`). Local
runners receive all four because llama.cpp, vLLM, NIM, and Ollama commonly
accept them. A runner that rejects an unknown field may fail the call.

Unsupported fields are accepted on deploy and silently ignored at run time where
the table shows Ignored — they do not fail the run. Each provider applies
supported settings in its own native form (e.g. `caching: automatic` uses that
provider's automatic prompt-cache mechanism).

**Request-side reasoning:** Unset `thinking` omits the provider field, so each
model keeps its own default. On Grok that default is `high` (`grok-4.5` and
later). Grok cannot disable reasoning and has no `max`. The table below is
the Grok request. `telosbrain/xai/…` uses it. `telosbrain/anthropic/…` uses
the Claude thinking fields instead, the same as a direct `anthropic/…` run.

| Workflow | xAI / `telosbrain/xai` `reasoning_effort` | OpenAI / Azure `reasoning_effort` | OpenRouter `reasoning` | Local `reasoning_effort` |
| -------- | ------------------------------------ | --------------------------------- | ---------------------- | ------------------------ |
| omitted | omitted (API default, `high` on current Grok) | omitted | omitted | omitted |
| `thinking: none` | omitted (Grok has no `none`) | `none` | `effort: none` | `none` |
| `adaptive` with no effort | `high` | `high` | `effort: high` | `high` |
| `adaptive` or `effort` plus `thinking-effort` | `low` / `medium` / `high` / `xhigh`; `max` → `xhigh`. `effort` with no level is `low` | same values, including `max` | `effort` with the same values, including `max` | `low` / `medium` / `high`; `xhigh` and `max` → `high` |
| `extended` | `high` | `high` | `max_tokens` from `thinking-budget`, or `effort: high` when the budget is omitted | `high` |

`thinking-budget` is sent only on OpenRouter `extended` (`reasoning.max_tokens`).
Grok, OpenAI, Azure, and local have no thinking token budget.

**Response-side reasoning (xAI / OpenAI-compatible / local):** Grok returns
its reasoning on the message, including on tool-call turns where the visible
reply is empty. Current local runners return the same text. Both are stored
on the run so the UI can show them. Later requests in the same run send that
reasoning back. Dropping it misses the prompt cache
([What Breaks Caching](https://docs.x.ai/developers/advanced-api-usage/prompt-caching/multi-turn)).

**Grok prompt cache.** xAI caches automatically. Every Grok call in a run
stays tied to that run unless `caching: none`. That tie is what lets later
turns reuse the prefix. Continuations replay the previous messages, including
tool results and reasoning, and only append the new user message. A turn that
used native web tools replays the previous response, including the web search
and the reasoning the API returned. `caching: automatic` is what turns on
Claude's automatic cache breakpoint. On xAI the cache tie is on unless you
set `caching: none`.

---

## 7. Native tools

Provider-native tools `web_search` and `web_fetch` are executed by the provider that hosts them.

Claude receives them as server tools. On xAI and Telos Brain (the same Grok client) a run that lists either tool calls `POST /v1/responses` with one server-side `web_search` tool. xAI has no separate fetch tool. Web search browses pages, so `web_fetch` uses that same tool. A Grok run that does not list them stays on Chat Completions and does not send `web_search`. Live Search (`search_parameters`) is not sent. OpenAI Chat Completions receives `web_search_options` only when the model is a search model. OpenRouter, Azure, and local runners leave the tools off the request. They are not sent as functions. Declared and system tools still work on every provider.

---

## 8. Related skills

- **BRA217** — workflow frontmatter, including LLM execution settings
- **BRA202** — `.env` upload, cloud LLM keys, `DEFAULT_LLM_MODEL`, `LOCAL_LLM_N_BASE_URL`, and the optional Access pair
- **BRA106** §8 — local Docker stack: Ollama env vars and `host.docker.internal`
- **BRA212** — managing LLM costs (caching, cheaper models, budgets, spend limits)
- **BRA403** — run telemetry (`gen_ai.request.model`, token fields, cost)
