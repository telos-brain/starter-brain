---
name: "Execution API: Workflow Execution & Telemetry"
code: BRA403
version: 37
description: How to list a brain's workflows (with pending inbox-task counts),
  run them synchronously (SSE streaming), asynchronously (fire-and-forget
  with callback), or in bot mode (background turns that stay open on the same
  run), pass optional run variables for {{input.*}} template tags
  and pre-called input-tools (BRA409), hold a multi-turn chat session against
  a single run, stop an in-flight turn without closing the session
  (POST /runs/{id}/stop), and retrieve run telemetry and unit-of-work telemetry
  via the Execution API — including model, thinking mode, captured thinking
  text, temperature, sampling parameters and turn totals on run
  telemetry. Documents when a run settles Failed (max-turns exhausted, final
  max_tokens with no retries). Also notes when a Completed, Failed, or
  AwaitingInput run becomes eligible for learning evals (BRA207).
  POST /runs/{runId}/eval starts that eval (GUID or 8-character reference,
  no body), or returns eval_running, eval_finished (run grade, per-skill
  grades, and the eval's final message), or eval_failed. It does not start
  a second eval; the admin Run eval button still allows re-evaluation.
  A tool that requires approval leaves the run AwaitingApproval instead
  (BRA218). Documents SSRF rules for callbackUrl (allowed-callback-domains),
  including the bot callback stored for send_to_user (BRA419).
---

# Execution API: Workflow Execution & Telemetry

See BRA401 for authentication and conventions. See BRA402 for entity and unit-of-work setup.

---

## List workflows

### `GET /workflows`

Returns every workflow in the brain, ordered by name, with a count of linked inbox tasks that are still pending (status is not `COMPLETED` or `CANCELLED`).

Response `200 OK`:

```json
[
  {
    "name": "Chat",
    "code": "WF-CHAT",
    "version": 2,
    "description": "Open chat session",
    "pendingTasks": 3
  }
]
```

| Field | Notes |
|---|---|
| `name` | Workflow display title |
| `code` | Stable deploy key used to run the workflow |
| `version` | Integer schema version |
| `description` | Optional |
| `pendingTasks` | Linked inbox tasks not `COMPLETED` or `CANCELLED` (`PENDING`, `AWAITING_APPROVAL`, `RUNNING`, `FAILED`) |

---

## Workflow Execution

Workflows are addressed by **code** and resolved to the active workflow within the brain's scope. The sync, async, and bot run endpoints share the same execution engine and the same request body.

### Shared request body

All fields are optional:

```json
{
  "inputMessage": "Draft a proposal",
  "entityId": "3f0c...",
  "unitOfWorkId": "7b2d...",
  "variables": {
    "widget_reference": "WID-001",
    "current_date": "2026-07-30"
  },
  "callbackUrl": "https://app.example.com/brain/callbacks/run-complete",
  "caller_jwt": "eyJhbGc...",
  "resumeRunId": "44291...",
  "resumeMethod": "exclude_tools"
}
```

| Field | Notes |
|---|---|
| `inputMessage` | The triggering user message. |
| `entityId` | Optional runtime scope. |
| `unitOfWorkId` | Optional runtime scope for template tags (e.g. `{{#unitOfWork.context}}`). Nothing is hard-coded into the prompt; workflows that need the logs declare those tags in Instructions. |
| `variables` | Optional string→string map stored on the run and exposed to templates as `{{input.<key>}}`. Omit or leave null for no run variables. Keys and values are plain strings (no type coercion). See [Run variables](#run-variables-input) and **BRA409**. |
| `callbackUrl` | Honoured on `/run/async` and `/run/bot`. Ignored on `/run/sync`. Must be `https` (or `http://localhost` / `http://127.0.0.1` in Development). Subject to the brain's shared outbound host allowlist — see [Callback SSRF rules](#callback-ssrf-rules). On async it is the completion webhook. On bot it is stored on the run for `send_to_user` (**BRA419**) and the completion webhook is never posted. |
| `caller_jwt` | Optional opaque JWT forwarded as `Authorization: Bearer` on outbound calls for connectors with `auth-type: caller-jwt`. Never logged or echoed. Nested `run_workflow` / workflow-tool child runs inherit it. The brain does not validate the token. Clerk JWTs often expire in ~60 seconds — on `/run/async` and `/run/bot`, tool dispatch may happen after expiry and the downstream API will 401. |
| `resumeRunId` | **Sync and bot.** Optional id of a finished chat run whose conversation is copied onto this new run. Ignored on `/run/async`. See [Resume a finished session](#resume-a-finished-session). |
| `resumeMethod` | **Sync and bot.** `exclude_tools` (default when `resumeRunId` is set), `all_messages`, or `summary`. Omitted `resumeRunId` starts a fresh run and ignores `resumeMethod`. |

### Run variables (`variables` → `{{input.*}}`)

Pass caller-defined named strings into a workflow at invocation time. Sync,
async, and bot endpoints accept the same optional `variables` object.

**What happens**

1. The map is persisted on the run before execution starts.
2. Template tags `{{input.<key>}}` resolve to those values in workflow
   Instructions, system prompts, tool response markdown, and `input-tools`
   parameter mappings (see **BRA217** / **BRA409**). The rendered system
   prompt is stored on the run's first turn. Later turns of that run, and a
   sync resume that copies that prompt, send the stored text.
3. Nested `run_workflow` / workflow-tool child runs inherit the parent's
   variables automatically.
4. Missing keys render blank (never an error). Omitting `variables` leaves
   the run with no variables.

**Example — sync with variables**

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

**Example — async with variables**

```http
POST /workflows/WF-WIDGET/run/async
Authorization: Bearer {brainApiKey}
Content-Type: application/json

{
  "variables": {
    "widget_reference": "WID-001"
  },
  "callbackUrl": "https://app.example.com/brain/callbacks/run-complete"
}
```

Wire the same keys in the workflow schema:

- Instructions: `Working on {{input.topic}}.`
- Pre-called tools (`input-tools`):

  ```yaml
  input-tools:
    - variable: widget_information
      tool: get_widget_details
      parameters:
        widget_reference: "{{input.widget_reference}}"
  ```

Full authoring guide: **BRA409**. Template taxonomy: **BRA204** §3.6.

### `POST /workflows/{code}/run/sync` — synchronous (SSE)

Streams the result in real time as **Server-Sent Events**. The run is created at status `Running` (never `Queued`). Live progress events (`status`, `thinking`, `tool_call`, `tool_result`, and on Claude `text`) are emitted while the loop works. On non-streaming providers the final reply is still chunked as `text` deltas after the loop.

Rather than terminating, a successful sync run is **left open** as a chat session at status `AwaitingInput`, so you can continue the same conversation turn by turn (see [Chat Sessions](#chat-sessions)). It transitions to `Failed` on error or client disconnect. The stream begins with a `run_started` event carrying the run id you continue or close the session with.

Response headers:

```
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive
X-Accel-Buffering: no
```

While a turn is running, the server writes SSE **comment** keep-alives (`: keepalive`) every 15 seconds whenever no progress event has been sent. Comments are not `data:` events and must be ignored. They keep the HTTP connection active so proxies do not close an idle SSE stream during a long tool call. A real client disconnect still fails the run.

Event stream:

```
data: {"type": "run_started", "runId": "44291..."}
data: {"type": "status", "phase": "model"}
data: {"type": "thinking", "delta": "I should look up the customer first."}
data: {"type": "tool_call", "name": "crm_lookup", "id": "toolu_01...", "input": {"customerId": "42"}}
data: {"type": "tool_result", "name": "crm_lookup", "id": "toolu_01...", "ok": true, "output": {"name": "Acme"}}
data: {"delta": "We", "type": "text"}
data: {"delta": " currently", "type": "text"}
data: {"delta": " have...", "type": "text"}
data: {"type": "done"}
```

Progress events are emitted **while the turn is running** so a harness chat UI can show steps (model wait, thinking, tool calls) instead of a silent wait. Unknown event types should be ignored so older clients stay compatible.

| `type` | When | Fields |
|---|---|---|
| `run_started` | Immediately, before work begins | `runId` |
| `status` | Each time the model is about to be called | `phase` (`model`) |
| `thinking` | While the provider is generating reasoning | `delta` (token-level on Claude streaming; one blob on non-streaming providers) |
| `tool_call` | Immediately before a tool is dispatched | `name`, `id`, `input` (JSON object when the arguments are JSON, otherwise a string) |
| `tool_result` | After that tool returns | `name`, `id`, `ok`, `output` (JSON object when the result is JSON, otherwise a string) |
| `text` | While the provider is writing the reply (Claude streaming), or after the loop if the call was non-streaming | `delta` |
| `error` | Terminal failure | `message` |
| `done` | Always last | — |

On Claude, `thinking` and `text` deltas are the provider's own tokens as they are generated. `tool_call` / `tool_result` still fire around tool dispatch. On non-streaming providers, thinking arrives as one blob after the call and the reply text is chunked at the end.

On failure, a terminal error event precedes `done`:

```
data: {"type": "error", "message": "Workflow 'foo' was not found."}
data: {"type": "done"}
```

> **Note:** because SSE commits a `200` response and headers before the first token, an unknown workflow code on the sync path surfaces as a terminal `error` event rather than a `404`. Use the async path if you need a hard `404` for an unresolved code.

### `POST /workflows/{code}/run/async` — asynchronous (fire-and-forget)

Creates the run at status `Queued`, queues it to run in the background, and returns immediately.

Response `202 Accepted`:

```json
{
  "runId": "44291...",
  "status": "queued"
}
```

Returns `404 Not Found` if the workflow code does not resolve within the brain.

The engine executes the run in the background (`Queued → Running → Completed / Failed`). A tool with `requires-approval: yes` on a Pro or Enterprise brain leaves the run **AwaitingApproval** instead of Completed or Failed. The callback is not posted and the inbox is not settled until a person approves or declines (**BRA218**). That status is not a chat session and not a learning-eval target. A run settles `Failed` (not `Completed`) when the model hits a terminal limit — the workflow's `max-turns` cap is exhausted, or the final `output-tokens` attempt stops with `max_tokens` and no further retry remains — as well as on transport / API errors and cancellation. If a `callbackUrl` was supplied, the engine **POSTs** the payload to that URL when the run finishes. The request URL is `callbackUrl` unchanged (an existing query string stays; the payload is not added to it). The body is the JSON payload, with `Content-Type: application/json; charset=utf-8`.

```http
POST https://app.example.com/brain/callbacks/run-complete
Content-Type: application/json; charset=utf-8

{
  "runId": "44291...",
  "status": "complete",
  "response": "We currently have three open proposals."
}
```

`status` is `complete` or `failed`. `response` is the assembled final assistant text: the same text the sync path streams as `text` deltas, or the error message when the run fails. It is JSON `null` when the run produced no reply. Quotes, backslashes and newlines inside `response` are JSON-escaped so the body stays valid.

Delivery is attempted up to three times. A non-success HTTP status or a transport error is retried; a persistent failure does **not** change the run status. The final attempt is stored on the run as a `role=callback` message (the URL, whether it succeeded, the HTTP status, and the receiver's body or the error when there was no HTTP response). That message is shown on the run and included in telemetry. It is not sent back to the model. If no `callbackUrl` is given, nothing is posted and no callback message is written.

#### Callback SSRF rules

Outbound `callbackUrl` delivery is SSRF-hardened (same rules as declared-tool
`api.path` webhooks — see BRA213):

| Rule | Behaviour |
|---|---|
| Scheme | `https` required. In Development only, `http://localhost` and `http://127.0.0.1` (any port) are also allowed. |
| Host allowlist | Optional per-brain list from `brain-compose.yml` `allowed-callback-domains`. When set, the callback host must match an entry exactly (case-insensitive; no wildcards). When omitted, any public host is allowed. |
| IP blocklist | Always applied after DNS resolution: private, loopback, link-local, and cloud metadata ranges (e.g. `169.254.169.254`) are blocked in all environments. |
| Redirects | Redirects are not followed. |
| Rejection | On `/run/async`, an unsafe `callbackUrl` marks the run `Failed` and no outbound POST is made. A `SYSTEM_CHANGE` inbox entry (`PROCESSED`) is created with the denied URL, reason, workflow code, and run id. On `/run/bot`, the same check runs before the run exists: an unsafe URL returns `400` `{ "error": "invalid_callback_url", "message": "The callback URL is not allowed." }` and creates nothing. The client never sees the resolved address. `send_to_user` checks the stored URL again before each POST (**BRA419**). |

Configure harness callback hosts in `brain-compose.yml` before using async or bot runs:

```yaml
allowed-callback-domains:
  - app.example.com
```

---

## Bot mode

How to shape the conversation, the async task, and the app UI, and how to resume after the session times out, is **BRA421**. A bot run can wake this same run later with `set_reminder` (**BRA422**). Sync and async runs cannot. This section is the HTTP contract.

### `POST /workflows/{code}/run/bot`

Starts a run that is queued like async and left open like a sync chat. The call returns as soon as the run is queued. Each turn runs in the background. A successful turn settles `AwaitingInput`, so the same run takes the next user message. There is no SSE stream.

Heartbeat and schedule fields (`max_runs`, `heartbeat_cadence_minutes`, `scheduled_start_utc`) are ignored, the same as `/run/sync`.

`callbackUrl` is optional. When set, it is stored on the run for `send_to_user` (**BRA419**). The async completion webhook is never posted for a bot run. Omit it and the run still starts; `send_to_user` then has nowhere to deliver. An unsafe URL is rejected before the run is created (see [Callback SSRF rules](#callback-ssrf-rules)).

`resumeRunId` follows the same rules as `/run/sync`. The copied history is on this new run, and the first turn runs in the background.

Response `202 Accepted`:

```json
{
  "runId": "44291...",
  "status": "queued"
}
```

Enqueue refusals match `/run/async`: `404` when the workflow code does not resolve, `409` when the invocation is refused (rate limit or recursion), `402` when the organisation is out of credit or over a spend limit, and `400` when a supplied entity or unit of work does not resolve. A `userId` that is not a user of this brain is `404` before the run starts.

The run's initiation method is `BotApi`. The admin UI shows that as **Bot**.

After a successful turn the run is `AwaitingInput` with an `expiresDateUtc`, and the caller reads the reply from `GET /runs/{id}/telemetry` (or from a `send_to_user` delivery). A model or tool error settles `Failed`. The HTTP call has already returned, so a long turn keeps running with no client socket. Close the session with `POST /runs/{id}/complete`. Stop the current turn and leave the session open with `POST /runs/{id}/stop`.

### Continuing a bot session

`POST /runs/{id}/messages` uses the same body as a sync continuation. On a bot run the response is `202`, not a stream:

```json
{
  "runId": "44291...",
  "status": "queued"
}
```

| Status | When |
|---|---|
| `202 Accepted` | The next turn is queued. Body is `{ "runId", "status": "queued" }`. |
| `404 Not Found` | No run with that id belongs to the brain. |
| `409` `run_not_continuable` | Status is `Completed` or `Failed`. The same code and message as a closed sync session. |
| `409` `run_mid_turn` | The in-flight turn has not stored its input yet, or the run is `Scheduled` or `AwaitingApproval`. Send the message again once the turn has started, or after approval. |
| `500` `turn_not_queued` | The run accepted the message but the next turn could not be queued. The run has been set to `Failed`. Body is `{ "error": "turn_not_queued", "message": "The next turn could not be queued. The run has been failed." }`. |

A message that arrives while the turn is `Queued` or `Running`, once that turn has stored its input, aborts that turn and queues the new one. The run is not failed. Finished tool calls and their results stay. A tool call that had no result is closed with the tool result `Aborted before completion.` An unfinished assistant reply stays on the run for audit, with stop reason `aborted`, and is left out of the next prompt. The replacement turn then runs.

A sync session is unchanged: a message while the turn is `Running` or `Queued` is `409` `run_mid_turn`, and that turn is not aborted.

### Workflow-tool children of a bot

A workflow-tool child run whose parent chain reaches a bot run settles `AwaitingInput` after a successful turn, so `manage_tool_call` can send it another message later. A child of a sync or async run still settles `Completed`. A child under a bot that is stopped, or whose turn was replaced, does not hand its reply up.

When the child settles, the reply is injected into the first bot ancestor as a user turn:

```text
<subworkflow_result run_id="{childRunId}" workflow="{code}" status="completed">
{reply}
</subworkflow_result>
```

`status` is `failed` when the child failed, and `awaiting_input` when the child stayed open. A synchronous descendant (one that is not running in the background) waits while that bot turn is still the one making the call, and is delivered when the turn ends. The wait retries about every 15 seconds for up to 30 minutes, then the message is dropped. An asynchronous child runs in the background, so a bot turn that is already running is aborted and replaced, the same way as a new user message.

When a descendant calls `send_to_user`, the text is injected into the first bot ancestor the same way, as a message from that child task:

```text
<subworkflow_message run_id="{childRunId}" workflow="{code}" type="status">
{text}
</subworkflow_message>
```

`type` is `status` or `message`. The bot still decides what the user sees (**BRA419**).

### `manage_tool_call` modes

The poll is unchanged when `mode` is omitted or `response`. Two further modes start or stop a turn. A workflow caller may address only its own child runs. An MCP caller may address any run in the brain, the same scope as the response poll. See **BRA214** for when the tool appears.

| `mode` | Required | What it does |
|---|---|---|
| `response` (default) | `run_id` | Reads the result. Still running, waiting for approval, and the finished reply behave as before (**BRA218**). |
| `message` | `run_id`, `text` | Sends `text` and starts that run's next turn. A turn already in progress is aborted first, once its input is stored. |
| `abort` | `run_id` | Stops the current turn and leaves the run open. A run that had already finished reports that and changes nothing. |

`message` stores a user turn:

```text
<parent_message run_id="{callerRunId}">
{text}
</parent_message>
```

An MCP call has no caller run, so the tag is `<parent_message>` with no `run_id`. The tool result tells the caller to call `manage_tool_call` with that `run_id` to read the reply, abort the run, or send another message. A finished run cannot take a message. A run that is `AwaitingApproval` or `Scheduled` asks the caller to try again later. When the async call was made from a bot, or from a workflow under a bot, the kick-off text says the result will be posted back to the bot and includes the run id.

An unknown `mode` is an error: `'mode' must be response, message or abort.` Arguments that are not JSON stay on the response poll, which reports the bad arguments itself.

---

## Chat Sessions

A synchronous run, and a bot run, is a **chat session**: it is the *same* run for the whole conversation. Each turn appends to that run's message history, and the engine replays that stored stack on every subsequent turn — user text, assistant text, tool calls, and tool results — so the assistant still has the results it already fetched. Compaction is what removes a span: those messages stay on the run for audit and the summary takes their place in the prompt. There is no separate session id: the **run id** (from the sync `run_started` event, or from the bot `202` body) *is* the session. Bot turns run in the background; the wire format for those continuations is in [Bot mode](#bot-mode). The rest of this section is the sync stream.

**Lifecycle.** A session moves through:

```
Running  →  AwaitingInput  ⇄  Running (next turn)  →  Completed
                    │
                    └──────────→  Completed (explicit close, or inactivity timeout)
```

After each successful turn the run settles at `AwaitingInput` (open) with an `expiresDateUtc`. It is closed to `Completed` when you call `complete`, or automatically when its inactivity timeout passes (see [Session timeout](#session-timeout)). Manual **Run eval** can target a `Completed`, `Failed`, or `AwaitingInput` run (BRA207). Automatic evals still fire on `Completed`.

**Cost and billing.** Each turn (including a sync call that leaves the run `AwaitingInput`) recalculates the run's LLM cost from its messages. OpenRouter turns that stored provider-billed `usage.cost` on every token-bearing message use that sum; otherwise cost is tokens × the organisation price for the run's model (OpenRouter: provider `openrouter` and the catalogue id). `telosbrain/…` is priced by Telos at **2×** the official list rate and debited from organisation brain credit. Do not add your own price row for it. Daily time-based charges include open sessions: a nightly charge bills the runtime not yet billed, so a chat that stays open is charged that day and a later continuation only bills the new remainder.

### `POST /runs/{runId}/messages` — continue a session

Posts the next user message to an open session. A sync session streams the turn as SSE, in the identical wire format to `/workflows/{code}/run/sync` (including a leading `run_started`). A bot session returns `202` and runs the turn in the background — see [Continuing a bot session](#continuing-a-bot-session). The run reuses its own entity / unit-of-work scope; the only per-turn input is the message.

```json
{
  "inputMessage": "And what about next quarter?"
}
```

Validated before the stream commits, so these are real HTTP statuses:

| Status | When |
|---|---|
| `200` (stream) | A sync session is open (`AwaitingInput`) and the turn is streaming. |
| `202 Accepted` | A bot session queued the next turn. See [Continuing a bot session](#continuing-a-bot-session). |
| `404 Not Found` | No run with that id belongs to the brain. The body is `{ "error": "No run with id '…' was found." }`. |
| `409 Conflict` | The run cannot take another message. The body is `{ "error": "<code>", "message": "…" }` **before** any SSE headers. |

`409` codes:

| `error` | When | `message` |
|---|---|---|
| `run_mid_turn` | Status is `Running` (or `Queued`): a turn is already in progress. | The run has a turn in progress; wait for it to finish. |
| `run_not_continuable` | Status is `Completed` or `Failed`. The session is closed. | `This session is closed and cannot be continued.` |

These are HTTP JSON bodies, not SSE `error` events. On `run_not_continuable`, start a **new** sync run with `resumeRunId` (see below). Do not post another message to the closed run. `run_mid_turn` is the same token `POST /runs/{runId}/complete` returns when a turn is still in progress.

A turn started here re-arms the session's `expiresDateUtc` from the moment it finishes, so an actively used session never times out.

### Resume a finished session

A finished run stays finished. To keep talking, start a new sync or bot run that copies the previous conversation:

```http
POST /workflows/{code}/run/sync
Content-Type: application/json

{
  "inputMessage": "And what about next quarter?",
  "resumeRunId": "44291...",
  "resumeMethod": "exclude_tools"
}
```

`resumeMethod` defaults to `exclude_tools` when `resumeRunId` is set and the method is omitted. Omit `resumeRunId` — or send it empty — and the call starts a fresh run with no copied history, even if `resumeMethod` is present. The new run uses the **requested** workflow's instructions. Its system prompt is the rendered text stored on the source run when that run has one; otherwise `system-prompt-code` on the requested workflow is rendered and stored. Those instructions are stored before the copied messages. The new input follows the copied history. Entity, unit of work, inbox entry, variables, and `caller_jwt` come from this request only. The new run is not recorded as a child of another run.

| Source status | Result |
|---|---|
| `Completed` or `Failed` | Allowed. History is copied, then the new `inputMessage` is the first turn. |
| `AwaitingInput` | `409` `{ "error": "run_still_open", "message": "This session is still open. Continue it with POST /runs/{id}/messages." }` |
| `Running`, `Queued`, or `Scheduled` | `409` `{ "error": "run_mid_turn", "message": "This session has a turn in progress." }` |
| Unknown id, or another brain | `404` `{ "error": "No run with id '…' was found." }` |
| `resumeRunId` omitted or empty | Fresh run. `resumeMethod` is ignored. Same as a request with no resume fields. |
| Unknown `resumeMethod` when `resumeRunId` is set | `400` `{ "error": "invalid_resume_method", "message": "resumeMethod must be exclude_tools, all_messages, or summary." }` |

| `resumeMethod` | What is copied |
|---|---|
| `exclude_tools` (default) | Every conversational user message and every assistant text message. Tool calls are kept, including their arguments. Each tool result is replaced with `[Cleared by context management]`, the same shape as Anthropic `clear_tool_uses_20250919`: the model can see that it made the call and that the result was removed. Thinking and failed attempts are dropped. Compaction summaries are kept as `<context_summary>`. Later turns replay this shape. |
| `all_messages` | Active `user`, `assistant`, `tool`, and `compaction` messages, including tool name and tool-call id. Later turns keep replaying those tool calls and results until compaction removes that span. |
| `summary` | The brain's `COMPACTION` workflow summarises the whole previous transcript. The summary is stored as a `compaction` message on the **new** run. The previous run is not modified. If there is no COMPACTION workflow, or summarisation fails after one retry, the call returns `400` `{ "error": "resume_summary_failed", "message": "The previous session could not be summarised." }` and no chat run is created. Compaction cost sits on the nested COMPACTION run. |

Every method also copies the source run's stored system prompt when it has one. The summary still replaces the transcript; the system prompt is copied as well.

Messages already superseded by compaction are not copied. The previous run's workflow instructions are not copied. The previous run's system prompt is copied when it was stored. A source run with no stored system prompt renders the requested workflow's `system-prompt-code` and stores that result.

Client flow: while the session is `AwaitingInput`, keep calling `POST /runs/{runId}/messages`. When that returns `run_not_continuable`, drop the old run id as the session handle and start a new `/run/sync` or `/run/bot` with `resumeRunId` set to it. A `Failed` source is resumed the same way as a `Completed` one. An open session is not resumed; continue it instead.

### `POST /runs/{runId}/stop` — stop an in-flight turn

Stops the current turn if it is `Queued` or `Running` and leaves the session **open** (`AwaitingInput`) so you can send another message. This is not the same as `complete`: the run is not closed and is not evaluated automatically.

Response `200 OK`:

```json
{
  "runId": "44291...",
  "status": "AwaitingInput"
}
```

| Status | When |
|---|---|
| `200 OK` | The turn was stopped, or the run had already settled (idempotent). |
| `404 Not Found` | No run with that id belongs to the brain. |

Stopping aborts the in-flight turn, including any model request that is still in progress. Any assistant text already written stays on the run. The session timeout is re-armed from the moment of the stop. A connected SSE stream ends once the turn leaves `Queued` / `Running`.

A client disconnect on `/run/sync` or a sync `/messages` (closed socket) still **fails** the run. Comment keep-alives keep the stream alive through long tool waits; they do not change this contract. If a turn may run longer than the client can stay connected, use `/run/async` for one shot, or `/run/bot` when the same run must take later messages. A bot turn has no socket, so closing the HTTP call does not fail it.

To close the session after stopping, call `POST /runs/{runId}/complete`.

### `POST /runs/{runId}/complete` — close a session

Closes an open session, transitioning it to `Completed` so it becomes eligible for
learning evaluation (**BRA207**). If the brain has a `type: EVAL` workflow
whose `workflowrun:complete` trigger carries a learning-mode qualifier,
an eval is enqueued automatically. Omit the trigger (or leave it
unqualified) for manual-only. Start or fetch that eval yourself with
`POST /runs/{runId}/eval` on this API (see [Run evals](#run-evals)). The
admin UI **Run eval** button (`POST /brains/{instance}/runs/{runId}/eval`
on the Management API) is the same kind of start, and it can start again.
Both ignore the trigger.

Response `200 OK`:

```json
{
  "runId": "44291...",
  "status": "Completed"
}
```

Idempotent: closing an already-`Completed` session also returns `200`. Returns `404 Not Found` when no such run belongs to the brain, and `409 Conflict` `{ "error": "run_mid_turn", "message": "…" }` when a turn is still in progress — call `stop` first if you need to close immediately.

### Session timeout

An open session that is neither continued nor closed is swept to `Completed` once its `expiresDateUtc` passes, so abandoned chats do not linger. The inactivity window is set per workflow via the `session-timeout` frontmatter field (in minutes; see **BRA217**); when a workflow declares none, the engine default of **30 minutes** applies. The window is measured from the end of the most recent turn and re-armed on every continuation.

---

## Telemetry

### `GET /runs/{id}/telemetry` — run telemetry (OTEL)

Returns the full telemetry for a workflow run, projected to the [OpenTelemetry Semantic Conventions for Generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/). Each persisted turn becomes a span; token usage maps to `gen_ai.usage.*` and tool calls to `gen_ai.tool.*`.

Response `200 OK`:

```json
{
  "runId": "44291...",
  "workflowId": "9c1a...",
  "entityId": "3f0c...",
  "unitOfWorkId": "7b2d...",
  "workflowName": "Sales chat",
  "workflowPath": "workflows/sales-chat.md",
  "entityName": "Acme",
  "unitOfWorkName": "Onboard",
  "status": "Completed",
  "createdAt": "2026-07-09T07:10:00Z",
  "completedAt": "2026-07-09T07:10:04Z",
  "resource": {
    "gen_ai.system": "telos-brain",
    "gen_ai.request.model": "anthropic/claude-sonnet-5-5",
    "gen_ai.system_instructions": [
      { "type": "text", "content": "You are the sales assistant for Acme." }
    ],
    "telos.thinking.mode": "effort",
    "gen_ai.request.temperature": 0.2,
    "gen_ai.request.top_p": 0.9,
    "gen_ai.request.top_k": 40,
    "gen_ai.request.min_p": 0.05,
    "gen_ai.request.presence_penalty": -0.5,
    "telos.workflow.name": "Sales chat",
    "telos.workflow.code": "WF-SALES",
    "telos.workflow.path": "workflows/sales-chat.md",
    "telos.entity.name": "Acme",
    "telos.unit_of_work.name": "Onboard"
  },
  "totals": {
    "gen_ai.usage.input_tokens": 1820,
    "gen_ai.usage.output_tokens": 430,
    "cacheRatePercent": 85,
    "gen_ai.embeddings.count": 2,
    "telos.turns.used": 3,
    "telos.turns.max": 15
  },
  "spans": [...]
}
```

Resource / totals extensions (Telos-specific, alongside GenAI semantic conventions):

| Attribute | Notes |
|---|---|
| `gen_ai.request.model` | Fully-qualified model the run executed against (`provider/model`) |
| `gen_ai.system_instructions` | Rendered system prompt stored on the run, and only when that text was sent as the provider system message. A JSON array of parts, `[{ "type": "text", "content": "<rendered text>" }]`. Omitted when the run has no stored system prompt. A workflow with no `system-prompt-code` sends no system message on any provider, including a local runner; its instructions stay the first user message. Not also emitted as a span. The system prompt is a message on the run and is deleted with the other messages once the run's retention date has passed. |
| `gen_ai.embeddings.count` | Embeddings generated in the run (always present on `totals`). OTEL standardises `gen_ai.embeddings.dimension.count` (vector size) only; this is the count of embeddings produced. |
| `cacheRatePercent` | Whole percent: cache reads / (uncached input + cache reads + cache writes). Null when all three are zero. |
| `gen_ai.request.temperature` | Workflow sampling temperature. Omitted when the workflow does not set one, so the provider default is not reported as `0` or `null`. `0` is included when the workflow set it. Read from the current workflow, the same way as thinking mode. |
| `gen_ai.request.top_p` | Workflow top-p. Omitted when unset. `0` is included when set. Read from the current workflow. Reported even when the provider request omitted the field. |
| `gen_ai.request.top_k` | Workflow top-k. Omitted when unset. `0` is included when set. Read from the current workflow. |
| `gen_ai.request.min_p` | Workflow min-p. Omitted when unset. `0` is included when set. Read from the current workflow. Not an official OTEL key. |
| `gen_ai.request.presence_penalty` | Workflow presence penalty. Omitted when unset. `0` is included when set. Read from the current workflow. |
| `telos.thinking.mode` | Workflow thinking mode (`none` \| `adaptive` \| `extended` \| `effort`) |
| `telos.workflow.name` | Workflow title (falls back to code). Also on the payload as `workflowName`. |
| `telos.workflow.code` | Workflow deploy code |
| `telos.workflow.path` | Brain-root-relative schema path of the executed workflow (e.g. `workflows/ask-for-advice.md`). Prefers the path captured at deploy; falls back to `workflows/{code}.md`. Also on the payload as `workflowPath`. |
| `telos.entity.name` | Entity name the run executed against (nullable) |
| `telos.unit_of_work.name` | Unit-of-work title the run executed against (nullable) |
| `telos.turns.used` | Completed assistant loop steps (excludes retries / `max_tokens` attempts) |
| `telos.turns.max` | Effective max-turns cap for the run (workflow value or engine default 10) |

Span attributes:

| Attribute | Notes |
|---|---|
| `gen_ai.message.role` | `user` \| `assistant` \| `tool` \| `compaction` \| `callback`. A stored system prompt is not a span; it is `gen_ai.system_instructions` on the run resource. |
| `gen_ai.message.content` | Message content. The reply, not the thinking. |
| `telos.message.thinking` | The model's thinking text for this turn, when it was captured. Omitted when the turn stored none. `thinking: none` does not capture text, even if the model thought. This endpoint includes the full text. An eval does not read this document: `{{run.telemetry}}` is the run export, and the same text is on each message as `thinking` (**BRA204**). |
| `gen_ai.usage.input_tokens` / `output_tokens` | Per-turn token counts |
| `gen_ai.usage.cache_read_input_tokens` / `cache_creation_input_tokens` | Present only when the provider reports prompt-cache usage |
| `gen_ai.tool.name` / `gen_ai.tool.call.id` | Present only on tool-call and tool-result turns |
| `gen_ai.tool.duration_ms` | Wall-clock milliseconds the tool took, on the tool-result turn only. Omitted when no duration was captured. |
| `telos.callback.url` / `telos.callback.outcome` / `telos.callback.status_code` / `telos.callback.response` | Present on `role=callback` turns written after an async completion webhook or a `send_to_user` POST. `outcome` is `succeeded` or `failed`. `status_code` is the receiver's HTTP status (omitted when the call produced no HTTP response). `response` is the receiver's body, or the error text when there was no HTTP response. These messages are not sent back to the model. The stored bot callback URL itself is not a telemetry field. |
| `gen_ai.embeddings.count` | Embeddings generated for this turn (usually the assistant tool-call turn). Omitted when unused. |
| `gen_ai.response.finish_reason` | Provider stop reason on assistant turns (`end_turn` \| `tool_use` \| `max_tokens` \| ...) |
| `gen_ai.request.max_tokens` | The output token cap the attempt ran with; doubles per output-token retry |
| `error.message` | Present only on a failed / truncated assistant attempt |

An output-token retry (see **BRA217** `output-tokens`, the ordered per-attempt cap list) is not merged away: each attempt is its own assistant span carrying its `finish_reason` (`max_tokens` on a truncated attempt), the `max_tokens` cap it used and its consumed tokens, so a three-cap list that keeps truncating yields two truncated attempt spans before the final one. If that final attempt is still `max_tokens`, the run status is `Failed`.

Returns `404 Not Found` if the run does not belong to the brain.

### `GET /units-of-work/{id}/telemetry` — unit-of-work telemetry

Merges the unit of work's context and data logs into a single sequential stream.

**Ordering:** by event `date`, then record type (Context before Data) for identical timestamps, then `createdAt`.

Response `200 OK` — array of entries. Fields not applicable to a record type are `null`:

```json
[
  {
    "recordType": "Context",
    "date": "2026-07-09T07:06:00Z",
    "source": "agent",
    "title": "Draft created",
    "message": "Initial draft generated from template",
    "type": null,
    "body": null,
    "createdAt": "2026-07-09T07:06:00Z"
  },
  {
    "recordType": "Data",
    "date": "2026-07-09T07:06:30Z",
    "source": "tool:crm_lookup",
    "title": null,
    "message": null,
    "type": "tool_response",
    "body": "{ ... }",
    "createdAt": "2026-07-09T07:06:30Z"
  }
]
```

Returns `404 Not Found` if the unit of work does not belong to the brain.

---

## Run evals

### `POST /runs/{runId}/eval` — start or fetch the eval for a run (BRA622)

Starts the learning eval (**BRA207**, every active `type: EVAL` workflow,
for example `WF-EVAL-RUN`) for one workflow run, or returns the eval that
already exists. `runId` is the run's GUID id or its lowercase 8-character
reference (`[a-z0-9]{8}`). No request body. The brain is the one on the API
key; a run that belongs to another brain, or a deleted run, is `404`.

The trigger on the eval workflow is ignored, the same way the admin **Run
eval** button ignores it. The first call starts one eval run per active
`EVAL` workflow. `evalRunId` in that response is the first of those runs
(workflows are ordered by code). Each eval run is linked to the run it
grades by `ParentWorkflowRunId`, the same link the admin run detail uses.

A later call does not start another eval. If any eval for the run is
still in flight, the response is `eval_running`, including when another
eval for that run has already finished. Grades and `results` are returned
only when every eval has settled, and they come from the latest one.

| State | HTTP | `status` |
|---|---|---|
| No eval yet — the eval workflows are started | `202` | `eval_started` |
| An eval is `Queued`, `Scheduled`, `Running`, `AwaitingApproval`, or `AwaitingInput` | `200` | `eval_running` |
| No eval is in flight, and the latest eval run completed | `200` | `eval_finished` |
| No eval is in flight, and the latest eval run failed (not restarted) | `200` | `eval_failed` |

Started / running (`message` is `Eval started` or `Eval running`):

```json
{
  "runId": "44291...",
  "runReference": "ab12cd34",
  "status": "eval_running",
  "message": "Eval running",
  "evalRunId": "9f3c..."
}
```

Finished (`eval_failed` has the same shape; `message` is `Eval failed`):

```json
{
  "runId": "44291...",
  "runReference": "ab12cd34",
  "status": "eval_finished",
  "message": "Eval finished",
  "evalRunId": "9f3c...",
  "workflowGrading": 82,
  "skills": [
    { "skillCode": "BRA111", "grading": 70 },
    { "skillCode": "BRA222", "grading": null }
  ],
  "results": "Final message from the eval run"
}
```

- `workflowGrading` is the subject run's grade (`set_run_grading`). It can
  be `null` when the eval finished without grading.
- `skills` is one entry per skill the subject run loaded (`SkillUsages`,
  first-use order). `grading` is the score `set_skill_grading` wrote, or
  `null`. A failed-over load is omitted when the skill also has a current use.
- `results` is the latest eval run's final assistant message: the last
  assistant row that is not a tool call and not a phase or status line.
  It can be `null`.
- On `eval_failed`, grades and `results` are whatever was recorded. The
  call does not start a replacement eval.

Errors:

| HTTP | `error` | When |
|---|---|---|
| `404` | `No run with id '…' was found.` | Unknown id or reference, another brain's run, or a deleted run. The sentence is the `error` field. An uppercase reference does not match. |
| `409` | `run_not_evaluable` | The run is not `Completed`, `Failed`, or `AwaitingInput` (so `Queued`, `Running`, `Scheduled`, and `AwaitingApproval` are refused), or the run is itself an eval. Body also has `message`. |
| `409` | `no_eval_workflow` | The brain has no `EVAL` workflow. Body also has `message`. |
| `402` | `out_of_credit`, `daily_spend_limit_reached`, or `monthly_spend_limit_reached` | The credit or spend-limit gate refused the start. Body is `{ "error", "message" }`. |

The admin **Run eval** button (`POST /brains/{instance}/runs/{runId}/eval`,
Management API) still allows re-evaluation. This endpoint does not.

## Endpoint Summary

| Method | Path | Purpose | Success |
|---|---|---|---|
| `POST` | `/workflows/{code}/run/sync` | Run workflow, stream SSE, open a chat session | `200` (stream) |
| `POST` | `/workflows/{code}/run/async` | Queue workflow run; POST `callbackUrl` when it finishes | `202` |
| `POST` | `/workflows/{code}/run/bot` | Queue a bot run that stays open between turns | `202` |
| `POST` | `/runs/{id}/messages` | Continue an open chat session (sync streams SSE; bot returns JSON) | `200` (stream) or `202` |
| `POST` | `/runs/{id}/stop` | Stop an in-flight turn and leave the session open | `200` |
| `POST` | `/runs/{id}/complete` | Close an open chat session | `200` |
| `POST` | `/runs/{id}/eval` | Start the eval for a run, or return running / results | `202` or `200` |
| `GET` | `/runs/{id}/telemetry` | Run telemetry (OTEL GenAI) | `200` |
| `GET` | `/units-of-work/{id}/telemetry` | Merged context/data telemetry | `200` |