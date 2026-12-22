---
title: CRM Case AI Agent
description: The agent investigates and resolves customer service cases by coordinating specialist, research, critique, and remediation agents. It posts the outcome to the case as an activity note, or reassigns the case to a human when it cannot resolve the issue.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/csm-crm-case-ai-agent.html
release: australia
topic_type: reference
last_updated: "2026-09-30"
reading_time_minutes: 3
breadcrumb: [Customer Service Management AI agents, Customer Service Management, AI agents library, AI assets, Enable AI experiences]
---

# CRM Case AI Agent

The agent investigates and resolves customer service cases by coordinating specialist, research, critique, and remediation agents. It posts the outcome to the case as an activity note, or reassigns the case to a human when it cannot resolve the issue.

## Workflow

The agent helps resolve a customer service case by coordinating a team of agents and updating the case with the outcome.

1.  Load the worker configuration and the case details, and assess the case.
2.  Check whether the case has enough detail to work on. If not, ask the customer for the missing information.
3.  Check the routing criteria to determine whether the case goes to a human immediately.
4.  Ask the specialist resolver agent to diagnose and resolve the case.
5.  The Explore Agent iteratively searches both the knowledge base and service catalog using multiple query variants, scores results, and builds a step-by-step solution. It also flags cases requiring admin-only actions that can't be self-resolved.
6.  Have the critique agent verify the proposed solution. Repeat the research until the solution is verified or the attempt limit is reached.
7.  The Remediation Agent attempts to match the solution steps against executable actions. If a match exists, execution continues to the field update stage. If no match is found, the agent silently exits and proceeds to escalation.
8.  In most cases, the agent reassigns the case to a human with a work note explaining the investigation and confidence level. Direct resolution \(self-service closure\) occurs only when grounded knowledge sources or remediation actions successfully apply.

    **Note:** A high confidence score reflects confidence in the reassignment decision, not necessarily a successful solution- verify by checking whether the Explore Agent returned grounded results.

9.  Handle the customer's follow-up reply, if there is one.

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

assess\_case

fetch\_activity\_note\_template

fetch\_instructions

fetch\_routing\_decision\_criteria

fetch\_task\_details

fetch\_worker\_configuration

kb\_retrieve\_search

log\_routing\_decision

perform\_initialization

propose\_solution

reassign\_task

search\_procedural\_memory

-   **Subflow**

Save Activity Notes \[DARE\]

-   **Tool**

Perform follow-up assessment of task

extract\_attachment\_content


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

