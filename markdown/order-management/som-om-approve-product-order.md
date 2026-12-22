---
title: Approve orders in Order Management
description: Approve an order in Order Management to begin decomposition and fulfillment process.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-om-approve-product-order.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Approving orders, Order Management, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Approve orders in Order Management

Approve an order in Order Management to begin decomposition and fulfillment process.

## Before you begin

Role required: sn\_ind\_tmt\_orm.order\_fulfilment\_manager, sn\_ind\_tmt\_orm.order\_approver

## Procedure

1.  Navigate to  **Workspaces** &gt; **CRM Workspace.** .

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Customer Orders** &gt; **All**.

4.  Select the order that you want to review and approve.

    Orders ready for approval are in the New state.

5.  Review the order line items.

6.  Select **Reprice** to recalculate prices when updates are made to an order line item.

7.  To add more products to this order, select **New**.

8.  Delete selected order line items by selecting **Delete**.

    When you delete an order line item, the prices are recalculated.

9.  **Note:** Before approving an order, the system validates contract information based on the order line type. For recurring or entitlement offerings, the **Contract start date**, **Contract end date**, and **Term** are required before the order can be approved. For one‑time offerings, **Contract start date** and **Contract end date** must be empty. If these conditions aren't met, the order can't be approved and must be updated by an agent before approval can proceed.

    When you're satisfied with the order details, select **Approve**.

    If an error lists order lines that failed validation, each listed line shows its order line number followed by one of the following messages. Fix each listed order line, and then try again.

    -   `*product* is a mandatory product and cannot be deleted`: The order line for a child product that's marked as mandatory in the bundle was deleted. Add the order line for that product again, or edit the bundle configuration to restore it.
    -   `*line* is not a valid child of *parent*`: The order line isn't part of the parent product offering's structure. Delete the order line.
    -   `Please select at least *n* *group* for *product offering*` or `Please select at most *n* *group* for *product offering*`: The number of options selected in a relationship group is below the group minimum or above the group maximum. Edit the bundle configuration to select more or fewer options in that group.
    -   `Enter a quantity between *min* and *max*`: The quantity of a child product is outside the allowed range. Edit the bundle configuration and enter a quantity in that range.
    -   `*characteristic* is a mandatory characteristic and cannot be deleted`, `Please enter a value for *characteristic*`, or `Please select at least one option for *characteristic*`: A mandatory characteristic was removed or has no value. Edit the order line configuration and enter a value for the characteristic.

## Result

The order is approved and the order state changes to In progress while it’s being validated, before it enters fulfillment.

**Related topics**  


[Configuring Order Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-configuring.md)

[Order management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/explore-order-management.md)

