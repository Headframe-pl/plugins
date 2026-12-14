# Headframe plugins

Plugins for Claude Code and Cursor that connect an AI assistant to Headframe products over MCP. Each plugin carries the server address and a few ready-made skills.

| Plugin | What it does | Account |
|---|---|---|
| [`tothecent-llm-spend`](tothecent-llm-spend) | Shows where your LLM API money went by provider, model and feature, how much of it ties out to the provider invoice, and which calls you overpay for. Read-only, aggregates only. [tothecent.ai](https://tothecent.ai) | ToTheCent account (sign-in on first use) |
| [`gaproll-pay-transparency`](gaproll-pay-transparency) | Tells a Polish employer which EU pay-transparency duties apply at its headcount, when the first pay-gap report is due and what to fix first. [gaproll.eu](https://gaproll.eu) | none |

## Install

Claude Code:

```
/plugin marketplace add Headframe-pl/plugins
/plugin install tothecent-llm-spend@headframe
/plugin install gaproll-pay-transparency@headframe
```

Cursor reads the same repository through `.cursor-plugin/marketplace.json`.

## How this repository is made

Each plugin directory is rendered from the product's `connector/spec.toml` by the Headframe connector kit and copied here unchanged. Do not edit plugin files by hand: change the spec in the product, re-render, and copy the result.

Contact: kontakt@headframe.pl. Licence: MIT.
