---
title: Add configurable products to a solution
description: Add child configurations to a solution by triggering a configurable product action rule. When a rule's condition is met, a new child configuration is created automatically.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/add-configurable-products-solution.html
release: brazil
topic_type: task
last_updated: "2026-12-05"
reading_time_minutes: 2
keywords: [add configurable product, child configuration, solution, buyer]
breadcrumb: [Using solutions: the buyer workflow, Using ServiceNow CPQ, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add configurable products to a solution

Add child configurations to a solution by triggering a configurable product action rule. When a rule's condition is met, a new child configuration is created automatically.

## Before you begin

You have an active configuration session with a launched solution. For more information, see [Launch a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/launch-solution.md).

Role required: config

## Procedure

1.  In the active configuration session, interact with the fields or selections that correspond to your configured rules.

    For example, if an action rule triggers when a specific field equals a certain value, select or enter that value in the configuration form.

2.  Verify that the new child configuration appears in the solution navigation sidebar.

    If this is the first child configuration in the solution, the sidebar appears at this point.

    The child configuration appears as a new node in the sidebar, with the same name as the configurable product defined in the triggered action. Any field mappings defined for that action are applied immediately to the new configuration.


## Result

A new child configuration is created with the blueprint and field mappings specified in the triggered action rule. The child configuration is now available for further editing in the solution.

## What to do next

After adding a configurable product:

-   To navigate to the new child configuration and complete its setup, see [Navigate within a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/navigate-solution.md).
-   To remove a child configuration that is no longer needed, see [Remove a configurable product from a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/remove-child-configuration.md).
-   To review all products added across the solution, see [View the solution bill of materials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-solution-bom.md).

**Parent Topic:**[Using solutions: the buyer workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/solution-configuration-using.md)

**Related topics**  


[Node cloning for solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/node-cloning-for-solution-configuration.md)

[Solution configuration limits for buyers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-solution-configuration-limits.md)

[Solution configuration terminology](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-solution-configuration-terminology.md)

