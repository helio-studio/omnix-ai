---
name: omnix-messages-and-habits
description: "Use when a coach or client wants to draft a message in Omnix (nothing is sent until the person confirms it) or to set up, review, tick or pause habits and streaks. Guidance is delivered from the person's Omnix account."
---

# Messages and habits in Omnix

This skill holds no guidance of its own. Omnix keeps the guidance and delivers it through the person's Omnix account.

1. Call the Omnix connector tool `knowledge_get` with `topic` set to one of `omnix.message_drafts`, `omnix.habits`. Call it with `list` to see every topic available to this person.
2. Read what it returns and follow it. Re-fetch when the conversation moves to another topic.
3. If the Omnix connector is not connected, or the tool or topic is not available, say so. The person needs an Omnix account (https://omnix.app) with the connector added, and some topics are limited to coaches or to clients. Do not substitute guidance from memory in Omnix's name.
