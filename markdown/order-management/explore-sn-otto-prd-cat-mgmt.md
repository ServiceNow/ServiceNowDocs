---
title: ServiceNow Otto for Product Catalog Management
description: Create and manage product offerings conversationally with the product offering AI agent in ServiceNow Otto.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/explore-sn-otto-prd-cat-mgmt.html
release: brazil
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 5
keywords: [product offering agent, product offerings, Product Catalog Management, ServiceNow Otto]
breadcrumb: [Lead-to-cash foundation, Explore, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# ServiceNow Otto for Product Catalog Management

Create and manage product offerings conversationally with the product offering AI agent in ServiceNow Otto.

Describe the product or service you want to offer in natural language, and the AI agent helps create a draft offering with details such as its name, description, characteristics, and catalog associations. The agent applies the same rules as the product offering form. You can also use conversational prompts to update existing offerings, configure characteristics, manage offering relationships, and define bundles. The AI agent complements the form-based experience, allowing product catalog administrators and managers to create and refine offerings through a conversation while retaining control over the product definitions.

Conversational product offering management simplifies catalog administration by reducing repetitive data entry and the need to navigate multiple forms. For example, when introducing a new service, a catalog administrator can describe the offering, specify its characteristics, and refine its details through follow-up prompts instead of configuring each field individually. The AI agent helps translate business requirements into structured catalog information, making product offering creation more accessible to business users.

The following table lists the AI assets are included with the ServiceNow Otto for Product Catalog Management app.

|AI asset|Description|
|--------|-----------|
|Product Catalog Management agentic workflow|Orchestrates requests from the ServiceNow Otto panel to the AI agent that owns it.|
|Product offering AI agent|Creates, copies, and versions product offerings, changes their details, characteristics, categories, units of measure, images, relationships, and status. It also creates or updates the configuration of a configurable offering in CPQ Configurator, which creates the offering's blueprint.|
|CPQ advanced field configurator AI agent|Finds, creates, and attaches CPQ Configurator fields to the blueprint of a configurable offering, and adds picklist options. It also deploys the offering's configuration and reports the deployment status.|
|CPQ advanced rules configurator AI agent|Searches, creates, and edits CPQ configuration rules. Rules aren't tied to one offering; they apply wherever their fields are used.|

The [AI agent library](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/sales-crm-ai-agents-overview.md) provides more information about tools and configuration details.

## Use case: Create and configure a product offering conversationally

A catalog manager needs to launch Home Fiber, an internet offering that lets customers choose their internet speed and router type. The router selection must be hidden when customers choose the 100 Mbps speed.

Using ServiceNow Otto, the catalog manager completes the following activities through a conversation, without manually navigating between CRM Workspace and CPQ Administration interfaces.

1.  Create the product offering.

    Enter `Create a configurable product offering named Home Fiber`. The product offering agent gathers any missing information and creates the offering in Draft status.

2.  Set up the configuration.

    Enter `Create the configuration for Home Fiber`. The agent synchronizes the offering with CPQ, which creates a configuration blueprint.

3.  Configure the fields.

    Enter `Attach the Speed field, and add a picklist field named Router type with the options Basic and Pro`. The CPQ advanced field configurator attaches the existing Speed field and creates the Router type field after confirmation.

4.  Define conditional behavior.

    Enter `Create a hiding rule that hides Router type when Speed is 100 Mbps`. The CPQ advanced rules configurator creates the rule after confirmation.

5.  Deploy the configuration.

    When prompted, select **Yes** to deploy the configuration. The CPQ advanced field configurator deploys the configuration and reports its status.

6.  Advance the offering for testing.

    Enter `Move Home Fiber to In Test`. The product offering agent requests confirmation before updating the offering status.


Throughout the conversation, the product offering AI agent and CPQ configurator AI agents coordinate the required activities, requesting additional information or confirmation when necessary.

Outcome: The catalog manager can create and configure a product offering, apply conditional rules, and prepare it for testing through a single conversational experience.

## What you can ask the agent to do

Use natural language to create, update, and manage product offerings. Refer to an existing offering by its number, name, or display name. If multiple offerings match, the agent displays up to 10 results for you to choose from. When information is missing or doesn't match an existing value, the agent prompts you to provide or select the required details.

-   **Create and complete a product offering**

    Create draft product offerings and add or update their details, including fields, characteristics, characteristic options, units of measure, categories, images, and relationships.

-   **Copy, version, and publish product offerings**

    Copy existing offerings, create versions, synchronize configurations with CPQ Configurator, and change offering life cycle statuses.

-   **Configure product offerings with CPQ Configurator**

    For configurable offerings, find, attach, or create CPQ Configurator fields, add picklist options, and create or modify configuration rules. The agent coordinates with CPQ AI agents to complete these requests.

    Synchronize the offering with CPQ to create its configuration blueprint before making changes. You can then deploy the configuration and check its deployment status through the conversation.

-   **Review and confirm changes**

    The product offering agent requests your approval before saving field changes or updating an offering's life cycle status. Other changes are saved directly. CPQ AI agents request confirmation before creating fields or rules and prompt you to deploy the configuration after each change.


## What the agents can't do

The AI agent works with product offerings only. It can't do the following tasks:

-   Delete an offering
-   Add prices
-   Create or change a characteristic or option
-   Remove a characteristic, category, image, unit of measure, relationship, or group
-   Create product specifications, catalogs, or categories
-   Change an offering version directly

**Related topics**  


[Configuring ServiceNow Otto for Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-product-catalog-mgmt-ai.md)

[Create a product offering using the product offering AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-offering-product-catalog-agent.md)

[Manage product offerings using the product offering AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/publish-offering-product-catalog-agent.md)

[Create and deploy configuration rules conversationally](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-config-rule-product-catalog-agent.md)

[Create and deploy configuration fields conversationally](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-config-field-product-catalog-agent.md)

