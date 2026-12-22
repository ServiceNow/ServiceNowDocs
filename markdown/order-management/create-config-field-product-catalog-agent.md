---
title: Create and deploy configuration fields conversationally
description: Create a configuration field, add it to a configurable product offering, and deploy it to the CPQ Configurator by asking the CPQ advanced field configurator AI agent in natural language.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-config-field-product-catalog-agent.html
release: brazil
topic_type: task
last_updated: "2026-12-17"
reading_time_minutes: 3
keywords: [configuration field, deploy, CPQ advanced field configurator agent]
breadcrumb: [Creating product offerings, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create and deploy configuration fields conversationally

Create a configuration field, add it to a configurable product offering, and deploy it to the CPQ Configurator by asking the CPQ advanced field configurator AI agent in natural language.

## Before you begin

-   The Product Catalog Management AI application \(sn\_prd\_pm\_ai\) is installed, and your administrator has configured the connection to the CPQ Configurator.
-   The product offering is configurable and has a configurator blueprint.

Role required: sn\_prd\_pm.product\_catalog\_manager or sn\_prd\_pm.product\_catalog\_admin, and now\_assist\_panel\_user

## About this task

Type each request in the message box of the ServiceNow Otto panel, and select the send icon. You don't need to select an agent. The Product Catalog Management workflow sends your request to the CPQ advanced field configurator AI agent.

The following table lists sample prompts for the tasks the CPQ advanced field configurator AI agent can perform.

|Task|Sample prompt|
|----|-------------|
|Find a field|Is there a field called Mobile plan?|
|Create a Boolean field|Create a Boolean field called Has WiFi.|
|Add a field to a product offering|Add field Has WiFi to the Mobile plan offering.|
|Create a Text field|Create a Text field called Notes with a maximum length of 50, and add it to the Mobile plan offering.|
|Create a multi-select picklist field|Create a picklist field called Router size with options Small, Medium, and Large, allow multiple selections, and add it to the Mobile plan offering.|
|Add an option to a picklist field|Add option Extra large to Router size.|

## Procedure

1.  In the workspace header, select the ServiceNow Otto icon.

2.  Start a new conversation by selecting the new conversation icon.

3.  Ask the agent to create a field, and give it the field name, type, and options.

    |Detail|What to include|
    |------|---------------|
    |Name|A name that no other field uses|
    |Type|Picklist, Boolean, or Text|
    |Options|For a Picklist field, the options. A picklist is single-select unless you ask to allow multiple selections.|
    |Maximum length|Optional, for a Text field|
    |Product offering|Optional. Name the offering to add the field to it in the same request.|

    For example, `Create a picklist field called Color with options Blue, Black, and White, and add it to the Mobile plan offering.`

    The agent shows a summary of the field with its type, name, description, required setting, selection type, and a table of its options.

    -   If the agent replies that the field already exists and asks whether to add it to the offering, the name is already in use. Provide another name for the field, or approve adding the existing field.
    -   If the agent replies `More than one record matches. Choose one from the list.`, select the correct item from the list.
    -   If the agent replies that the offering's configuration isn't ready yet, the offering has no configurator blueprint. Use a configurable offering.
4.  Review the summary, and select **Yes** to create the field.

    To change the field before you approve it, ask the agent. If the agent shows a table of offerings, select the offering.

    The agent creates the field and adds it to the offering's blueprint.

5.  Ask the agent to deploy the configuration of the product offering.

    If the agent shows a table of offerings, select the offering.

    The agent asks you to confirm that the latest changes will go live.

    -   If the agent replies `More than one record matches. Choose one from the list.`, select the correct item from the list.
    -   If the agent replies that the offering's configuration isn't ready yet, the offering has no configurator blueprint. Use a configurable offering.
6.  Select **Yes** to deploy.

    The agent confirms that the configuration is deployed. If the reply says that the deployment is still in progress, wait about one minute and ask the agent to check the deployment again.


## Result

The field is live in the CPQ Configurator. When you configure the offering, the field appears with its options.

-   If the workflow doesn't reply or says that it can't help, ask your administrator to make sure that the Product Catalog Management workflow and its AI agents are active, and that you have the required role.
-   If the agent can't create the field or deploy the configuration, the connection details for the CPQ Configurator might be wrong or expired. Ask your administrator to update the host and API key.

**Parent Topic:**[Creating product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/creating-product-offerings.md)

