---
name: omnix-client-daily-use
description: "Use when a client of an Omnix coach wants help with their own day in Omnix: what is on today, logging food, water, weight, habits and how they feel, or messaging their coach. Guidance is delivered from the person's Omnix account."
---

# A client's day in Omnix

This skill holds no guidance of its own. Omnix keeps the guidance and delivers it through the person's Omnix account.

1. Call the Omnix connector tool `knowledge_get` with `topic` set to `omnix.client_daily_use`. Call it with `list` to see every topic available to this person.
2. Read what it returns and follow it. Re-fetch when the conversation moves to another topic.
3. If the Omnix connector is not connected, or the tool or topic is not available, say so. The person needs an Omnix account (https://omnix.app) with the connector added, and some topics are limited to coaches or to clients. Do not substitute guidance from memory in Omnix's name.
