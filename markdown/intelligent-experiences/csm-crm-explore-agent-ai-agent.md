---
title: CRM Explore Agent AI agent
description: The agent searches knowledge bases for the fix to a customer's issue. It scores candidate articles on how well they fit the symptom and root cause, and produces a cited step-by-step resolution.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/csm-crm-explore-agent-ai-agent.html
release: australia
topic_type: reference
last_updated: "2026-09-30"
reading_time_minutes: 2
breadcrumb: [Customer Service Management AI agents, Customer Service Management, AI agents library, AI assets, Enable AI experiences]
---

# CRM Explore Agent AI agent

The agent searches knowledge bases for the fix to a customer's issue. It scores candidate articles on how well they fit the symptom and root cause, and produces a cited step-by-step resolution.

## Workflow

The agent helps find a grounded resolution for a customer service case.

1.  Receive the customer's issue, any attachment content, and the gaps that earlier attempts left.
2.  Iteratively search both the knowledge base and service catalog using multiple query variants derived from the issue, error messages, and attachment content. Repeat searches with refined terms until results are found or search attempt limits are reached.
3.  Score each candidate article on how well it fits the specific symptom and root cause.
4.  Write a step-by-step solution and cite the knowledge articles that support each step.
5.  Remove steps that the available agents can perform on their own.
6.  Return the solution.

**Note:** Return the solution along with an admin\_only flag. The admin\_only flag is set when the solution requires elevated permissions or administrative actions that can't be automated. Cases flagged as admin-only can't be self-resolved by remediation or transactional agents and are always escalate to human review.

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

When enabled, all previous user interactions are used as context for the LLM. This value is off \(false\) by default. This setting is defined by the **sn\_aia.ltm.enable\_long\_term\_memory** system property. For more information, see [ServiceNow Otto AI agents reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/na-aia-reference.md).

</td></tr><tr><td>

Tools

</td><td>

-   **Script**

catalog\_search

kb\_retrieve\_search

preload\_data\_sources


</td></tr><tr><td>

Allowed user roles The specific user roles that can access this AI agent.

</td><td>

Not defined.

</td></tr><tr><td>

Data access roles The specific user identity roles that determine which data the AI agent can access and what actions it can take.

</td><td>

Not defined.

</td></tr><tr><td>

Triggers

</td><td>

Optional. None defined by default. An admin can specify triggers if desired. For more information, see [Add a trigger to an AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-trigger-aia.md).

</td></tr><tr><td>

Channels

</td><td>

Configure an assistant for Virtual Agent or ServiceNow Otto panel using [Assistant Designer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/conversational-interfaces/configure-now-assist-va.md).

</td></tr><tr><td>

Used in agentic workflows

</td><td>

Not applicable.

</td></tr></tbody>
</table>**Parent Topic:**[Customer Service Management AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/csm-ai-agents-overview.md)

