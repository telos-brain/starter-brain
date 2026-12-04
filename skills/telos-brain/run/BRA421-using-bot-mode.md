---
name: Using Bot Mode
code: BRA421
version: 4
description: How to build a bot on Telos Brain — a multi-turn conversation
  workflow, an async task workflow that does the work, send_to_user as the
  only text the user sees, set_reminder to wake the same run later, and the
  app UI that stores callback deliveries. Includes how to resume a bot with
  the resume API after the session times out. The HTTP contract is BRA403.
  The tool contracts are BRA419 and BRA422.
---

# Using Bot Mode

Bot mode is a chat. The user takes many turns, and the bot takes many turns, on one run. The run id is the session. The brain does not draw the screen. The app stores what the bot sends and renders its own interface.

This skill is how those pieces fit together, and how the screen should behave. The HTTP contract (start, continue, callback URL, child hand-over, resume) is **BRA403**. The `send_to_user` tool is **BRA419**. Waking the same run later is **BRA422**. Workflow and tool authoring are **BRA217** and **BRA214**.

The starter brain ships a worked example in `workflows/bot-mode/` and `tools/execution/bot-mode/`. Copy that shape, then put the real tools on the task.

## Two workflows

| | Conversation | Task |
| --- | --- | --- |
| File | `workflows/bot-mode/bot.md` | `workflows/bot-mode/task.md` |
| Code | `WF-BOT` | `WF-BOT-TASK` |
| Type | `RUNNABLE` | `TOOL` |
| Who starts it | The app, with `POST /workflows/WF-BOT/run/bot` | The conversation, via the `run_task` tool |
| What it is for | Stay available. Answer a quick turn. Dispatch real work. | Do the job. |

`run_task` (`tools/execution/bot-mode/run-task.yml`) is a workflow tool with `execution-mode: async`. Its parameter `request` is passed into the task as `{{input.request}}`. The call returns immediately. The conversation does not wait, and it does not poll.

When the task finishes, the platform posts the outcome back into the conversation as a user turn. A `send_to_user` call made by the task is also handed to the conversation, not posted to the app. The conversation decides what the user sees and sends that with its own `send_to_user`. That second call is the one that hits the callback URL. **BRA403** (workflow-tool children of a bot) and **BRA419** (descendant hand-over).

Put every tool the work needs on the task. The conversation keeps the tools for a quick lookup: memory, web search, web fetch, the journal, `send_to_user`, and `run_task`. This starter has no application tools, so the task does whatever `request` asks with memory, the web, and the journal. A real bot adds its own tools to `WF-BOT-TASK` and leaves the conversation thin.

Both workflows share `workflows/bot-mode/system-prompt.md` (`WF-BOT-SYSTEM-PROMPT`). It is the sample best practice for this shape: the user never sees assistant text, a status goes out when a person is waiting and the answer is not ready or when long work hits a milestone (a result, a decision, a blocker, or a changed plan), and the answer goes out with `send_to_user`. It is a sample. It does not import product-specific behaviour from any one assistant.

## Waking the same run later

The conversation can ask to be woken on this same run. Put `set_reminder` on the conversation workflow, not on the task. Pass a number of minutes and the reminder text. When that time arrives, the conversation takes another turn with the reminder as a user message. The user does not see that message. If they should hear about it, the conversation sends it with `send_to_user`.

The wait cannot be longer than the conversation workflow's `session-timeout`. One reminder is waiting at a time. Calling the tool again replaces it. A task workflow cannot set the reminder. **BRA422**.

## What the user sees

Assistant text is private. The app must not render it, and must not render tool calls. The user sees only `send_to_user` deliveries.

| `type` | What it is | What the app does |
| --- | --- | --- |
| `status` | A short progress line. Transient. | Show it on its own, with an animation that reads as thinking. |
| `message` | A response the user keeps. | Append it to the thread and hide the status. |

The app provides the callback URL when it starts the bot. Each delivery is one POST of `{ "type", "text" }` to that URL (**BRA419**). There is no stream. The app is responsible for staying up to date from those callbacks.

Rules for the screen:

- Store every callback. The thread is that store, not the run transcript.
- Show at most one status. A new status replaces the previous one. Never stack them.
- A `message` hides the status completely. The status is not kept in the thread.
- Show every `message`, in order. Those are the bot's responses.
- The composer stays usable. The user's next turn is `POST /runs/{runId}/messages`. A message sent while a turn is still running replaces that turn (**BRA403**), which is what makes it feel like a chat rather than a locked job.

The callback host has to be allowed. The starter allowlist is `localhost`, `127.0.0.1`, and `host.docker.internal`. Add a production host under `allowed-callback-domains` in `brain-compose.yml` before the app leaves the local machine (**BRA403**, **BRA213**).

## The turn, in practice

1. The app starts `WF-BOT` in bot mode with the user's text and the callback URL. The `202` body carries the run id. Store it. That id is the session.
2. The bot's first action is `send_to_user`. A quick answer is a `message`. Anything longer starts with a `status`.
3. Work that needs more than a couple of tool calls is `run_task`. The bot tells the user it has started, then ends its turn.
4. Task statuses arrive back at the bot, and the bot relays each one as a `status`. The task's final reply arrives as `<subworkflow_result>`. The bot sends that as a `message` unless it already relayed the same text.
5. The app updates the screen from the callbacks only.
6. The next thing the user types is `POST /runs/{runId}/messages` while the run is `AwaitingInput`.

`WF-BOT` sets `session-timeout: 30`. An open session that nobody continues is closed after 30 idle minutes, measured from the end of the last turn. Every continuation re-arms it. The default when a workflow omits the field is 30 minutes (**BRA217**).

## Resume after a timeout

A timed-out session is `Completed`. It stays finished. `POST /runs/{id}/messages` then returns `409` with `run_not_continuable`. Do not keep posting to that id.

Start a new bot run that copies the closed conversation. Send the callback URL again. It belongs to the new run, and `send_to_user` has nowhere to deliver without it.

```http
POST /workflows/WF-BOT/run/bot
Content-Type: application/json

{
  "inputMessage": "The user's new message",
  "callbackUrl": "https://app.example.com/bot/callback",
  "resumeRunId": "44291...",
  "resumeMethod": "exclude_tools"
}
```

The `202` body is a new run id. Replace the stored session id with it. The messages already on screen stay; they live in the app. The resume copies the brain's transcript so the bot still remembers. Do not rebuild the thread from assistant messages on the new run.

Use the same call when the closed run is `Failed`. An open run is not resumed. Keep calling `POST /runs/{id}/messages` while it is `AwaitingInput`.

| `resumeMethod` | When to use it |
| --- | --- |
| `exclude_tools` | The usual choice, and the default when the method is omitted. The conversation is copied. Tool results are cleared, so a long tool trace is not replayed. |
| `all_messages` | The next turn depends on a tool result that is still in the transcript. |
| `summary` | The session is long enough that a summary is the right memory. Requires the brain's `COMPACTION` workflow (`WF-COMPACT` in this starter). |

`inputMessage` is the user's new turn, not a recap. If they have not typed yet, wait and resume when they do. Full status codes and the copy rules are **BRA403** (Resume a finished session). The same body works on `/run/bot` and on `/run/sync`.

## Example files

| File | Role |
| --- | --- |
| `workflows/bot-mode/system-prompt.md` | Shared system prompt. Invisible assistant text, status, and message. |
| `workflows/bot-mode/bot.md` | `WF-BOT`. The conversation. Run this in bot mode. |
| `workflows/bot-mode/task.md` | `WF-BOT-TASK`. The work. `{{input.request}}` is the job. |
| `tools/execution/bot-mode/run-task.yml` | `run_task`. Async workflow tool. Parameter `request`. |
| `tools/system-tools/send-to-user.yml` | `send_to_user` system tool. On both workflows. |
| `journals/bot-log.yml` | Brain-scoped journal the example reads and writes. |
| `tools/journals/` | Journal system tools (**BRA418**). |

## See also

- **BRA403** — `POST /workflows/{code}/run/bot`, continuations, timeout, resume
- **BRA419** — `send_to_user` parameters and the descendant hand-over
- **BRA422** — `set_reminder`, waking this same bot run after a delay
- **BRA418** — journals
- **BRA217** — `session-timeout`, `type: TOOL`, `system-prompt-code`
- **BRA214** — workflow tool `execution-mode: async` and `{{input.*}}`
- **BRA213** — `allowed-callback-domains`
