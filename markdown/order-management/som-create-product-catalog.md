---
title: Create a product offering catalog
description: Create a product catalog that lists the product offerings available to your customers. Catalogs are top-level entities in the catalog hierarchy. Catalogs have categories and categories can have sub-categories or product offers.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-create-product-catalog.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 2
breadcrumb: [Setting up catalog structure, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a product offering catalog

Create a product catalog that lists the product offerings available to your customers. Catalogs are top-level entities in the catalog hierarchy. Catalogs have categories and categories can have sub-categories or product offers.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_manager

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Offerings** &gt; **Product Offering Catalogs**.

4.  Select **New**.

    In the form, fill in the fields.

<table id="table_ltt_nkn_11c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

System-generated number that identifies the product catalog.

</td></tr><tr><td>

Name

</td><td>

Name of the catalog.

</td></tr><tr><td>

Thumbnail image

</td><td>

Thumbnail image of your catalog. Select **Attach Image** to upload your image.

</td></tr><tr><td>

Image

</td><td>

Image of your catalog. Select **Attach image** to upload your image.

</td></tr><tr><td>

Default

</td><td>

Option that indicates this catalog is the default catalog displayed to your agents. Only one published catalog can be the default. A default catalog must have an empty end date and a start date of today or earlier, and you can't delete it. The default catalog always appears first, before the other catalogs, which are sorted by display order.

</td></tr><tr><td>

Description

</td><td>

A brief description of your product catalog.

</td></tr><tr><td>

State

</td><td>

State of the catalog. The supported life cycle states are In Draft, Published, Retired, and Archived.

</td></tr><tr><td>

Start date

</td><td>

Date that the catalog is available for Sales Customer Relationship Management applications. Select the Calendar icon to choose the start date, then select **OK**.

</td></tr><tr><td>

End date

</td><td>

Date that the catalog is no longer available for use in Sales Customer Relationship Management. Select the Calendar icon to choose the end date, then select **OK**.

</td></tr><tr><td>

Code

</td><td>

System-generated product code for the catalog. The system automatically generates a code based on the catalog **Name** entered, but you can change the value. You can change the code only while the catalog is in the In Draft state. The code can include any character except an asterisk \(\*\) or a percent sign \(%\). When you save, letters are converted to uppercase and any \* or % characters are removed. For example, `bl-ui.test/1` is saved as `BL-UI.TEST/1`.

</td></tr><tr><td>

Display order

</td><td>

Number that sets where this catalog appears relative to other catalogs. Catalogs display in ascending order by this number, then alphabetically. The default value is 999999. Leave this field empty to sort the catalog alphabetically with other unordered catalogs.

</td></tr></tbody>
</table>5.  Select **Save**.

    The product offering catalog is in the In Draft state.

6.  Select **Publish**.

    The catalog state changes to Published. The Categories tab opens for creating a product offering category.


## What to do next

Create product offering categories.

Publish the catalog before you publish its categories. You can publish a category only after its parent catalog or category is published.

**Parent Topic:**[Setting up catalog structure](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/plan-setup-catalog-structure.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

