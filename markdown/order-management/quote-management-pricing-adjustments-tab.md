---
title: View and update manual pricing adjustments in quotes
description: Use the Show adjustments icon in Quote Management to view and update manual pricing adjustments made to line items in your quote.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/quote-management-pricing-adjustments-tab.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Quote Management, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# View and update manual pricing adjustments in quotes

Use the Show adjustments icon in Quote Management to view and update manual pricing adjustments made to line items in your quote.

## Before you begin

Role required: sn\_sales\_common.sales\_agent

## About this task

To create a pricing adjustment, see [Add pricing adjustment to a quote line item](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-management-add-pricing-adjustment.md).

## Procedure

1.  In the CRM Workspace, select the **List** \[Omitted image "list-outline-24.svg"\] Alt text: view.

2.  Select **Quotes** &gt; **All** and select the quote that you want to work with.

3.  In the **Line items** tab, select the **Show adjustments** % icon on the line.

4.  In **Manual adjustment**, select **Edit**.

5.  Make the pricing adjustment.

    To remove the adjustment, select the more options icon \[Omitted image "ellipsis-horizontal-outline-24.svg"\] Alt text: and then **Delete**.

6.  Select **Apply**.

    The pricing adjustment is updated and reflected on the overall quote pricing field.


## What to do next

When you reprice the quote, your manual adjustment stays on its line and repricing doesn't create a second one. Automatic adjustments are recalculated, and any that the pricing plan no longer returns are removed.

On an amendment or renewal line whose delta price treatment is Use Original Prices or Set Net Prices to Zero, the manual adjustment from the original line is copied to the quote line. If you add a manual adjustment to that line, the original one isn't copied.

**Parent Topic:**[Using Quote Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-mgmt-using.md)

