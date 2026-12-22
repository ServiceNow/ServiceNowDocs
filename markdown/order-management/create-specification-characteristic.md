---
title: Create specification characteristics
description: Define characteristics for a product, service, or resource specification.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-specification-characteristic.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 2
breadcrumb: [Specifications and product offerings, Building the technical catalog with specifications, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create specification characteristics

Define characteristics for a product, service, or resource specification.

## Before you begin

[Create product characteristics and characteristic options](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-characteristics.md) that can be selected for a specification.

Role required: sn\_prd\_pm.product\_catalog\_manager

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Specifications** and select the specification for which characteristics are to be defined.

4.  In the Specification Characteristics tab, select **New**.

    To view an existing specification characteristic, on the **Specification Characteristics** list, select the link from the **Mandatory** column.

5.  In the form, fill in the fields.

<table id="table_m5z_prp_g1c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Characteristic

</td><td>

Characteristic for the specification. Select the characteristic.

 The list shows only characteristics you can still add. It leaves out characteristics already on the specification, unless they're choice, yes/no, or check box characteristics with options not yet added. For a published specification used by a product offering, the list shows only characteristics already on the specification. If you change this field, the Characteristic option field is cleared.

</td></tr><tr><td>

Characteristic option

</td><td>

Characteristic option for the specification. Required when the characteristic's input type is choice, yes/no, or check box. The list shows only options not yet added to this specification. To add several options of one characteristic, create one record for each option.

</td></tr><tr><td>

Order

</td><td>

Display order of the characteristic option. Lower numbers appear first. The default value is 10.

</td></tr><tr><td>

Specification

</td><td>

Specification you're adding the characteristic to. It's filled in automatically and is read-only.

</td></tr><tr><td>

Mandatory

</td><td>

Option indicating that the characteristic option is required to complete the order. This option is cleared by default.

 You can't add a mandatory characteristic to a published service or resource specification.

</td></tr><tr><td>

Default

</td><td>

Option indicating this characteristic option is the default choice. This option is cleared by default.A characteristic can have only one default option per specification. For text, number, date, and duration characteristics, this option is selected automatically when you enter a value.

</td></tr><tr><td>

Value

</td><td>

Default value for the characteristic, up to 40 characters. The field appears only when the characteristic's input type is single line text, integer, decimal, email, address, label, date, date/time, or duration.

</td></tr></tbody>
</table>6.  Select **Save**.


**Parent Topic:**[Setting up specifications and product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-product-catalog.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

