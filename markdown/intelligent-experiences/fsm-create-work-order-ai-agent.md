---
title: Create work order AI agent
description: This AI agent creates work orders using text descriptions and image.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/fsm-create-work-order-ai-agent.html
release: australia
topic_type: reference
last_updated: "2026-11-25"
reading_time_minutes: 2
breadcrumb: [Field Service Management AI agents, Field Service Management, AI agents library, AI assets, Enable AI experiences]
---

# Create work order AI agent

This AI agent creates work orders using text descriptions and image.

**Important:** Starting with the December 2026 release, this AI agent is inactive after a first install. To activate it, navigate to **All** &gt; **AI Agent Studio**. Select **Field Service Management AI agent collection** in the application picker, then select **Agentic solutions**. Select the **AI Agents** tab, select **Create work order**, then select **Activate**. This agent has no skill prerequisite. Activating it does not turn on the Create a work order agentic workflow. Upgrading doesn't change whether these items are active or inactive.

## Workflow

The agent helps users complete tasks related to create work order.

1.  Receive the user's request and validate required inputs.
2.  Execute the appropriate tools to perform the requested action.
3.  Return the results or update the relevant record.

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

-   **Subflow**

Submit and Fetch Results

-   **Conversational topic**

upload image

-   **Scripts**

Attach the image to the work order

Get attachment sys id from media link

Create and update work order for image


</td></tr><tr><td>

Allowed user roles The specific user roles that can access this AI agent.

</td><td>

wm\_agent

</td></tr><tr><td>

Data access roles The specific user identity roles that determine which data the AI agent can access and what actions it can take.

</td><td>

wm\_agent

</td></tr><tr><td>

Triggers

</td><td>

Optional. None defined by default. An admin can specify triggers if desired. For more information, see [Add a trigger to an AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-trigger-aia.md).

</td></tr><tr><td>

Channels

</td><td>

In AI Agent Studio, under **Channels**, turn on **Otto chat assistants** and select **ServiceNow Otto Virtual Agent for FSM** \(the ServiceNow Otto® Virtual Agent for FSM assistant must be active first\). In the ServiceNow Otto® panel, users reach the agent through the Create a work order agentic workflow, so the agent does not need the Otto panel channel switch.

 Configure an assistant for Virtual Agent or ServiceNow Otto panel using [Assistant Designer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/conversational-interfaces/configure-now-assist-va.md).

</td></tr><tr><td>

Used in agentic workflows

</td><td>

Create a work order

</td></tr></tbody>
</table>Learn more about  at [External Content Connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/ext-cont-connectors-landing-page.md).

**Parent Topic:**[Field Service Management AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/fsm-ai-agents-overview.md)

