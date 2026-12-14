---
name: weekly-llm-spend-digest
description: Write a five-line weekly digest of LLM API spend with the ToTheCent connector - month-to-date spend, invoice coverage, savings available and the top fix. Use when the user asks for a weekly AI spend update, a short spend digest or a status line for the team.
---

# Weekly LLM spend digest (ToTheCent connector)

1. Call `spend_report`. If the account belongs to several workspaces, the tool says so; ask which one and pass `workspace` (its slug).
2. Call `top_overpaying_calls` with limit 1.
3. Write at most five lines:
   - the period and the `scope` line;
   - month-to-date `spend_usd` and the top provider and model;
   - `coverage_pct` and `reconciled_usd` against the invoice, quoting `coverage_basis` (the invoice total includes fixed fees, so coverage is below the usage share);
   - `savings_available_usd`, labelled as an estimate;
   - the first fix, with its `code` and monthly savings.
4. The numbers are month to date for the latest snapshot. Compare with an earlier digest only if it is in this conversation; never invent a trend.
5. Per-feature numbers are measured attribution, not reconciled; say so if you mention `by_feature`.
6. Never ask for prompts, responses or API keys. The connector holds aggregates only.
7. If a tool returns the free-plan limit message, show it as is, with its link.
