---
title: Create a rule entity filter
description: Create a rule filter for the product entity to be used in a product eligibility matrix. The rule filter defines how the rule is applied, for example to a product catalog, category, or offering.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-create-rule-entity-filter.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configuring product offer eligibility, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a rule entity filter

Create a rule filter for the product entity to be used in a product eligibility matrix. The rule filter defines how the rule is applied, for example to a product catalog, category, or offering.

## Before you begin

Determine the entity to which the filter applies, for example a particular product catalog, category, or a product offering.

Role required: sn\_prd\_pm.product\_catalog\_manager

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Context Rule Management** &gt; **Rule Entity Filter**.

4.  Select **New**.

    On the form, fill in the fields.

<table id="table_ztv_ndr_dcc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Filter name

</td><td>

Name of the filter, for example `Ineligible offers for CA`.

</td></tr><tr><td>

Entity

</td><td>

Product entity for the rule:-   Product catalog
-   Product offering category
-   Product offering
The default value is Product offering category.

</td></tr><tr><td>

Filter type

</td><td>

Type of filter to be applied:-   Static: Use a particular list to filter the product entity. This is the default value.
-   Dynamic: Set the conditions to filter the entity.


</td></tr><tr><td>

Code

</td><td>

System-generated alphanumeric number based on the filter name.

</td></tr><tr><td>

Product &lt;catalogs, categories, or offerings&gt;

</td><td>

The product catalog, category, or offering to be filtered, based on the **Entity** selected. This field appears only when Static is selected as the **Filter type**.

</td></tr><tr><td>

Condition

</td><td>

Condition to be used to filter the entity. Use the **Set conditions** builder to specify the conditions. This field appears only when Dynamic is selected as the **Filter type**.

</td></tr></tbody>
</table>5.  Select **Save**.

    The rule filter can now be used in a product eligibility matrix.


**Parent Topic:**[Configuring product offer eligibility](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-sales-eligibility.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

