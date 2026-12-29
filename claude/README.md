# Omnix for Claude

Omnix is coaching software for coaches and their clients: training plans, nutrition targets, habits, messages and a calendar, on phone, tablet, computer and web.

This plugin connects Claude to your Omnix account and adds a set of skills. The skills are short: they tell Claude when Omnix's coaching and nutrition knowledge helps and ask your Omnix account for it. The guidance itself stays with Omnix and is only delivered to people who are signed in.

## What you need

An Omnix account (coach, assistant or client). Get one at https://omnix.app. When you first use the plugin, Claude opens a browser tab on Omnix where you sign in and approve what the connection may do. You can switch it off at any time in Omnix.

## Install

From the Claude directory, once listed: add Omnix there. From this repository:

```
/plugin marketplace add helio-studio/omnix-ai
/plugin install omnix@omnix
```

## What it does

- Coaches: build and edit training plans, review how clients are doing, check alerts, set nutrition targets, draft messages and set habits. Nothing is sent until you confirm it.
- Clients: see today's session, log food, water, weight, habits and how you feel, and draft a message to your coach.
- Everyone: general coaching and nutrition education, with a clear line on when to see a doctor, physiotherapist or dietitian. Nothing here is medical advice.

## Privacy

The connector only reaches what your Omnix role may see. Read the privacy policy at https://omnix.app/privacy.
