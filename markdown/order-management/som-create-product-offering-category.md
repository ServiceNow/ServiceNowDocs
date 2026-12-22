---
title: Create a product offering category
description: Define a product offering category used to organize similar product offerings in a catalog. Product categories make it easier for agents to browse and navigate product offerings when creating opportunities, quotes, and orders.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-create-product-offering-category.html
release: brazil
topic_type: task
last_updated: "2026-11-17"
reading_time_minutes: 3
breadcrumb: [Setting up catalog structure, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a product offering category

Define a product offering category used to organize similar product offerings in a catalog. Product categories make it easier for agents to browse and navigate product offerings when creating opportunities, quotes, and orders.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_admin, sn\_prd\_pm.product\_catalog\_manager

## About this task

**Note:** Creating a product offering category and associating it to the product offering is required for validating product offerings before publishing them using the In Test and Staged intermediate life cycle states. For more information on the life cycle states, see [Validating product offerings before publishing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/extended-product-lifecycle-states.md).

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Offerings** &gt; **Product Offering Categories**.

4.  Select **New**.

5.  In the form, fill in the fields.

<table id="table_klq_jdn_11c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

A unique system-defined number that identifies the product category.

</td></tr><tr><td>

Name

</td><td>

Name of the category.

</td></tr><tr><td>

Leaf

</td><td>

Option indicating there are no subcategories for this category. Selecting **Leaf** means the category can have product offers but not subcategories. If **Leaf** isn’t selected, the category can only have subcategories but not product offers. To publish a product offering, you must assign it to a published leaf category.On a saved category, clearing **Leaf** deletes the category's product offering associations, and selecting **Leaf** deletes its child category associations.

</td></tr><tr><td>

Thumbnail image

</td><td>

Thumbnail image for the product offering category. Select **Attach Image** to upload your image.

</td></tr><tr><td>

Image

</td><td>

Image of the product offering category. Select **Attach Image** to upload your image.

</td></tr><tr><td>

Description

</td><td>

A brief description of the category.

</td></tr><tr><td>

State

</td><td>

State of the category:-   In Draft: Initial state of the category, before it's published.
-   Published: The product category has been published to the catalog. After a category is published, you can't update or delete it. You can retire or archive it if there are no associated product offerings.
-   Retired: Category has been retired and is no longer active. The category can’t be updated.
-   Archived: Category has been archived and is no longer available for use.


</td></tr><tr><td>

Start date

</td><td>

Date that the category is available in the catalog.

</td></tr><tr><td>

End date

</td><td>

Date that the category is no longer used in the catalog.

</td></tr><tr><td>

Code

</td><td>

Product code for the category. The system automatically generates a code based on the category name entered, but you can change the value. You can change the code only while the category is in the In Draft state. The code can include any character except an asterisk \(\*\) or a percent sign \(%\). When you save, letters are converted to uppercase and any \* or % characters are removed. For example, `pc-ma*c-%12_3` changes to `PC-MAC-12_3`.

</td></tr></tbody>
</table>6.  Select **Save**.

7.  Associate the category to a catalog.

    1.  In the Catalogs tab, select **New**.

    2.  In the Catalog Category form, select the published Catalog to which this category belongs.

    3.  Control where the category appears relative to the catalog's other categories by entering a value in the **Display order** field.

        If left empty, the categories are sorted alphabetically with other unordered categories in this catalog.

    4.  Select **Save**.

8.  In the Details tab for the category, select **Publish**.

    You can publish the category only after its catalog or parent category is published.

    The category state changes to Published and is added to the selected catalog.

9.  If needed, define the parent category and subcategories for the category using the Parent categories and Child categories tabs.


## What to do next

[Create product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-product-offering.md).

**Parent Topic:**[Setting up catalog structure](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/plan-setup-catalog-structure.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

