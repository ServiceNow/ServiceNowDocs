---
title: Copy a price list
description: Duplicate a price list and its associated price list lines, attribute adjustments, and decision tables. You can copy a price list, update the pricing in the copied price list if needed, then publish it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/copy-price-list.html
release: brazil
topic_type: task
last_updated: "2026-12-12"
reading_time_minutes: 1
breadcrumb: [Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Copy a price list

Duplicate a price list and its associated price list lines, attribute adjustments, and decision tables. You can copy a price list, update the pricing in the copied price list if needed, then publish it.

## Before you begin

Role required: sn\_csm\_pricing.pricelist\_administrator, sn\_csm\_pricing.pricelist\_manager

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Pricing** &gt; **Price Lists**.

4.  Select the price list to be copied and select **Copy**.

    You can't copy a price list that's linked to a sales agreement or that's in the Copy In Progress state. A copy named Copy of *name* : *code* is created in the Copy In Progress state, and a message indicates that the copy has started. You can't edit the copied price list, its price list lines, any attribute adjustments, and related decision tables during the copy process. Each price list line and the other related pricing features are copied asynchronously. During the copy process, you can refresh the page to see the items copied.

    When the copy process completes, the copied price list is available in the Draft state and opens in a new tab. If the copy fails, the copied price list stays in the Copy In Progress state and no message is shown. The error is written to the system log.


## Result

When the price list copy is in the Draft state, you can add or change price list lines or delete the price list. When you finish updating the copied price list, you can publish it so that it’s available for use.

If the copy stays in the Copy In Progress state, check the system log for the error, and check that every line in the source price list is valid. For example, each line's product offering must have a pricing method.

