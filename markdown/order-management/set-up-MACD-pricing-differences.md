---
title: Create rules for calculating pricing of sold products with MACD changes
description: Set different price points for calculating the pricing of sold products that undergo MACD changes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/set-up-MACD-pricing-differences.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Managing the price basis for MACD products, Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create rules for calculating pricing of sold products with MACD changes

Set different price points for calculating the pricing of sold products that undergo MACD changes.

## Before you begin

Role required: sn\_csm\_pricing.pricelist\_administrator or sn\_csm\_pricing.pricelist\_manager

## About this task

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Pricing** &gt; **Pricing Matrices**.

4.  In the Pricing Matrices list, select Delta Price Treatment Matrix.

5.  In **Rule selection criteria**, select the option that indicates whether single or multiple rules are applied in the Delta Price Treatment Matrix.

    If multiple rules are applied, all applicable pricing rules are applied when determining the pricing for sold products. If the option is Single, the first rule based on rank is applied.

6.  Select **Edit Rule**.

    The decision table for the Delta Price Treatment Matrix opens in a new browser tab in Workflow Studio. The inputs are Action, Line Type, and Change Variables, and the result is Delta Price Treatment. These inputs are the fields \(columns\) for setting the conditions in the decision table.

    -   **Action**: The line action on the transaction line, such as Change, No change, Disconnect, or Suspend.
    -   **Line Type**: The line type, such as Amend, Cancel, or Renew.
7.  In the Conditions section, select **Add new decision row**.

8.  In the row, set the conditions for **Action**, **Line Type**, or **Change Variables**.

9.  In the **Delta Price Treatment** column, select how the line is priced.

    -   **Apply Fresh Prices**

        Use current list pricing as the basis. You can't use this treatment when Line Type is Cancel or Action is Disconnect, Suspend, or Resume.

    -   **Use Original Prices**

        Use the original list price as the basis.

    -   **Retain Original Attribute Adjustments**

        Keep the attribute adjustments from the original line. The Change Variables condition must include product offer characteristics.

    -   **Set Net Prices to Zero**

        Set the net prices on the line to zero. Action must be Disconnect, Suspend, or Resume, or Line Type must be Cancel.

    -   **Honor Renewal Adjustments**

        Renew the line at the prices set by renewal adjustments. Line Type must be Renew.

10. Select **Save**.

11. In the matrix record, select **Publish**.

    **Publish** is available on a draft version of the matrix. A published version shows **Create new version** instead.


