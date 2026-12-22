---
title: Create an AI connection for discovery
description: Bring AI assets from an external platform into your AI asset inventory by creating an AI connection. Super Intelligence Control Tower authenticates to the platform using your credentials and imports assets on a schedule, so they're governed and monitored alongside AI systems built natively on ServiceNow.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-create-ai-connection-discovery.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configuring connectors, Configuring integrations, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Create an AI connection for discovery

Bring AI assets from an external platform into your AI asset inventory by creating an AI connection. Super Intelligence Control Tower authenticates to the platform using your credentials and imports assets on a schedule, so they're governed and monitored alongside AI systems built natively on ServiceNow.

## Before you begin

Confirm the following are in place:

-   The com.sn\_ai\_disc and sn\_sgc\_central plugins installed on your instance. Without both plugins, the **Connectors** tab doesn't appear.
-   The credentials required to authenticate Control Tower to the external platform. Credential requirements vary by connector.

Role required: sn\_ai\_governance.workspace\_admin

## About this task

A connector is the mechanism; an AI connection is the configured instance of a connector on your instance. Create a separate AI connection for each account or environment you want Control Tower to discover assets from. A single connector type can support multiple AI connections.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Settings** &gt; **Integrations** &gt; **Connectors**.

2.  On the **Available Connectors** tab, select the connector that you want to use.

3.  On the form, fill in the fields.

    Fields and credential requirements vary by connector. For the complete list of connectors and the fields each one requires, see [Super Intelligence Control Tower- AI Discovery Connectors \[KB2986990\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2986990).

4.  Select **Save**.


## Result

The connection appears on the **Established connections** tab. After the discovery job runs, discovered AI assets appear in your AI asset inventory.

**Parent Topic:**[Configuring connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-connectors.md)

