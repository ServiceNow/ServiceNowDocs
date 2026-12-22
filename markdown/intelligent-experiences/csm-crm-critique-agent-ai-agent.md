---
title: CRM Critique Agent AI agent
description: The agent verifies whether a proposed solution correctly resolves a customer service case. It checks the solution against the customer's issue and the knowledge base, and returns a label and confidence score.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/csm-crm-critique-agent-ai-agent.html
release: australia
topic_type: reference
last_updated: "2026-09-30"
reading_time_minutes: 2
breadcrumb: [Customer Service Management AI agents, Customer Service Management, AI agents library, AI assets, Enable AI experiences]
---

# CRM Critique Agent AI agent

The agent verifies whether a proposed solution correctly resolves a customer service case. It checks the solution against the customer's issue and the knowledge base, and returns a label and confidence score.

## Workflow

The agent helps the CRM Case AI agent decide whether a proposed solution is ready to use.

1.  Receive the customer's issue, any attachment content, the root cause, and the proposed solution.
2.  Search the knowledge base to confirm that the solution steps are supported and to find any gaps.
3.  Evaluate the solution for diagnosis, executability, platform fit, entitlement and region fit, knowledge base alignment, and specificity.
4.  Assign a label and a primary failure mode, if the solution fails a check.
5.  Return a confidence score with the evaluation.

    **Note:** Critique Agent treats the admin\_only flag \(set by Explore Agent\) as read-only and can't override it. Cases flagged as admin-only can't be self-resolved and will be escalated regardless of solution quality.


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

kb\_retrieve\_search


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

