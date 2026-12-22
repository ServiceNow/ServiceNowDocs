---
title: Configure manual AI agent containment using kill switch protocol
description: Connect identity providers and AI agent platforms to ServiceNow to let you contain and enforce guardrails for AI assets at runtime using kill switch protocol in Super Intelligence Control Tower.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/gov-sec-configure-ai-agent-containment.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configure, Managing AI asset security, Govern AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Configure manual AI agent containment using kill switch protocol

Connect identity providers and AI agent platforms to ServiceNow to let you contain and enforce guardrails for AI assets at runtime using kill switch protocol in Super Intelligence Control Tower.

## Before you begin

Role required: sn\_ai\_governance.workspace\_admin

## About this task

To deactivate or reinstate an AI agent using kill switch protocol, you must have:

-   A connection between ServiceNow and each AI agent platform that hosts governed AI assets. These connectors are supported:
    -   AWS Bedrock
    -   AWS Bedrock Agent Core
    -   Gemini Enterprise Agent Platform \(agents with unique identities only\)
    -   Azure AI Foundry
-   Optionally, a connection between ServiceNow and an identity provider. Okta is supported.
-   Optionally, an AI Passport associated with the AI agent.

ServiceNow agents are connected automatically, so you don't need to configure a connection for them.

## Procedure

1.  In Control Tower, navigate to **Settings** &gt; **Integrations** &gt; **Control Enforcement Points**.

2.  Select the connector from the Available connectors view and follow the guided setup wizard.

    For more information, see [Configuring security connections](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-security-connections.md).

3.  After you set up connectors, navigate to the **Control Enforcement Points** tab and refresh the page.


## Result

You can now deactivate and reinstate AI agents using kill switch protocol. For more information, see [Contain AI agents manually using kill switch protocol](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-manage-ai-agents-using-kill-switch-protocol.md).

**Parent Topic:**[Configuring security metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configuring.md)

