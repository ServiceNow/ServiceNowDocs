---
title: CPQ advanced rules configurator AI agent
description: This AI agent helps product catalog managers create and edit configuration rules for configurable products. It finds the fields a rule applies to, builds hiding, message, exclusion, inclusion, and determination rules from conditions described in plain language, and shows a summary of the rule for approval before saving it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/cpq-advanced-rules-configurator-ai-agent.html
release: brazil
topic_type: reference
last_updated: "2026-12-06"
reading_time_minutes: 2
breadcrumb: [ServiceNow Otto for Product Catalog Management AI agents, Sales CRM AI agents, Sales CRM, AI agents library, AI agents and agentic workflows, Enable AI Experiences]
---

# CPQ advanced rules configurator AI agent

This AI agent helps product catalog managers create and edit configuration rules for configurable products. It finds the fields a rule applies to, builds hiding, message, exclusion, inclusion, and determination rules from conditions described in plain language, and shows a summary of the rule for approval before saving it.

## Workflow

The agent turns a plain language description of a rule into a configuration rule on a configurable product, and confirms the rule with the user before saving it.

1.  Ask for the rule name, when the rule applies, and at least one action before creating a rule.
2.  Look up each field the rule refers to, ask the user to choose when several fields match, and stop when none match.
3.  Build the conditions from the user's description, using either all or any of the conditions.
4.  Build the actions the user asked for: hide a field, show an information, warning, or error message, restrict or limit picklist options, or set or clear a value.
5.  Check that no rule with the same variable name already exists before creating one.
6.  Show a summary of the rule and wait for approval, applying any change the user asks for and showing the summary again.
7.  Save the rule, then read it back and confirm whether it was created or updated.
8.  To edit a rule, find the existing rule, change only the parts the user asked about, and keep its variable name.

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

-   **MCP tools**

CPQ Save Rule

CPQ Search Fields

CPQ Search Rules


</td></tr><tr><td>

Allowed user roles The specific user roles that can access this AI agent.

</td><td>

sn\_prd\_pm.product\_catalog\_manager

</td></tr><tr><td>

Data access roles The specific user identity roles that determine which data the AI agent can access and what actions it can take.

</td><td>

sn\_prd\_pm.product\_catalog\_manager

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

Product Catalog Management Team

</td></tr></tbody>
</table>Learn more about ServiceNow Otto for Product Catalog Management at [Configuring ServiceNow Otto for Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-product-catalog-mgmt-ai.md).

**Parent Topic:**[ServiceNow Otto for Product Catalog Management AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/prd-cat-ai-agent.md)

