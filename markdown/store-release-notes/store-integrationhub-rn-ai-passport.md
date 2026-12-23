---
title: AI Passport release notes
description: Version history for the ServiceNow AI Passport application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-integrationhub-rn-ai-passport.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Integration Hub version history release notes, ServiceNow Store - ServiceNow AI Platform Capabilities version history release notes, ServiceNow Store version history release notes]
---

# AI Passport release notes

Version history for the ServiceNow® AI Passport application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 1.0.1 - December 2026**
    -   An AI agent isn’t a simple call and response. It takes action on behalf of your users and systems across the enterprise. It calls AI models, uses tools, and reaches into other systems, and it doesn’t always have the full context of what it was meant to do. AI agents also come from many platforms. Each platform knows its own agents, but that knowledge doesn’t travel across platforms.
    -   Super Intelligence Control Tower already discovers and governs these agents. The open question is control at runtime: Who is this agent, and who’s accountable for it? What can it do? Can you trust it right now? AI Passport answers all three in one signed, portable declaration of what an agent is. It covers the following items:
        -   The agent’s identity and owner
        -   The tools, models, and prompts it’s authorized to use
        -   Its risk classification from Super Intelligence Control Tower
        -   Its issuance details \(who issued it, under whose authority, and for how long\)
    -   The Passport attests the agent itself, not any single request. It’s signed when it’s accessed through the API, so any system can trust it.
    -   It works in two stages. First, Control Tower assembles the information it already holds and issues the passport. Second, the passport is made available through APIs. At the enforcement point, wherever your agent runs, the system where the agent is running can call the passport API before the agent acts and allows or denies the agent. The passport protects wherever systems check it before allowing an agent to act.

**Parent Topic:**[ServiceNow Store - Integration Hub version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-integrationhub-landing.md)

