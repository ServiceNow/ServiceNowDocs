---
title: Data analysis AI agent
description: This Unified Security Exposure Management agent answers questions about your exposure data by discovering relevant tables, then querying, counting, and aggregating live records. It can also look up external security context, such as CVE definitions and vendor patches.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/usem-data-analysis-agent-ai-agent.html
release: brazil
topic_type: reference
last_updated: "2026-12-04"
reading_time_minutes: 2
breadcrumb: [Unified Security Exposure Management AI agents, Unified Security Exposure Management AI agents, AI agents library, AI agents and agentic workflows, Enable AI Experiences]
---

# Data analysis AI agent

This Unified Security Exposure Management agent answers questions about your exposure data by discovering relevant tables, then querying, counting, and aggregating live records. It can also look up external security context, such as CVE definitions and vendor patches.

## Workflow

You must activate this AI agent. This agent is required for the Security Exposure 360 agentic workflow.

1.  Determine what the user wants to know. If a published data analysis skill matches the request, follow the skill's instructions.
2.  If no skill matches, decide whether the request is a simple lookup or a complex analysis. Complex requests include ambiguous, exploratory, cross-table, and ranking questions.
3.  For complex requests, ask for clarification if needed. Then find the relevant tables and review their schemas.
4.  Check how many records match a broad filter, then retrieve the data by querying, sampling, or aggregating records. Use a web search only for external knowledge, such as CVE definitions, vendor patches, or security advisories.
5.  Transform the retrieved data when the answer requires derived values, joins, or groupings.
6.  Present the answer with a list of the sources used, then recommend next steps.
7.  Continue the follow-up loop until the user is finished.

<table><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Allow third party to access this AI agent

</td><td>

When enabled, third-party AI agents can use this agent. This value is off \(false\) by default. This setting is defined in the AI Agent configs \[sn\_aia\_agent\_config\] table on the External discoverable field.

</td></tr><tr><td>

Allow AI specialists to access this AI agent

</td><td>

When enabled, AI specialists can use this agent. This value is off \(false\) by default. When set to true, more configuration options for tools become available so that an AI specialist can map inputs and response templates to tool outputs. This setting is defined in the AI Agent configs \[sn\_aia\_agent\_config\] table on the Specialist enabled field.

</td></tr><tr><td>

Manage long-term memory

</td><td>

When enabled, all previous user interactions are used as context for the LLM. This value is off \(false\) by default. This setting is defined by the **sn\_aia.ltm.enable\_long\_term\_memory** system property. For more information, see [ServiceNow Otto AI agents reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/na-aia-reference.md).

</td></tr><tr><td>

Tools

</td><td>

-   **Script**

Aggregate table

Count records

Fetch skills catalogue

Find relevant tables

Get record

Get table schema

Query table

Retrieve skill instructions

Sample records

Transform data

Web search

-   **Topic**

Get next steps recommendation


</td></tr><tr><td>

Allowed user roles The specific user roles that can access this AI agent.

</td><td>

sn\_cmn\_ai.data\_analysis\_agent\_user

</td></tr><tr><td>

Data access roles The specific user identity roles that determine which data the AI agent can access and what actions it can take.

</td><td>

Not defined.

</td></tr><tr><td>

Triggers

</td><td>

Optional. None defined by default. An admin can specify triggers if desired. For more information, see [Add a trigger to an AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/add-trigger-aia.md).

</td></tr><tr><td>

Channels

</td><td>

Configure an assistant for Virtual Agent or ServiceNow Otto panel using [Assistant Designer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/configure-now-assist-va.md).

</td></tr><tr><td>

Used in agentic workflows

</td><td>

Security Exposure 360

</td></tr></tbody>
</table>Learn more about Unified Security Exposure Management at [Unified Security Exposure Management \(USEM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/unified-security-exposure-management-landing-page.md).

**Parent Topic:**[Unified Security Exposure Management AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/usem-ai-agents-overview.md)

