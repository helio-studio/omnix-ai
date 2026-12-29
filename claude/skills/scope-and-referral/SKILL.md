---
name: scope-and-referral
description: "Use whenever a training or nutrition conversation touches pain, injury, illness, pregnancy, young people, medical conditions, disordered eating or low mood, to say what coaching can and cannot cover and when to see a doctor, physiotherapist, dietitian or mental-health professional. Guidance is delivered from the person's Omnix account."
---

# When to refer to a professional

This skill holds no guidance of its own. Omnix keeps the guidance and delivers it through the person's Omnix account.

1. Call the Omnix connector tool `knowledge_get` with `topic` set to `safety.scope_referral`. Call it with `list` to see every topic available to this person.
2. Read what it returns and follow it. Re-fetch when the conversation moves to another topic.
3. If the Omnix connector is not connected, or the tool or topic is not available, say so. The person needs an Omnix account (https://omnix.app) with the connector added, and some topics are limited to coaches or to clients. Do not substitute guidance from memory in Omnix's name.
