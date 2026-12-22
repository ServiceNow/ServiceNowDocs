---
title: Create and associate specification categories with model categories
description: Create product, service, and resource specification categories that you can associate with model categories to determine the product model and fulfillment workflow of a technical product offering.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-associate-specification-categories.html
release: brazil
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 1
breadcrumb: [Specifications and product offerings, Building the technical catalog with specifications, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create and associate specification categories with model categories

Create product, service, and resource specification categories that you can associate with model categories to determine the product model and fulfillment workflow of a technical product offering.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_manager

## About this task

When you add specification categories, you can associate product, service, and resource specifications with specific model categories for reporting purposes and determining the associated workflow. Specification categories work with defined decision tables that help resolve complex decisions that depend on multiple factors.

-   The associated model category determines how the ServiceNow AI Platform creates an asset from a configuration item \(CI\), and to what asset class it belongs. The category dictates how products, services, and resources are modeled within the legacy product catalog
-   Decision tables that are associated with the specification category determine how fulfillment workflows are generated for an ordered item.

To learn more about model categories and decision tables, see the following:

-   [Model categories](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/c_ModelCategories.md)
-   [Decision tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/decision-table.md)

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Specifications** &gt; **Specification Category**.

4.  Select **New**.

5.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the specification category.|
    |Model category|Model category to which the specification category belongs. Select a model category from the drop-down list.|

6.  Select **Save**.


## What to do next

Create product, service, and resource specifications and associate specification categories with them.

**Parent Topic:**[Setting up specifications and product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-product-catalog.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

