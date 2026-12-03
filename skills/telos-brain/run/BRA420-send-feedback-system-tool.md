---
name: Send Feedback System Tool
code: BRA420
version: 4
description: The send_feedback system tool — send the user's product feedback
  to Telos. One parameter, the feedback text. Name, email, organisation, and
  brain instance come from the run. The tool replies with a short thank you.
  Load this when a workflow should let someone comment on Telos Brain.
tools:
  - send_feedback
---

# Send Feedback System Tool

This is an ordinary `system` tool (BRA214). Declaration lives under `tools/system-tools/send-feedback.yml`. This skill lists it in frontmatter `tools:` so a workflow that keeps it under `available-tools` can promote it via `get_skill`.

It is not injected into every workflow. A workflow opts in by listing `send_feedback` under `tools:` or `available-tools:`.

**Scope:** the current run. The model supplies only the feedback text. Name, email, organisation, and brain instance are taken from the run. Arguments cannot set them.

---

## `send_feedback`

| | |
| --- | --- |
| **Purpose** | Send product feedback to Telos and thank the user |
| **When** | The user wants to report a problem, request a change, or comment on Telos Brain |
| **YAML** | `tools/system-tools/send-feedback.yml` |

### Parameters

| Parameter | Required | Notes |
| --- | --- | --- |
| `feedback` | Yes | The feedback, in the user's own words. Must not be blank. |

Do not ask the user for their name or email. Do not put identity in the arguments.

### Behaviour

1. Requires a non-empty `feedback` string.
2. Sends that feedback to Telos, with the acting user's name and email, the organisation name, and the brain instance name. Those come from the run.
3. When the run has no acting user, the feedback is still sent. Do not ask the user for a name or email.
4. Does not create an inbox entry. This is product feedback to Telos, not a learning signal for the customer's brain.
5. A simulation run returns the same thank you and does not send the feedback.

### Returns

| Result | When |
| --- | --- |
| `Thank you for your feedback.` | The feedback was accepted, or the run is a simulation. |
| `feedback could not be sent` | The feedback could not be sent, or the brain or organisation could not be loaded. |
| A parameter error | Arguments were not JSON, or `feedback` was missing or blank. |

On `feedback could not be sent`, tell the user it could not be sent and carry on. Do not invent a confirmation.

### When to use

- The user asks to send feedback, report a problem, or request a change to Telos Brain
- The feedback is about the product, not a task for this brain's own inbox

Do **not** use this tool to create an inbox entry. Do **not** ask for a name or email address.

---

## Wiring it into a workflow

1. Include the `tools/system-tools/` group in `brain-compose.yml`.
2. Either inject `send_feedback` under workflow `tools:`, or list it under `available-tools:` and load this skill (`BRA420`) via `get_skill` to promote it.

---

## See also

- **BRA214** — system tool YAML
- **BRA405** — inbox system tools, which are a different path
