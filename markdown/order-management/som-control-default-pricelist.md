---
title: Control the default price list on transaction headers
description: Define the default price list displayed to your sales and order agents on the transaction header by using the Price List Defaulting Matrix.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-control-default-pricelist.html
release: brazil
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 2
breadcrumb: [Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Control the default price list on transaction headers

Define the default price list displayed to your sales and order agents on the transaction header by using the Price List Defaulting Matrix.

## Before you begin

Role required: sn\_csm\_pricing.pricelist\_administrator, sn\_csm\_pricing.pricelist\_manager

## About this task

For base systems, the default price list used is based on the transaction header. For example, if a sales agreement is populated on the transaction header, the sales agreement price list is used as the default. If a customer account is populated on a transaction header and a valid account-based price list exists, the header defaults to the account-based price list. If no account-based price list exists, the default currency-based price list is used. The transaction header is set by the Price List Defaulting Matrix.

If an account has no default price list, the currency's default price list is used.

The matrix is used only when the Product and Pricing Rules \(com.sn\_csm\_price\_mtrx\) plugin is active. Without it, the account's default price list is used, then the currency's default price list.

You can change the default price list selection logic by using the Price List Defaulting Matrix.

By default, agents can select a different price list on an order than the one that the defaulting logic sets. To make the **Price list** field on the order read-only so that only the defaulting logic sets it, navigate to **All** &gt; **Customer Order Management** &gt; **Properties** and set the sn\_ind\_tmt\_orm.allowPriceListSelection property to `false`. Changing this property requires the sn\_ind\_tmt\_orm.order\_admin role.

Each quote line gets the price list from the quote header when the line is created. By default, agents can select a different price list on the quote header. To prevent this, set the sn\_quote\_mgmt\_core.allowPriceListSelection property to false in the System Properties \[sys\_properties\]. When the property is false, changing the price list to one other than the default shows an error and the change isn't saved.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Pricing** &gt; **Pricing Matrices**.

4.  In the Pricing Matrices list, select Price List Defaulting Matrix.

5.  Select **Edit Rule**.

    The decision table for the Price List Defaulting Matrix opens in Workflow Studio and shows the inputs and the decision table for setting the conditions to display the default price list in the header.

6.  In the decision table, set the rule for displaying the default price list:

    -   **Account Price List**

        The account's default price list for the header currency.

    -   **Currency Price List**

        The currency's default price list.

    1.  In the **Header Price List Type** column in the Results section, select the **Edit** icon to add the price lists that can be applied, for example an account-based price list or a currency-based price list.

    2.  In the Condition section, select **Add new decision row**.

    3.  In the row, select the column for the input to be applied, such as **Account** and select the condition to make it active.

    4.  In the Results section, select the **Header Price List Type** column and select the price list to be applied, for example an account-based price list or a currency-based price list.

7.  Select **Save**.

    Review the **Validation Status** and **Validation Message** columns to see if you're missing mandatory inputs or outputs or required information. If so, enter the appropriate information and select **Save**.

    The default price list is available to sales or order agents when working on the transaction header for opportunities, quotes, or orders or when working on the transaction line, for example a quote line or order line.


