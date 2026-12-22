---
title: Make minor changes to published specifications
description: Make minor changes to certain fields in a published specification and its related entities.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/make-minor-changes-published-specs.html
release: brazil
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 1
breadcrumb: [Minor changes to published offerings, Publishing and managing catalog entity versions, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Make minor changes to published specifications

Make minor changes to certain fields in a published specification and its related entities.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_manager or sn\_prd\_pm\_adv.catalog\_creator

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to  **Specifications** and select one of the following options. 

    -   Product Specifications
    -   Service Specifications
    -   Resource Specifications
4.  Select a specification record you want to change.

    You can change any of the minor fields listed in the following table.

<table id="table_zfd_dt4_4hc"><thead><tr><th>

Entity

</th><th>

Fields that can be updated

</th></tr></thead><tbody><tr><td>

-   Product Specification
-   Service Specification
-   Resource Specification


</td><td>

-   Name
-   Display name
-   Description
-   Line
-   External code


</td></tr><tr><td>

Specification Characteristics

</td><td>

-   Order
-   Mandatory \(you can clear it, but you can't select it again after you save\)


</td></tr><tr><td>

New Specification Characteristic

</td><td>

Add characteristic options

</td></tr><tr><td>

Specification Relationships

</td><td>

-   Order
-   Quantity characteristic


</td></tr></tbody>
</table>    To change Order or Mandatory for a characteristic, on the **Specification Characteristics** tab, select the value in the **Characteristic option** or **Mandatory** column. Selecting the value in the **Characteristic** column opens the characteristic definition instead.

5.  Add a specification characteristic.

    1.  Navigate to the **Specification Characteristics** tab.

    2.  Select **New**.

    3.  On the form, fill in the fields.

        For a description of form fields, see [Create specification characteristics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-specification-characteristic.md).

        The **Mandatory** and **Default** options are turned off.

    4.  Select **Save**.

6.  Add a specification relationship.

    1.  Navigate to the **Specification Relationships** tab.

    2.  Select **New**.

    3.  On the form, fill in the fields.

        For a description of form fields, see [Create specification relationships and quantity mappings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-specification-rels.md).

        The **Mandatory** option is turned off.

    4.  Select **Save**.


**Parent Topic:**[Minor changes to published product offerings and specifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/minor-updates-published-offerings-specs.md)

