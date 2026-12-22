---
title: Product offering AI agent
description: This AI agent helps product catalog managers work on product offerings through conversation. It creates, copies, and versions offerings, updates their fields, and adds characteristics, categories, images, and relationships. It also changes an offering's status and creates or updates the configuration of a configurable offering.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/cpq-product-catalog-ai-agent.html
release: brazil
topic_type: reference
last_updated: "2026-12-06"
reading_time_minutes: 2
breadcrumb: [ServiceNow Otto for Product Catalog Management AI agents, Sales CRM AI agents, Sales CRM, AI agents library, AI agents and agentic workflows, Enable AI Experiences]
---

# Product offering AI agent

This AI agent helps product catalog managers work on product offerings through conversation. It creates, copies, and versions offerings, updates their fields, and adds characteristics, categories, images, and relationships. It also changes an offering's status and creates or updates the configuration of a configurable offering.

## Workflow

The agent helps product catalog managers maintain product offerings by conversation, from a first draft offering through to its published configuration.

1.  List what the agent can do, such as creating, copying, versioning, and publishing an offering, when the user only greets it or asks what it can do.
2.  Ask for the name, display name, description, and start date before creating a draft offering, and ask for any missing values together.
3.  Create a draft offering, copy an existing offering as a new draft, or create a new draft version of a published offering.
4.  Update the fields of an offering that exists, or clear its optional fields, after the user approves the change.
5.  Add characteristics to an offering and change their settings, and create a characteristic or add options to a choice characteristic.
6.  Put an offering in a category, add an image that the user attached to the conversation, and add or update relationships to other offerings and relationship groups.
7.  Check whether an offering can move to the status the user asked for, then change its status after the user approves the change.
8.  Create or update the configuration of a configurable offering, and report how the sync went when the user asks for its status.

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

-   **Scripts**

change\_offering\_status

check\_status\_change

copy\_offering

create\_characteristic

create\_new\_version

create\_offering

manage\_categories\_and\_images

manage\_characteristics

manage\_relationships

sync\_offering\_configuration

update\_offering\_fields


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

Enable the AI agent for the ServiceNow Otto panel.

</td></tr><tr><td>

Used in agentic workflows

</td><td>

Product Catalog Management Team

</td></tr></tbody>
</table>Learn more about ServiceNow Otto for Product Catalog Management at [ServiceNow Otto for Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/explore-sn-otto-prd-cat-mgmt.md).

**Parent Topic:**[ServiceNow Otto for Product Catalog Management AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/prd-cat-ai-agent.md)

