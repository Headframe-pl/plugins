---
name: invoice-gap-check
description: Check whether LLM API spend matches the provider invoice with the ToTheCent connector, and explain what makes up any difference. Use when the user asks if their AI bill matches the invoice, why the invoice is higher than expected, or what a line on the invoice means.
---

# Invoice gap check (ToTheCent connector)

1. If `get_context` is available (ToTheCent developer server), call it first: it names the workspace, the period, how fresh the data is and each provider's claim level. If it is not available, skip it.
2. Get the tie-out. Call `reconciliation_status` if it is available; otherwise call `spend_report` and read its `reconciliation` block. If the account belongs to several workspaces, the tool says so; ask which one and pass `workspace` (its slug).
3. Answer in this order: invoice usage, the reconciled share (`coverage_pct`, `reconciled_usd`), usage the invoice carries that telemetry does not (`untracked_usd`), and the residual against the tolerance (`residual_usd`, `tolerance_pct`). Quote the `scope` line, or `data_as_of`, so the user sees which workspace and snapshot the numbers come from.
4. Explain the difference with `gap_drivers`, largest first. If `decode_invoice_line` is available, call it for each driver the user asks about (for example `reasoning_tokens`, `untracked`, `credit`) and give its plain-words reading. Do not guess what a line means when the tool has no entry for it; say the tool returned an error and name the valid choices it lists.
5. The gap between the price-list estimate and the reconciled amount (`price_list_estimate_gap_usd`) is why priced-from-telemetry numbers differ from the invoice; present it as estimated.

Rules for every answer:
- Quote the label next to each number. Reconciled: invoice usage, the reconciled share and the residual. Estimated: spend by model, untracked usage, gap drivers and the price-list gap. If a tool returns a label, use that label.
- Per-feature or per-key numbers are measured attribution, not reconciliation. Never call them reconciled.
- Only the provider's invoice total can be reconciled. If a provider has no invoice in the data, its numbers are estimated; say so.
- Never ask for prompts, responses or API keys. The connector holds aggregates only.
- If a tool returns the free-plan limit message, show it as is, with its link.
