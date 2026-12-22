---
title: Configure agentic workflows for Care Team Operations
description: Activate and configure the Request care team assistance agentic workflow, its AI agents, and the assistants that care team members use, for both the chat and voice channels.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/healthcare-life-sciences/healthcare-operations-core/hco-otto-workflows-config.html
release: brazil
product: Healthcare Operations Core
classification: healthcare-operations-core
topic_type: concept
last_updated: "2026-12-07"
reading_time_minutes: 2
keywords: [configure agentic workflows, Care Team Operations]
breadcrumb: [Configure, Healthcare Operations Core, Healthcare Operations, Healthcare and Life Sciences]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure agentic workflows for Care Team Operations

Activate and configure the Request care team assistance agentic workflow, its AI agents, and the assistants that care team members use, for both the chat and voice channels.

Role required: admin and sn\_aia.admin

On a new installation, the Care Team Operations AI Chat Assistant, its AI agents, the Request care team assistance agentic workflow, and the Care Team Operations Case Creation AI voice agent are installed inactive. Activate each one before care team members can use it. If you upgrade from an earlier version, each of these keeps its current active or inactive state.

Before you begin, make sure that the following are in place:

-   Complete [Install ServiceNow Otto for Care Team Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-now-assist-install.md).
-   Make sure that the **ServiceNow Otto - Platform \(default\)** assistant is active in Assistant Designer. Installing ServiceNow Otto for Care Team Operations doesn't activate it.
-   Make sure that care team members who use the assistant belong to a unit.

To change the workflow or its agents, set your application scope to Care Team Operations AI agent collection first.

The sections below list the configuration tasks for each channel, in order.

## Chat channel \(Care Team Operations AI Chat Assistant\)

1.  [Activate the Request care team assistance agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-otto-activate-workflow.md)
2.  [Activate the Care Team Operations AI Chat Assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-otto-activate-cto-chat-assistant.md)
3.  [Make the Request care team assistance workflow available in the chat assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-otto-connect-workflow-assistant.md)
4.  [Promote the Request care team assistance workflow in Care Team Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-otto-promote-workflow.md) \(optional\)

For background on the assistant, see [Care Team Operations AI Chat Assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-now-assist-care-team-chat-assistant.md).

## Voice channel \(AI voice agent\)

1.  [Activate the Care Team Operations Case Creation AI voice agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-now-assist-activate-voice-agent.md)
2.  [Configure Care Team Operations Case Creation AI voice agent triggers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-now-assist-cto-voice-triggers.md)

**Related topics**  


[ServiceNow agentic workflows in Care Team Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-otto-workflows.md)

[Care Team Operations AI Chat Assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-now-assist-care-team-chat-assistant.md)

