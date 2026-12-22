---
title: Create price list lines
description: Create a price list line and associate it to a product offering.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-create-price-list-line.html
release: brazil
topic_type: task
last_updated: "2026-12-12"
reading_time_minutes: 2
breadcrumb: [Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create price list lines

Create a price list line and associate it to a product offering.

## Before you begin

The product offering must have a pricing method set before you can create price list lines for it.

Role required: sn\_csm\_pricing.pricelist\_administrator, sn\_csm\_pricing.pricelist\_manager

## About this task

Each price list line needs a product offering, a unit of measure, a base list price, and a start date. The line's dates must be within the start and end dates of the price list. You can't add two lines for the same product offering and unit of measure with overlapping dates.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Pricing** &gt; **Price Lists** and select the price list to which you're adding the price list line.

4.  In the Price List Lines tab, select **New**.

5.  On the form, fill in the fields.

<table id="table_w3v_nrz_y1c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

Unique system-assigned number for the price list line.

</td></tr><tr><td>

Price List

</td><td>

Name of the price list.

</td></tr><tr><td>

Code

</td><td>

System-generated alphanumeric number based on the price list name.

</td></tr><tr><td>

Product Offering

</td><td>

Product offering that this price list line prices.

</td></tr><tr><td>

Unit of Measure

</td><td>

Unit that the price applies to, for example Each. Filled in from the product offering you select, and cleared if you clear the product offering.

</td></tr><tr><td>

Base list price

</td><td>

Price set for the product offering, which is the full price that a product or service is sold for, without any discounts or promotions applied. Set in the currency of the price list, which you can't change on the line.**Note:** On an instance that uses a single currency, a price list currency that differs from the instance currency shows the message `The currency for the price list line is different from the single currency set for your instance. Consider changing the currency to match the single currency used in your instance.`

</td></tr><tr><td>

Derived price

</td><td>

Option that enables derived pricing \(also called related product pricing\) for product offerings associated with this price list line. For more information, see [Configuring derived pricing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-related-product-pricing.md).

</td></tr><tr><td>

Floor price

</td><td>

Minimum unit price allowed for the product offering on this price list. If the calculated price is lower, the pricing engine raises it to the floor price.

</td></tr><tr><td>

Ceiling price

</td><td>

Maximum unit price allowed for the product offering on this price list. If the calculated price is higher, the pricing engine lowers it to the ceiling price.

</td></tr><tr><td>

Start Date

</td><td>

Starting date and time that the price list line is effective. Select the Calendar icon \[Omitted image "calendar-icon.png"\] Alt text: to choose the start date and time, then select **OK**. Defaults to the start date of the price list.

</td></tr><tr><td>

End Date

</td><td>

Ending date and time that the price list line is no longer effective. After this time, the price list line is no longer active. Select the Calendar icon \[Omitted image "calendar-icon.png"\] Alt text: to choose the end date and time, then select **OK**. Defaults to the end date of the price list.

</td></tr><tr><td>

Pricing Method

</td><td>

Type of pricing selected when the product offering was created: -   Recurring: Payment fee that occurs over certain intervals.
-   Non Recurring: one-time payment fee.


</td></tr><tr><td>

Periodicity

</td><td>

Frequency of recurring pricing:-   Monthly
-   Annually


</td></tr></tbody>
</table>6.  Select **Save**.


