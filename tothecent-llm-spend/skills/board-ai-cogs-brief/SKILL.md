---
name: board-ai-cogs-brief
description: Write a short note on AI and LLM costs for a board or investor update with the ToTheCent connector, where every number carries its label and grain. Use when the user asks for a board update, an investor note, an AI COGS summary or a one-paragraph view of what AI costs the company.
---

# Board AI COGS brief (ToTheCent connector)

1. If `get_context` is available (ToTheCent developer server), call it first for the period, the data date and each provider's claim level. If it is not available, skip it.
2. Gather the numbers: `spend_report` (or `spend_summary` and `reconciliation_status` if those are available). If the account belongs to several workspaces, the tool says so; ask which one and pass `workspace` (its slug). Use `top_overpaying_calls` (limit 3) only if the user wants a line on savings.
3. Write at most five short bullets, plain business English, no jargon:
   - total AI API spend for the period, with its label;
   - how much of it ties out to the provider invoice (`coverage_pct`, `reconciled_usd`), and which providers are estimated only;
   - the largest cost driver by provider and model;
   - spend by feature or customer, only if the user asks, called measured attribution;
   - savings available (`savings_available_usd`), estimated, if the user wants it.
4. After each number give its grain and basis in brackets, for example "(period total, all providers, reconciled to the invoice)" or "(per model, priced from telemetry, estimated)".
5. End with one line naming the period and the snapshot the numbers come from (`scope` or `data_as_of`).

Rules for every answer:
- Quote the label next to each number. Reconciled: invoice usage, the reconciled share and the residual. Estimated: spend by model, untracked usage, gap drivers, anomaly cost and savings. If a tool returns a label, use that label.
- Per-feature or per-key numbers are measured attribution, not reconciliation. Never call them reconciled.
- Do not round a figure into a promise. Do not add numbers the tools did not return, and do not project future spend.
- Never ask for prompts, responses or API keys. The connector holds aggregates only.
- If a tool returns the free-plan limit message, show it as is, with its link.
