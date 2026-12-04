---
name: Get Current Date And Time System Tool
code: BRA423
version: 1
description: The get_current_date_and_time system tool — the current local
  date and time as one sentence. No parameters. Uses the entity's timezone
  variable, then the brain's TIMEZONE, then UTC. Load this when a workflow
  needs to know today's date or the time of day mid-run.
tools:
  - get_current_date_and_time
---

# Get Current Date And Time System Tool

This is an ordinary `system` tool (BRA214). Declaration lives under `tools/system-tools/get-current-date-and-time.yml`. This skill lists it in frontmatter `tools:` so a workflow that keeps it under `available-tools` can promote it via `get_skill`.

It is not injected into every workflow. A workflow opts in by listing `get_current_date_and_time` under `tools:` or `available-tools:`.

---

## `get_current_date_and_time`

| | |
| --- | --- |
| **Purpose** | Tell the model the current date and time where the user is |
| **When** | The answer depends on today's date, the day of the week, or the time of day |
| **YAML** | `tools/system-tools/get-current-date-and-time.yml` |

### Parameters

None. Call it with an empty object.

### Timezone

The first usable timezone wins:

1. The `timezone` variable on this run's entity (the key is matched without regard to case).
2. The brain's `TIMEZONE` environment variable (BRA202).
3. UTC.

Each value is an IANA timezone id, such as `Pacific/Auckland` or `Europe/London`. A missing or unrecognised value is skipped and the next one is tried.

To give one customer their own local time, set `timezone` on their entity. To set the default for the whole brain, set `TIMEZONE`.

### Returns

One sentence, with a 12-hour clock and the timezone id at the end:

```
It is currently Saturday 5 December 2026 at 11:06 am Pacific/Auckland
```

When no timezone is set, the sentence ends in `UTC`.

### When to use

- The user says "today", "tomorrow", "this week" or "tonight", and the answer depends on the actual date
- A long-running or bot-mode run needs the time now, not the time the run started

When the date only needs to be in the prompt once, at the start of the run, use the `{{now.local*}}` template tags instead (BRA204). Those use the brain's `TIMEZONE` only.

---

## Wiring it into a workflow

1. Include the `tools/system-tools/` group in `brain-compose.yml`.
2. Either inject `get_current_date_and_time` under workflow `tools:`, or list it under `available-tools:` and load this skill (`BRA423`) via `get_skill` to promote it.

---

## See also

- **BRA214**: system tool YAML
- **BRA202**: the brain `TIMEZONE` environment variable
- **BRA204**: `{{now.*}}` template tags
