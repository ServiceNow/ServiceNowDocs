---
title: CPQ advanced field configurator AI agent
description: This AI agent helps product catalog managers set up the fields of a configurable product. It finds existing fields and attaches them to a product's configuration, creates text, number, boolean, and picklist fields, adds options to a picklist field, and deploys the product's configuration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/cpq-advanced-field-configurator-ai-agent.html
release: brazil
topic_type: reference
last_updated: "2026-12-06"
reading_time_minutes: 2
breadcrumb: [ServiceNow Otto for Product Catalog Management AI agents, Sales CRM AI agents, Sales CRM, AI agents library, AI agents and agentic workflows, Enable AI Experiences]
---

# CPQ advanced field configurator AI agent

This AI agent helps product catalog managers set up the fields of a configurable product. It finds existing fields and attaches them to a product's configuration, creates text, number, boolean, and picklist fields, adds options to a picklist field, and deploys the product's configuration.

## Workflow

The agent sets up the fields of a configurable product, from finding or creating a field through to deploying the product's configuration.

1.  Search for the field the user named, ask the user to choose when several match, and offer to create one when none match.
2.  Ask for the name and the type before creating a field, and never choose a type or write a description on the user's behalf.
3.  Create the text, number, boolean, or picklist field with the options, limits, and labels the user asked for.
4.  Add the options the user asked for to an existing picklist field, skipping any option whose value is already there.
5.  Look up the product the user named, confirm that it is configurable, and find its configuration before attaching a field.
6.  Attach the field to the product's configuration, and say that the change goes live only after the configuration is deployed.
7.  Confirm the deployment with the user, start it, then check its status and report whether it finished, failed, or is still running.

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

CPQ Associate Fields

CPQ Check Deploy Status

CPQ Create Field

CPQ Create Field Options

CPQ Deploy Blueprint

CPQ Get Blueprint Variable Name

CPQ Search Fields

-   **Scripts**

CPQ Product Lookup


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

