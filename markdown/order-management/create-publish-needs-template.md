---
title: Create a needs template and set the catalog relationship
description: Define a needs template for a decision tree and associate the template with the product catalog to which it belongs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-publish-needs-template.html
release: brazil
topic_type: task
last_updated: "2026-11-23"
reading_time_minutes: 2
breadcrumb: [Configuring needs analysis, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a needs template and set the catalog relationship

Define a needs template for a decision tree and associate the template with the product catalog to which it belongs.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_admin

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Needs** &gt; **Needs Template** and select **New**.

    On the form, fill in the fields.

<table id="table_vtf_v4k_c1c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

Unique system-assigned number that identifies the needs template.

</td></tr><tr><td>

Name

</td><td>

Name of the needs template, for example Home Tech Product Selection Guide.

</td></tr><tr><td>

Decision tree

</td><td>

Name of the decision tree that has the questionnaire to determine customer product needs.

</td></tr><tr><td>

Description

</td><td>

Brief description of the needs template.

</td></tr><tr><td>

Start date

</td><td>

Date that the needs template becomes effective and is listed in the product selection catalog.

</td></tr><tr><td>

End date

</td><td>

Date that the needs template is no longer effective and not listed in the product selection catalog.

</td></tr><tr><td>

State

</td><td>

Stage of the needs template:-   In Draft: Initial state of the needs template. The template hasn’t been published yet.
-   Published: Template has been published. After a template is published, you can't update or delete it.


</td></tr></tbody>
</table>4.  Select **Save**.

    The Needs Template Relationship tab opens. The needs template is also listed in the Needs Template list.

5.  In the Needs Template Relationship tab, set the catalog relationship.

    1.  Select **New**, which opens the Create New Needs Template Relationship form.

    2.  In the **Catalog** field, select the published Product Offering Catalog to which this needs template belongs.

    3.  Select **Save**.

        The selected catalog name is listed under the **Catalog** field in the Needs Template Relationships section.

6.  Select **Publish** to make the specified catalog available in the product selection guide.


**Parent Topic:**[Configuring needs analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-needs-analysis.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

