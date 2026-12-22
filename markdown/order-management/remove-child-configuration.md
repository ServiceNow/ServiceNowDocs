---
title: Remove a configurable product from a solution
description: Remove a child configuration from a solution by changing the condition of its configurable product action rule to false. This action is permanent within the current session.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/remove-child-configuration.html
release: brazil
topic_type: task
last_updated: "2026-12-05"
reading_time_minutes: 2
keywords: [remove configurable product, remove child configuration, solution, buyer]
breadcrumb: [Using solutions: the buyer workflow, Using ServiceNow CPQ, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Remove a configurable product from a solution

Remove a child configuration from a solution by changing the condition of its configurable product action rule to false. This action is permanent within the current session.

## Before you begin

You're in an active solution session with at least one child configuration that you want to remove.

Role required: cpq admin

## Procedure

1.  Using the solution navigation sidebar, navigate to the parent configuration that contains the child you want to remove.

    For steps on navigating between configurations, see [Navigate within a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/navigate-solution.md).

2.  In the parent configuration form, locate the field or selection that triggers the configurable product action rule for the child configuration you want to remove.

3.  Change the field value or selection so that the rule's condition evaluates to false.

    The rule is deactivated and the child configuration is immediately removed from the solution navigation sidebar.

4.  Verify that the child configuration no longer appears in the solution navigation sidebar and that its products are removed from the BOM.


## Result

The child configuration and all of its contents are permanently removed from the session. This includes all field values, products, and any nested child configurations within that configuration. All changes made in the removed configuration are discarded and cannot be recovered within this session.

## What to do next

After removing a child configuration:

-   To confirm that the products from that configuration are no longer in the solution BOM, see [View the solution bill of materials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-solution-bom.md).
-   To add a different child configuration, trigger a different configurable product action or re-trigger the same action with a new condition. See [Add configurable products to a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/add-configurable-products-solution.md).

**Parent Topic:**[Using solutions: the buyer workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/solution-configuration-using.md)

**Related topics**  


[View the solution bill of materials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-solution-bom.md)

