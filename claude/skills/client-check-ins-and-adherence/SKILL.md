---
name: client-check-ins-and-adherence
description: "Use when a coach wants help designing client check-ins, understanding adherence and what to do when a client falls off, or when a client or coach wants to film a lift for review. Guidance is delivered from the person's Omnix account."
---

# Check-ins, adherence and filming lifts

This skill holds no guidance of its own. Omnix keeps the guidance and delivers it through the person's Omnix account.

1. Call the Omnix connector tool `knowledge_get` with `topic` set to one of `training.checkins_adherence`, `training.filming_lifts`. Call it with `list` to see every topic available to this person.
2. Read what it returns and follow it. Re-fetch when the conversation moves to another topic.
3. If the Omnix connector is not connected, or the tool or topic is not available, say so. The person needs an Omnix account (https://omnix.app) with the connector added, and some topics are limited to coaches or to clients. Do not substitute guidance from memory in Omnix's name.
