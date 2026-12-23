---
name: Send to User System Tool
code: BRA419
version: 6
description: The send_to_user system tool — post a status update or a message
  to the user of a bot-mode run without ending the turn. Delivers to the
  callback URL stored by POST /workflows/{code}/run/bot. A descendant of that
  bot hands the text to the bot instead of posting. Load this when a bot
  workflow should speak to the user mid-turn. The bot run contract is BRA403.
tools:
  - send_to_user
---

# Send to User System Tool

BRA403 covers how a bot run is started, continued, and how its `callbackUrl` is stored. This skill covers the system tool that delivers text to that user while the turn is still going.

This is an ordinary `system` tool (BRA214). Declaration lives under `tools/system-tools/send-to-user.yml`. This skill lists it in frontmatter `tools:` so a workflow that keeps it under `available-tools` can promote it via `get_skill`.

**Scope:** the current run. The tool reads the run from the invocation. Arguments cannot name a run, a brain, or a URL.

---

## `send_to_user`

| | |
| --- | --- |
| **Purpose** | Send a status update or a message to the user of this bot conversation without ending the turn |
| **When** | The run was started with `POST /workflows/{code}/run/bot` and a `callbackUrl`, and the user should see something before the turn's final reply |
| **YAML** | `tools/system-tools/send-to-user.yml` |

### Parameters

| Parameter | Required | Notes |
| --- | --- | --- |
| `type` | Yes | `status` for a short progress update, or `message` for text the user should read. |
| `text` | Yes | The text to send. Markdown is allowed. It may be long. |

### Behaviour

On a bot run (started with `POST /workflows/{code}/run/bot`):

1. Requires `type` and a non-empty `text`.
2. Requires a callback URL stored on the run. The model is not shown that URL.
3. Checks the URL again with the same SSRF rules as BRA403 (scheme, allowlist, resolved address). A blocked URL is logged and the tool returns an error. The run stays as it is.
4. Queues one POST. The body is camelCase JSON `{ "type", "text" }`. The content type is `application/json`. Nothing from the payload is put on the query string.
5. One attempt only. A timed-out POST is not retried, so a delivery that did arrive is not shown to the user twice.
6. The attempt is recorded on the run against this tool call (outcome, HTTP status, receiver body). The run detail shows that delivery inside the `send_to_user` turn, not as its own message. The record stays on the run and in telemetry. It is not sent back to the model.

The tool returns as soon as the POST is queued. It does not wait for the receiver, and it does not end the turn.

On a descendant of a bot (a workflow-tool child, including a grandchild): the tool does not POST. The text is injected into the first bot ancestor as a user turn:

```text
<subworkflow_message run_id="{childRunId}" workflow="{code}" type="status">
{text}
</subworkflow_message>
```

The tag names the child task that sent the text (`run_id` and `workflow`). It does not say that the text was sent to the user. `type` is the same `status` or `message` the child passed. That bot decides what to tell the user. A synchronous descendant waits while the bot turn that is making this call is still running, and the text is delivered when that turn ends. For an asynchronous child, a bot turn that is already running is aborted and replaced (BRA403).

A run with no bot ancestor cannot send. The tool returns an error and the run is not failed.

### Returns

| Result | When |
| --- | --- |
| `Status sent to the user.` | `type` is `status` and the POST was queued. |
| `Message sent to the user.` | `type` is `message` and the POST was queued. |
| `Passed to the bot conversation that started this run.` | A descendant handed the text to its bot ancestor. |
| `message cannot be sent to user` | This run is not a bot run and has no bot ancestor, the bot run has no callback URL, the URL is not allowed, or the hand-over could not be queued. |
| A parameter error | Arguments were not JSON, `type` was not `status` or `message`, or `text` was empty. |

Carry on and put the answer in the reply when the tool returns `message cannot be sent to user`.

### When to use

- A bot turn will take a while and the user should see a short progress line (`type: status`)
- The user should read something now, and the model still has more work in this turn (`type: message`)

Do **not** use this tool to finish the turn. The turn's assistant reply is separate. Do **not** use it on a sync or async run that has no bot ancestor. Do **not** put the callback URL in the arguments.

---

## Wiring it into a workflow

1. Include the `tools/system-tools/` group in `brain-compose.yml`.
2. Either inject `send_to_user` under workflow `tools:`, or list it under `available-tools:` and load this skill (`BRA419`) via `get_skill` to promote it.
3. Start that workflow with `POST /workflows/{code}/run/bot` and a `callbackUrl` the brain is allowed to call (BRA403).

---

## Safety and scope

- **Run-scoped.** The callback URL is the one supplied to `POST /workflows/{code}/run/bot`. The model cannot choose a different URL.
- **Hidden URL.** The stored URL is not in the UI, the Management API, Execution info, telemetry fields, or the tool result.
- **SSRF-guarded.** Checked when the run starts, and again immediately before the POST. The error text does not include the URL or the resolved address.
- **One delivery attempt.** The POST is not retried.

---

## See also

- **BRA421** — building the bot, the task, the callback UI, and resuming after timeout
- **BRA422** — `set_reminder`, then use `send_to_user` if the user should hear about it
- **BRA403** — `POST /workflows/{code}/run/bot`, continuations, child hand-over, and `manage_tool_call` modes
- **BRA214** — system tool YAML
- **BRA213** — `allowed-callback-domains` in `brain-compose.yml`
