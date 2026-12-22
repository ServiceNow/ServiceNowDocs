---
title: Create cost book lines
description: Create a cost book line that defines the unit cost for a product offering.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-cost-book-lines.html
release: brazil
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 1
breadcrumb: [Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create cost book lines

Create a cost book line that defines the unit cost for a product offering.

## Before you begin

The product offering must have a pricing method set before you can create cost book lines for it.

Role required: sn\_csm\_pricing.pricelist\_administrator, sn\_csm\_pricing.pricelist\_manager

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Pricing** &gt; **Cost Books** and select the cost book.

4.  In the Cost Book Lines tab, select **New**.

5.  In the Create New Cost Book Line tab, fill in the form.

<table id="table_e11_gjx_y1c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

Unique system-assigned number for the cost book line.

</td></tr><tr><td>

Cost Book

</td><td>

Name of the cost book to which this line is added.

</td></tr><tr><td>

Code

</td><td>

System-generated alphanumeric number based on the cost book name and the line item to be created. Although the code is system-generated, you can edit it to represent any industry-specific code.

</td></tr><tr><td>

Product offering

</td><td>

Product to which this cost book line is associated.

</td></tr><tr><td>

Unit of measure

</td><td>

Unit of measure for the product.

</td></tr><tr><td>

Cost

</td><td>

Unit cost of the product, which is the cost incurred to produce or procure the product.

</td></tr><tr><td>

Start date

</td><td>

Starting date and time that the cost book is effective. Select the Calendar icon \[Omitted image "field-calendar.png"\] Alt text: to choose the start date and time, then select **OK**.

</td></tr><tr><td>

End date

</td><td>

Ending date and time of the cost book. After the ending time, the cost book is no longer active. Select the Calendar icon \[Omitted image "field-calendar.png"\] Alt text: to choose the end date and time, then select **OK**.

</td></tr><tr><td>

Pricing method

</td><td>

Type of pricing selected when the product offering was created: -   Recurring: Payment fee that occurs over certain intervals.
-   Non Recurring: one-time payment fee.
**Note:** The **Pricing Method** is auto-populated when the product offering is selected.

</td></tr><tr><td>

Periodicity

</td><td>

Frequency of recurring pricing:-   Monthly
-   Annually
**Note:** The **Periodicity** is auto-populated when the product offering is selected.

</td></tr></tbody>
</table>6.  Select **Save**.


**Related topics**  


[Copy a cost book](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/copy-cost-book.md)

[Control the default cost book on transaction header or header line](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-control-default-costbook.md)

