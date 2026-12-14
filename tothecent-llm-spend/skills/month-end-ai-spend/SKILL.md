---
name: month-end-ai-spend
description: Close the month on LLM API spend with the ToTheCent connector - total spend, how much ties out to the invoice, cost anomalies and a list of items to explain. Use when the user asks for a month-end review, a month close or a monthly AI spend summary.
---

# Month-end AI spend (ToTheCent connector)

1. If `get_context` is available (ToTheCent developer server), call it first and note which sections cover the period and which cover the full history. If it is not available, skip it.
2. Spend: call `spend_summary` if it is available (group by `provider_model`), otherwise `spend_report`. Report total spend for the period and the top providers and models. If the account belongs to several workspaces, the tool says so; ask which one and pass `workspace` (its slug).
3. Coverage: call `reconciliation_status` if it is available, otherwise read the `reconciliation` block of `spend_report`. Report `coverage_pct`, `reconciled_usd`, `untracked_usd` and the residual against `tolerance_pct`.
4. Anomalies: call `anomalies` if it is available (limit 5 unless the user asks for more). Anomalies come from the detectors' full history, not only this month: never add them to the month's spend as if both covered the same time. If `anomalies` is not available, call `top_overpaying_calls` (limit 3) and say these are savings opportunities, not anomalies; savings per row do not add up, the total is `savings_available_usd`.
5. Close with a short list of items to explain before the month is signed off: untracked usage, a residual outside tolerance, the largest gap drivers, and each anomaly the user has not seen before. One line each, with the number, its label and the tool it came from.

Rules for every answer:
- Quote the label next to each number. Reconciled: invoice usage, the reconciled share and the residual. Estimated: spend by model, untracked usage, gap drivers, anomaly cost and savings. If a tool returns a label, use that label.
- Per-feature or per-key numbers are measured attribution, not reconciliation. Never call them reconciled.
- State the period and the snapshot (`scope` or `data_as_of`) once at the top.
- Never ask for prompts, responses or API keys. The connector holds aggregates only.
- If a tool returns the free-plan limit message, show it as is, with its link.
