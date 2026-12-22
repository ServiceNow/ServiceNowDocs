---
title: Add product catalog categories
description: Use the Product Offering Categories tab to organize your products in groups in Sales Customer Relationship Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-product-config-offering-categories.html
release: brazil
topic_type: task
last_updated: "2026-11-23"
reading_time_minutes: 3
breadcrumb: [Create product offerings, Creating product offerings, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add product catalog categories

Use the Product Offering Categories tab to organize your products in groups in Sales Customer Relationship Management.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_admin, sn\_prd\_pm.product\_catalog\_manager

## About this task

Product catalog categories help organize products into groups, which makes it easier for order agents to find products while creating orders or building quotes. Catalog categories are associated with a catalog. For more information about catalogs, see [Create a product offering catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-product-catalog.md).

You can add a product offering to a draft category, but the category must be published before you can publish the offering. To publish a product offering, you must assign it to a published category that has the **Leaf** option selected. You can’t add an offering to a category that isn’t a leaf.

This procedure explains the Product Offering Categories tab. To set up categories before adding products, see [Create a product offering category](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-product-offering-category.md).

**Note:** Creating a product offering category and associating it to the product offering is required for validating product offerings before publishing them using the In Test and Staged intermediate life cycle states. For more information on the life cycle states, see [Validating product offerings before publishing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/extended-product-lifecycle-states.md).

You can also ask the product offering AI agent in the ServiceNow Otto panel to add an existing category to a product offering. For more information, see [Create a product offering using the product offering AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-offering-product-catalog-agent.md).

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Offerings** &gt; **Product Offerings** and select the product offering you're working with.

    You can't add a product offering that's in the Retired or Archived state to a category.

4.  Select the **Product Offering Categories** tab.

5.  Select **New**.

6.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Category|Select an existing draft or published leaf category. A category with Leaf cleared can’t hold offerings.|
    |Product offering|Name of the product offering you're working with.|

7.  Select **Save**.

8.  Review the category information and select one of the following options.

    -   Ready for Test
    -   Publish
    The category is available to add product offerings or create child categories.


## What to do next

-   [Create product characteristics and characteristic options](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-characteristics.md)
-   [Add product visuals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-visuals.md)
-   [Add related contracts to product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-related-contracts.md)
-   [Add a unit of measure to a product offering](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-unit-of-measure.md)
-   [Create a product offering version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-create-new-version.md)
-   [Create product offering relationship groups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-relationship-groups.md)

**Parent Topic:**[Create product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-create-product-offering.md)

**Related topics**  


[Validating product offerings before publishing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/extended-product-lifecycle-states.md)

