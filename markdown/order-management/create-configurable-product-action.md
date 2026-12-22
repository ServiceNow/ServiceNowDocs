---
title: Create a configurable product action
description: Create a configurable product action to link a child blueprint to a parent blueprint so that a child configuration is created when the action's condition is met.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-configurable-product-action.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [configurable product action, child blueprint, parent blueprint, admin]
breadcrumb: [Setting up Solution configuration, ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a configurable product action

Create a configurable product action to link a child blueprint to a parent blueprint so that a child configuration is created when the action's condition is met.

## Before you begin

-   Solution configuration is enabled in your environment. For more information, see [Enable solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-solution-configuration.md).
-   Both the parent blueprint and child blueprint are created and deployed.
-   The configurable product associated with the child blueprint exists in your product catalog and has the correct blueprint assigned to it.

Role required: admin

## About this task

A configurable product action is a type of product action that creates a child configuration when its condition evaluates to true. Each configurable product action specifies a single child blueprint and the product that uses it. To add multiple child configurations from one rule, add multiple configurable product actions to that rule.

**Important:** Once you mark a product action as configurable, you cannot revert it to a standard product action. This change is permanent in the blueprint.

## Procedure

1.  Navigate to **All** &gt; **CPQ Administration**.

    The ServiceNow CPQ Administration panel opens.

2.  Open the parent blueprint in the ServiceNow CPQ admin console.

3.  Select **Rules** and open or create the rule where you want to add the configurable product action.

4.  Click **Add Product Action**.

5.  In the **Action Type** dropdown, select **Configurable Product Action**.

6.  In the **Product ID** field, enter the product ID of the configurable product that the child configuration will represent.

    This configurable product must have the target blueprint already assigned to it.

7.  In the **Blueprint** field, select the child blueprint to use for the child configuration.

    For advanced configurable product actions using scripts, define the **Product ID** and **Blueprint** fields outside the advanced script block.

8.  Set the **Condition** that triggers the action.

    When the condition evaluates to true during a configuration session, the child configuration is created. When the condition evaluates to false, the child configuration is removed.

9.  Save and deploy the parent blueprint.

    The configurable product action is now active. When a buyer starts a configuration session and the condition is met, the child configuration is added to the solution.


## Result

The configurable product action is created and deployed. When the condition is met during a buyer's configuration session, a child configuration using the specified blueprint is added to the solution. The solution navigation sidebar appears in the buyer's session when the first child configuration is added.

## Configurable product action form fields

|Field|Description|
|:----|:----------|
|Product ID|The product identifier of the configurable product to add when the condition is true. The configurable product must have the target blueprint associated with it.|
|Blueprint|The child blueprint used to create the child configuration. The blueprint must be deployed.|
|Condition|The rule condition that triggers creation of the child configuration. When true, the configuration is created; when false, it is removed.|

## What to do next

After creating a configurable product action:

-   To pass field values from the parent blueprint to the child blueprint, see [Define field mappings for a solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/define-field-mappings-sol-config.md).
-   To test the configuration, launch the product in the quoting application and verify that the child configuration is created. See [Launch a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/launch-solution.md).
-   To understand structural limits and design constraints, see [Solution configuration limits for buyers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-solution-configuration-limits.md).

**Related information**  


[Field mapping in solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/field-mapping-in-solution-configuration.md)

[Add configurable products to a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/add-configurable-products-solution.md)

