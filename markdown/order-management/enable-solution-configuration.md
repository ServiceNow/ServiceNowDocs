---
title: Enable solution configuration
description: Enable solution configuration for an environment to allow admins to link multiple blueprints into connected configuration sessions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/enable-solution-configuration.html
release: brazil
topic_type: task
last_updated: "2026-12-05"
reading_time_minutes: 1
keywords: [enable solution configuration, environment setup, admin]
breadcrumb: [Setting up Solution configuration, ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Enable solution configuration

Enable solution configuration for an environment to allow admins to link multiple blueprints into connected configuration sessions.

## Before you begin

**Important:**

Solution configuration is an environment-level feature that is **off by default**. You must contact ServiceNow Support to request enablement for each environment where you want to use solution configuration. Support will enable the feature and notify you when it is ready.

Role required: admin

## About this task

Solution configuration must be enabled in each environment where you want to use it. After Support enables the feature, admins can create configurable product actions and define field mappings in that environment. This task walks you through verifying that enablement has been applied.

## Procedure

1.  Navigate to **All** &gt; **CPQ Administration**.

    The ServiceNow CPQ Administration panel opens.

2.  Open a blueprint in the ServiceNow CPQ admin console.

3.  Select **Rules** and click **Add Product Action**.

    The product action type selector opens.

4.  Verify that **Configurable Product Action** is available in the action type list.

    If **Configurable Product Action** appears, solution configuration is enabled in your environment. If it does not appear, see the troubleshooting step below.

    If **Configurable Product Action** does not appear in the action type selector, contact ServiceNow Support to confirm that enablement was applied to your environment. Provide your environment name and instance URL.


## Result

Solution configuration is now enabled in your environment. Configurable product actions are available in the admin console, and you can begin linking blueprints to create solution configurations.

## What to do next

After enabling solution configuration, complete these tasks to configure your first solution:

-   To link a parent and child blueprint, see [Create a configurable product action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-configurable-product-action.md).
-   To understand the structural limits before designing a solution, see [Solution configuration limits for buyers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-solution-configuration-limits.md).
-   To review the key concepts and terminology, see [Solution configuration terminology](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-solution-configuration-terminology.md).

**Related topics**  


[Solution configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/solution-configurations.md)

