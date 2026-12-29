---
name: omnix-connector-basics
description: "Use first whenever the Omnix connector is connected and the person wants to do something in Omnix, the coaching app: coaches managing clients and plans, or clients following their training. Covers who is connected, previews and confirmations, and what an assistant never does. Guidance is delivered from the person's Omnix account."
---

# Omnix: the basics

This skill holds no guidance of its own. Omnix keeps the guidance and delivers it through the person's Omnix account.

1. Call the Omnix connector tool `knowledge_get` with `topic` set to `omnix.basics`. Call it with `list` to see every topic available to this person.
2. Read what it returns and follow it. Re-fetch when the conversation moves to another topic.
3. If the Omnix connector is not connected, or the tool or topic is not available, say so. The person needs an Omnix account (https://omnix.app) with the connector added, and some topics are limited to coaches or to clients. Do not substitute guidance from memory in Omnix's name.
