---
name: llm-spend-check
description: Review this month's LLM API spend with the ToTheCent connector and name the first fix worth making. Use when the user asks what their AI or LLM bill was, whether it matches the invoice, or where they overpay.
---

# LLM spend check (ToTheCent connector)

1. Call `spend_report`. If the account belongs to several workspaces, the tool says so; ask which one and pass `workspace` (its slug).
2. Answer with: total spend and period, the top provider and model, how much ties out to the provider invoice (`coverage_pct`, `reconciled_usd`, `untracked_usd`) and `savings_available_usd`. Quote the `scope` line so the user sees which workspace and snapshot the numbers come from.
3. Per-feature numbers are measured attribution, not reconciled; say so whenever you show `by_feature`.
4. Call `top_overpaying_calls` (limit 3 unless the user asks for more, maximum 10). Savings per row are standalone and do not add up; the total is `savings_available_usd`.
5. If the user wants to act on a fix, call `get_config_diff` with its `code` and the user's stack (for example `litellm`). Show before and after. The connector never applies a change; the user does, after their own eval passes.
6. Never ask for prompts, responses or API keys. The connector holds aggregates only.
7. If a tool returns the free-plan limit message, show it as is, with its link.
