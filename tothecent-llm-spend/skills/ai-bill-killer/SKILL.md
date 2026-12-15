---
name: ai-bill-killer
description: Cut the team's LLM API bill with the ToTheCent connector - rank the calls they overpay for and give the config change for each fix. Use when the user asks how to lower their AI or LLM bill, which model calls are too expensive, or what to change first.
---

# AI bill killer (ToTheCent connector)

1. Call `top_overpaying_calls` with limit 5 unless the user asks for another number (maximum 10). If the account belongs to several workspaces, the tool says so; ask which one and pass `workspace` (its slug).
2. List each fix: its `code`, monthly savings, confidence and risk. Savings per row are standalone and do not add up; the total is `savings_available_usd`. Every savings number is an estimate; say so.
3. Ask which stack the team runs (for example `litellm`) unless the user already said it. Then call `get_config_diff` with the top fix's `code` and that stack, and show the before and after.
4. Tell the user to run their own eval before applying the change. The connector is read-only and never applies a change; never say a change was applied.
5. Quote the `scope` line once, so the user sees which workspace and snapshot the numbers come from.
6. Never ask for prompts, responses or API keys. The connector holds aggregates only.
7. If a tool returns the free-plan limit message, show it as is, with its link.
