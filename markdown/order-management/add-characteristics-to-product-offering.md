---
title: Add characteristic and characteristic options to a product offering
description: Add characteristic and characteristic options to an existing product offering using the Product Offering Characteristics tab in Sales Customer Relationship Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/add-characteristics-to-product-offering.html
release: brazil
topic_type: task
last_updated: "2026-11-17"
reading_time_minutes: 2
breadcrumb: [Defining product characteristics, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add characteristic and characteristic options to a product offering

Add characteristic and characteristic options to an existing product offering using the Product Offering Characteristics tab in Sales Customer Relationship Management.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_admin

## About this task

There are a number of ways to create characteristic and characteristic options. The following procedure lets you add characteristics to product offerings that already exist but have not been published.

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Offerings** &gt; **Product Offerings** and select the product offering that you're working with.

4.  In the **Product Offering Characteristics** tab, select **New**.

5.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Specification|Product specification associated with the characteristic. This field is available only if you have selected a product specification while creating a product offering.|
    |Characteristic|Product offering characteristic. Select an existing characteristic. Select **New** to create a characteristic.|
    |Characteristic option|Characteristic option for the product offering. Select an existing characteristic option or select **New** to create options.|
    |Characteristic type|Type of the characteristic: None, Coverage, or Coverage and Usage. The default value is None.|
    |Value|Default value for the characteristic, applicable only when the characteristic's input type is single-line text, integer, email, address, label, decimal, date, date/time, or duration. This field is available only when the characteristic has one of these input types. For choice, complex, or boolean characteristics, use the characteristic option instead.|
    |Product model|Product model associated with the characteristic. This field is automatically set to the product model of the product offering.|
    |Product offering|Product offering that you're working with. This field is automatically set.|
    |Order|Numerical order for the options. Options designated with the number 1 appear first in the order.|
    |Mandatory|Option indicating that the characteristic option is required to complete the order.|
    |Default|Option indicating this characteristic option is the default choice.|
    |Customer input required|Option indicating that consumer input is required for the product option. This option is selected by default.|

6.  Select **Save**.

    The product offering characteristic is added to the product offering. Select the characteristic in the **Product Offering Characteristics** tab to make further changes.


**Parent Topic:**[Defining product characteristics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/defining-prod-characteristics.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

