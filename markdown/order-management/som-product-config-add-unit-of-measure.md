---
title: Add a unit of measure to a product offering
description: Add a unit of measure \(UOM\) to a product offering in Sales Customer Relationship Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-product-config-add-unit-of-measure.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Create product offerings, Creating product offerings, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add a unit of measure to a product offering

Add a unit of measure \(UOM\) to a product offering in Sales Customer Relationship Management.

## About this task

A UOM belongs to a UOM class, such as Time or Quantity. An offering can have several active UOMs and one default UOM. If an offering has no default UOM, Each is used. A bundle always uses Each. An offering relationship uses one of the child offering's active UOMs.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_admin, sn\_prd\_pm.product\_catalog\_manager

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Offerings** &gt; **Product Offerings** and select the product offering that you’re working with from the list.

4.  Select **More**, and then select the **Unit of Measure** tab.

5.  Select **New**.

6.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Product offering|Name of the selected product offering.|
    |Unit of measure|Option for selecting an existing unit of measure or select **New** to add a new unit of measure.|
    |Default|Makes this the offering's default UOM. Selecting it clears the previous default. The first UOM you add is the default.|
    |Active|Option indicating the selected UOM is active. This option is selected by default. A default UOM is always active.|

7.  Select **Save**.


## What to do next

-   [Create product characteristics and characteristic options](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-characteristics.md)
-   [Add product visuals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-visuals.md)
-   [Add product catalog categories](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-offering-categories.md)
-   [Create product offering relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-offering-relationships.md)
-   [Add related contracts to product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-related-contracts.md)
-   [Create a product offering version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-create-new-version.md)
-   [Create product offering relationship groups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-relationship-groups.md)

**Parent Topic:**[Create product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-product-offering.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

