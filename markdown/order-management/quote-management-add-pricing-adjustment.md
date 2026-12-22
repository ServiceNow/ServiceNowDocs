---
title: Add pricing adjustment to a quote line item
description: Add pricing adjustments to quote line items after the line item is created.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/quote-management-add-pricing-adjustment.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Quote Management, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add pricing adjustment to a quote line item

Add pricing adjustments to quote line items after the line item is created.

## Before you begin

Role required: sn\_sales\_common.sales\_agent

## About this task

You can make the following types of pricing adjustments for quote line items as a way to incentivize customers during the quote process.

|Adjustment type|Description|
|---------------|-----------|
|Markdown %|Percentage for a markdown in price.|
|Markdown amount|A dollar amount of a markdown in price.|
|Markup %|Percentage for the markup in price.|
|Markup amount|A dollar amount for a markup in price.|
|Price override|Overrides the product price with a new price.|

You can add one manual pricing adjustment to each quote line. You can't add a manual adjustment to a child line that has the same product offering as its parent line and a product specification; add it to the parent line instead.

A manual adjustment is applied after the automatic adjustments from the pricing plan. By default, a percentage or amount adjustment is applied to the running price after those adjustments. If the `sn_csm_pricing.matrix_multiple_adjustments_handling` property is set to Starting List Price, it's applied to the list price instead. A price override always replaces the running price.

## Procedure

1.  In the CRM Workspace, select the **List** view.

2.  Select **Quotes** &gt; **All** and select the quote that you want to work with.

3.  In the **Line items** tab, select the **Show adjustments** % icon on the line.

4.  In **Manual adjustment**, select **Add**.

5.  In **Adjusts**, select **Unit Net Price** or **Cumulative Net Price**.

6.  In **Adjustment type**, select **Percentage**, **Amount**, or **Price override**.

7.  Enter the **Adjustment percentage** or **Adjustment amount**. Use a negative number for a markdown and a positive number for a markup.

8.  Enter a **Description**.

9.  Select **Apply**.

    The adjustment appears under **Manual adjustment**. To change or remove it, select **Edit**, or select the more options \[Omitted image "ellipsis-horizontal-outline-24.svg"\] Alt text: icon and then **Delete**.


**Parent Topic:**[Using Quote Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-mgmt-using.md)

