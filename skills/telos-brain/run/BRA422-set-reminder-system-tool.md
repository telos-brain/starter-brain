---
name: Set Reminder System Tool
code: BRA422
version: 1
description: The set_reminder system tool — ask a bot-mode run to wake the
  same conversation after a number of minutes, with the reminder text delivered
  as a user message. A later call replaces the waiting reminder. Sync and async
  runs cannot use it. Load this when a bot workflow should check back later
  without the user sending another message. The bot run contract is BRA403.
tools:
  - set_reminder
---

# Set Reminder System Tool

BRA403 covers how a bot run is started and how the same run stays open for the next turn. This skill covers the system tool that asks that run to take another turn after a delay.

This is an ordinary `system` tool (BRA214). Declaration lives under `tools/system-tools/set-reminder.yml`. This skill lists it in frontmatter `tools:` so a workflow that keeps it under `available-tools` can promote it via `get_skill`.

It is not injected into every workflow. A workflow opts in by listing `set_reminder` under `tools:` or `available-tools:`.

**Scope:** the current run, and only when that run was started in bot mode. Arguments cannot name a run or a brain.

---

## `set_reminder`

| | |
| --- | --- |
| **Purpose** | Wake this same bot conversation after a delay, with a reminder the model can recognise |
| **When** | The run was started with `POST /workflows/{code}/run/bot`, and the bot should look at something again without waiting for the user |
| **YAML** | `tools/system-tools/set-reminder.yml` |

### Parameters

| Parameter | Required | Notes |
| --- | --- | --- |
| `minutes` | Yes | Whole minutes to wait. At least 1. Not longer than this workflow's `session-timeout` (30 minutes when the workflow does not set one — **BRA217**). Not more than 1440. A delay equal to the session timeout is allowed. |
| `text` | Yes | The reminder. Must not be blank. |

### Behaviour

1. Works only on a run started in bot mode. A sync run, an async run, or a child workflow gets an error and nothing is scheduled.
2. When the minutes have passed, this same run receives a new user message and takes another turn. The message is:

```xml
<reminder>
the reminder text
</reminder>
```

Treat the text inside the tag as a reminder this run set for itself. It is not something the user just typed, and it is not shown to the user on its own. If the user should hear about it, send that with `send_to_user` (**BRA419**).

3. One reminder at a time. Calling the tool again replaces the reminder that is still waiting. The reply says that it replaced the previous one.
4. A delay longer than the workflow's session timeout is refused. The run would already be closed, and a closed run is not woken. Raise `session-timeout` on the workflow when the reminder must wait longer.
5. A simulation of a bot run returns the set sentence and does not schedule a reminder.

### Returns

| Result | When |
| --- | --- |
| `Reminder set for 15 minutes.` | The reminder was accepted. One minute uses "1 minute". |
| `Reminder set for 15 minutes. It replaces the previous reminder.` | A reminder was already waiting, and this call replaced it. |
| `set_reminder can't be used in async/sync mode.` | This run was not started in bot mode. |
| `This workflow will timeout after 30 minutes, so a reminder cannot be set longer than 30 minutes.` | `minutes` is longer than the workflow's session timeout. The number in the sentence is that timeout. |
| `set_reminder 'minutes' must be a positive integer.` | `minutes` was 0 or negative. |
| `set_reminder 'minutes' cannot be more than 1440.` | `minutes` was above 1440, and the session timeout would have allowed it. |
| `set_reminder could not be set.` | The reminder was not scheduled. |
| A parameter error | Arguments were not JSON, `minutes` was missing or not a whole number, or `text` was missing or blank. |

On an error, carry on without a reminder. Do not claim one was set.

### When to use

- The bot should check back after a delay, on this same conversation, without the user sending another message.
- The plan has changed and the waiting reminder should be a different time or a different text. Call the tool again.

Do **not** use this tool on a sync or async run. Do **not** call it from a child workflow and expect the parent bot to wake. Do **not** set `minutes` longer than the workflow's session timeout. Do **not** use it to start a new run. The reminder continues this one.

---

## Wiring it into a workflow

1. Include the `tools/system-tools/` group in `brain-compose.yml`.
2. Either inject `set_reminder` under the bot workflow's `tools:`, or list it under `available-tools:` and load this skill (`BRA422`) via `get_skill` to promote it.
3. Start that workflow with `POST /workflows/{code}/run/bot` (**BRA403**).
4. Set `session-timeout` at least as long as the longest reminder the workflow will set (**BRA217**).

---

## See also

- **BRA421** — building the bot conversation and what the user sees
- **BRA419** — `send_to_user`, for telling the user about a reminder after it arrives
- **BRA403** — `POST /workflows/{code}/run/bot` and the open session
- **BRA217** — `session-timeout`
- **BRA214** — system tool YAML
