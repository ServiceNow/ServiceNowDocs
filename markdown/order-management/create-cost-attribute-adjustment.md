---
title: Create and publish a cost-based attribute adjustment
description: Set different product costs based on product attributes, such as model or size, by applying cost adjustments for a product offering by cost book or specified cost book line. The base cost is the cost at the cost book line. Product cost is the base cost plus attribute adjustments. These adjustments are used to display the profit margins in quotes and quote lines, which can be criteria for triggering quote approval rules.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-cost-attribute-adjustment.html
release: brazil
topic_type: task
last_updated: "2026-11-27"
reading_time_minutes: 4
breadcrumb: [Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create and publish a cost-based attribute adjustment

Set different product costs based on product attributes, such as model or size, by applying cost adjustments for a product offering by cost book or specified cost book line. The base cost is the cost at the cost book line. Product cost is the base cost plus attribute adjustments. These adjustments are used to display the profit margins in quotes and quote lines, which can be criteria for triggering quote approval rules.

## Before you begin

-   The application scope must be set to Price Management. You can change the application scope using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.
-   To promote the attribute adjustment to another instance, select a named update set in the Price Management scope before you create or edit the rule. For more information, see [Exporting and importing pricing entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/export-import-pricing-entities.md).
-   The Code of each characteristic that you use can contain only letters, numbers, and underscores.

Role required: sn\_csm\_pricing.pricelist\_administrator or sn\_csm\_pricing.pricelist\_manager

## About this task

You select the characteristics of a product that affect the base product cost. Next, use a decision table to create an attribute adjustment rule that defines the conditions for applying the adjustments and the markup or markdown value, either a percentage or amount to be applied for specified characteristics. For more information on using decision tables, see [Using decision tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/using-decision-builder.md).

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Pricing** &gt; **Attribute Adjustments**.

4.  Select **New** and fill in the fields.

<table id="table_bdd_fmb_bgc"><thead><tr><th>

Field

</th><th>

 

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the cost-based attribute adjustment.

</td></tr><tr><td>

Code

</td><td>

System-generated alphanumeric value based on the attribute name.To use a different Code, enter it after the Name, because changing the Name replaces the Code.

</td></tr><tr><td>

Type

</td><td>

Type of adjustment, either Price or Cost.Select Cost.

</td></tr><tr><td>

Apply to all cost books

</td><td>

Option that applies this attribute adjustment to the product offering for all cost books.If this attribute adjustment applies only to a cost book line for a product offering, unselect this option.

</td></tr><tr><td>

Product offering

</td><td>

Product to which this adjustment applies. Select the field to display a list of products. The characteristics set for the product offering are displayed in the **Product Characteristics** field.

</td></tr><tr><td>

Number

</td><td>

System-generated alphanumeric value that identifies this cost-based attribute adjustment.

</td></tr><tr><td>

Cost book line

</td><td>

Option for selecting a cost book line to which the adjustment is applied. You can select this option if the **Apply to all cost books** option is unselected.Each cost book line can have only one attribute adjustment.

</td></tr><tr><td>

State

</td><td>

Status of the adjustment:-   Draft \(saved\)
-   Published
-   Retired
-   Archived


</td></tr><tr><td>

Start date

</td><td>

Date and time that this attribute adjustment begins.If you want to apply the adjustment to a cost book line, the **Start date** and **End date** must be within the cost book line start and end dates.

</td></tr><tr><td>

End date

</td><td>

Date and time that this attribute adjustment ends, if applicable.

</td></tr><tr><td>

Product characteristics

</td><td>

Product attributes used to differentiate product costs.

</td></tr></tbody>
</table>5.  Select **Save**.

6.  In the Attribute Adjustment page, select **Create Rule**.

    The Decision Table for the adjustment opens in Workflow Studio.

7.  Set the attribute pricing rule:

    1.  In the Conditions section, select **Add new decision row**.

    2.  In the row, select an attribute column and select the appropriate value.

        Use the **is** operator for each condition. For example, if an automation hub product has attribute columns labeled **4G** and **5G**, select each column and then select the appropriate value.

    3.  In the Results section, select the **Adjustment Type** column and choose the type of adjustment, for example Markdown % or Markdown amount.

    4.  In the **Adjustment Value** column, enter the adjustment amount.

        Every decision row needs an adjustment type and an adjustment value. The default result can stay empty.

    5.  Select **Save**.

        The adjustments are made to the cost book or the cost book line, depending on the options selected in step 3.

8.  Test your decision table.

    For information on testing your decision table before publishing it, see [Test a decision table in Workflow Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/test-decision-table-in-decision-builder.md).

9.  If this is a product-based cost attribute adjustment, select **Publish** in the **Details** tab for the attribute adjustment to make the attribute adjustment available.

    The cost-based attribute adjustments for the product offering are applied when agents add the product offering to an opportunity, quote, or an order.

    -   If publishing fails with `The product characteristics chosen in the attribute adjustment record do not match the conditions in the rule`, check each characteristic Code for a hyphen.
    -   If publishing fails with `The adjustment method or adjustment value is not configured for the decision row`, select **Edit Rule** and enter the adjustment type and value for each row.

