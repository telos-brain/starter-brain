---
name: Brain Principles
code: BRA105
version: 8
description: High-level principles for organising a Telos Brain — skills,
  tools, configuration, memory, and LLM budgets. Always inject when triaging
  learnings or editing the brain.
---

# Brain Principles

- **Organise, don't accumulate.** Structure matters as much as content. Prefer
  high-quality, well-organised information. When you add text, consider if you need to remove something
  or split the skill.
- **Progressive disclosure.** Skills have codes and live in categories. Keep
  each skill short; split when one skill covers too much. Reference related
  skills by code rather than inlining them — that is how further depth is
  loaded on demand. The same idea applies to tools: keep domain tools in
  `available-tools` and let the agent discover them. Schema how-to: **BRA212**.
- **Tools are mini-skills.** Prefer fixing the tool definition (description,
  parameter names/descriptions, response and error templates with variables and
  conditionals) over teaching the tool only in a skill. Tool defs sit in the
  system prompt — keep them tight, but make them sufficient. Write why and how
  the caller uses the tool. Leave matching rules and other internals out;
  that resilience belongs in the tool (**BRA214**).
- **Don't overfit one run.** Workflows repeat. Take the learning, but do not
  reconfigure for a single eval or flip-flop between one-off fixes. A learning
  entry is a data point. Which layer to change — workflow, tool definition,
  the data a tool returns, or a task for a person — is **BRA222**.
- **Categories are the lens.** Skill-book and blueprint category descriptions
  decide what belongs. Extract signal; discard noise. Skills hold transferable
  practices and processes — not personal or customer data. Memory holds scoped
  facts; match brain vs entity scope.
- **Facts in blueprints, events in journals.** A blueprint entry is what is
  true now and is replaced when it changes. A journal entry is what happened
  and is never overwritten. Do not log events into a blueprint or keep current
  facts only in a journal (**BRA418**).
- **Keep the conversation thin.** A bot's conversation workflow answers quick
  turns and dispatches; a task workflow does the work with the real tools. The
  user sees only what is sent with `send_to_user` (**BRA421**).
- **Manage the LLM; don't let the LLM manage us.** We give the model a budget
  and we enforce it. Use the boundaries we have: daily and monthly spend limits,
  max turns, output-token and thinking-token budgets, and run-rate caps (per
  hour or per minute). Tokens are an allocation, not an entitlement — raise a
  limit only when the work needs more, never because the model asked. How to
  set these in the schema — caching, compaction, cheaper models, tool
  payloads, and spend ceilings — is **BRA212**.
