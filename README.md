# Omnix plugin for AI apps

Omnix is coaching software for coaches and their clients: training plans, nutrition targets, habits, messages and a calendar, on phone, tablet, computer and web.

This repository holds the Omnix plugin: the address of the Omnix connector and a set of short skills. Each skill says when it applies and asks the connector for Omnix's coaching and nutrition guidance, which is only delivered to signed-in people. There is no guidance and no Omnix source code in this repository.

You need an Omnix account (coach, assistant or client). Website: https://omnix.app. Privacy policy: https://omnix.app/privacy.

## Install

In Claude Code:

```
/plugin marketplace add helio-studio/omnix-ai
/plugin install omnix@omnix
```

Connector only, in any AI app that accepts custom connectors: add `https://mcp.omnix.app`. A page opens on Omnix, where you sign in and approve what the connection may do.

## What it does

Coaches use it to build and edit plans, review clients, check alerts, set nutrition targets, draft messages and set habits. Clients use it to see their day, log food, water, weight, habits and how they feel, and draft a message to their coach. Nothing is sent until you confirm it. Anything about health is general education, never medical advice.

## Layout

- `claude/`: the plugin (`.claude-plugin/plugin.json`, `.mcp.json` and `skills/`)
- `.claude-plugin/marketplace.json`: lets this repository be added as a plugin marketplace

MIT licence.
