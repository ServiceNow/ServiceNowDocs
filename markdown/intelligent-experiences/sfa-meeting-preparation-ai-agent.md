---
title: Meeting preparation AI agent
description: This AI agent prepares the user for their own upcoming customer meetings and calls. It produces a six-section brief for a single opportunity. It is read-only and it retrieves data and never creates or updates records.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/sfa-meeting-preparation-ai-agent.html
release: brazil
topic_type: reference
last_updated: "2026-12-10"
reading_time_minutes: 2
breadcrumb: [Sales Automation AI agents, Sales CRM AI agents, Sales CRM, AI agents library, AI agents and agentic workflows, Enable AI Experiences]
---

# Meeting preparation AI agent

This AI agent prepares the user for their own upcoming customer meetings and calls. It produces a six-section brief for a single opportunity. It is read-only and it retrieves data and never creates or updates records.

## Workflow

The agent helps users prepare for customer meetings through natural-language requests.

1.  The agent finds your next upcoming meeting that's linked to an opportunity or account. You can name a meeting, account, or opportunity number instead. If more than one fits, it asks you to choose.
2.  The agent reads the opportunity and related data, such as tasks, contacts, line items, competitors, and open cases. It leaves out anything it can't retrieve and doesn't mention the gap.
3.  The agent checks details such as the close date, overdue tasks, and missing key contacts, and compares the invite list with the opportunity contacts.
4.  The agent returns a brief of at most 750 words with six sections:
    -   Meeting in a Sentence \(or Account and Opportunity when no meeting is found\)
    -   Since Last Engagement
    -   Who's in the Room
    -   What They Care About
    -   Watch Out
    -   Talking Points
5.  If an invited account contact isn't on the opportunity, the agent asks whether to add them. If you agree, the Opportunity AI agent makes the change.

<table id="table_n2t_zsc_nlc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Tools

</td><td>

Customer Context Graph \(knowledge graph\) that retrieves read-only Sales CRM data for meeting preparation.

</td></tr><tr><td>

Allowed user roles

</td><td>

-   sn\_sales\_common.sales\_agent
-   sn\_sales\_common.sales\_restricted\_agent

</td></tr><tr><td>

Identity type

</td><td>

Dynamic user. The agent runs with the data access of the user.

</td></tr><tr><td>

Approved roles \(data access\)

</td><td>

-   sn\_sales\_common.sales\_agent
-   sn\_sales\_common.sales\_restricted\_agent

</td></tr><tr><td>

Triggers

</td><td>

Optional. None defined by default. An admin can specify triggers if desired. For more information, see [Add a trigger to an AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/add-trigger-aia.md).

</td></tr><tr><td>

Channels

</td><td>

Enable the AI agent for the ServiceNow Otto panel.

</td></tr><tr><td>

Manage long-term memory

</td><td>

When enabled, all previous user interactions are used as context for the LLM. This value is off \(false\) by default. This setting is defined by the **sn\_aia.ltm.enable\_long\_term\_memory** system property. For more information, see [ServiceNow Otto AI agents reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/na-aia-reference.md).

</td></tr><tr><td>

Allow third party to access this AI agent

</td><td>

When enabled, third-party AI agents can use this agent. This value is off \(false\) by default. This setting is defined in the AI Agent configs \[sn\_aia\_agent\_config\] table on the External discoverable field.

</td></tr><tr><td>

Allow AI specialists to access this AI agent

</td><td>

When enabled, AI specialists can use this agent. This value is off \(false\) by default. When set to true, more configuration options for tools become available so that an AI specialist can map inputs and response templates to tool outputs. This setting is defined in the AI Agent configs \[sn\_aia\_agent\_config\] table on the Specialist enabled field.

</td></tr><tr><td>

Used in agentic workflows

</td><td>

Opportunity Agentic Workflow

</td></tr></tbody>
</table>This AI agent is off by default. To turn on the AI agents, use the [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md)

Learn more about Opportunity Management at [Opportunity Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/opportunity-management.md).

**Parent Topic:**[Sales Automation AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/sales-automation-ai-agents-overview.md)

