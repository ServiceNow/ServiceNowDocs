---
title: On Call Retrieval AI agent
description: This AI agent looks up who is on call for a group, shift, or rota at a given date and time, and returns the on-call roster without changing any record.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/itsm-on-call-retrieval-ai-agent.html
release: australia
topic_type: reference
last_updated: "2026-11-04"
reading_time_minutes: 3
breadcrumb: [IT Service Management AI agents, IT Service Management, AI agents library, AI assets, Enable AI experiences]
---

# On Call Retrieval AI agent

This AI agent looks up who is on call for a group, shift, or rota at a given date and time, and returns the on-call roster without changing any record.

## Workflow

The agent uses the user's request to find the on-call roster for a group, shift, or rota. It's read-only and doesn't create, update, or resolve any record.

1.  Validate the request. If the group, shift, or rota is missing, or the date or time can't be understood, the agent asks a clarifying question. The agent waits for the answer before looking anything up.
2.  Extract the group name, shift name, and date or time from the request. Convert natural-language references such as tonight, tomorrow morning, next Monday, or this weekend to exact values. When a time zone is named, retain the requested local time and time zone for the final confirmation.
3.  Classify the name as a group or a shift. If it's unclear, the agent asks which one you mean.
4.  Call the Look up On Call tool once for the resolved request. If a shift name isn't found, the agent retries once with the group name only and tells you that group coverage was found instead of the exact shift.
5.  Show the roster. Shift details, responder at different levels \(primary, secondary\) and Group Manager contacts stay as separate entries.
6.  Offer follow-up actions that match the result.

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

Look up On Call. Accepts a group name, shift name, date and time, a date-only flag, or a start and end date. A date range returns up to 7 days in one call.


</td></tr><tr><td>

Allowed user roles The specific user roles that can access this AI agent.

</td><td>

rota\_admin, rota\_manager, roster\_admin, itil, sn\_incident\_read, oc\_read

</td></tr><tr><td>

Data access roles The specific user identity roles that determine which data the AI agent can access and what actions it can take.

</td><td>

rota\_admin, rota\_manager, roster\_admin, itil, sn\_incident\_read, oc\_read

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

Who is On Call

</td></tr></tbody>
</table>**Note:** This AI agent runs only as part of the Who is On Call agentic workflow. It isn't offered on its own. It requires the On-Call Scheduling plugin \(com.snc.on\_call\_rotation\) and is delivered in the IT Service Management AI agent collection \(sn\_itsm\_aia\).

Learn more about IT Service Management at [IT Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-service-management/r_ITServiceManagement.md).

**Parent Topic:**[IT Service Management AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/itsm-ai-agents-overview.md)

