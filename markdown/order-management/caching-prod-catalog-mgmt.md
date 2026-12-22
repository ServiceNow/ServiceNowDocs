---
title: Caching in Product Catalog Management
description: The Product Catalog Management application uses caching to improve user interface performance when agents access product catalogs and product offerings through the product configurator.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/caching-prod-catalog-mgmt.html
release: brazil
topic_type: concept
last_updated: "2026-12-13"
reading_time_minutes: 2
breadcrumb: [Maintaining and scaling the product catalog, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Caching in Product Catalog Management

The Product Catalog Management application uses caching to improve user interface performance when agents access product catalogs and product offerings through the product configurator.

The product offering catalog and configurable product offerings have hierarchical structures that require frequent database retrieval when they’re used. To improve performance, these hierarchical structures are cached when you publish these features.

When you change a published product offering or product specification, its cached configuration is cleared automatically. The cache is also cleared for the parent product offerings in a bundle hierarchy and, for a product specification change, for the product offerings that use that specification. These changes include:

-   Adding or updating characteristics and characteristic options
-   Adding or reordering child product offerings and product specification relationships
-   Updating relationship groups
-   Updating the name, display name, or description

The cache is rebuilt the next time the product offering is opened, for example, when an agent opens it in the product configurator. As a result, the first time the product offering is opened after a change, it can take longer to load.

Some changes don't clear the cache automatically. As a product catalog admin or manager, when you make the following changes to a published product offering or product offering catalog, you must manually update the associated cache so that you can immediately see the changes just made:

-   **Unit of Measure** \(UOM\) in product offerings: Although you can change a published product offering only through minor updates or a new version, you can change the default Unit of Measure. After updating the UOM, you must update the product offering cache.
-   **Product offering catalog changes**: If you change the hierarchies for catalog to category or category to sub-category hierarchies, you must update the product offering catalog cache.

For details on regenerating these caches, see [Update a cache in Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-update-cache-catalog-mgmt.md).

-   **[Update a cache in Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-update-cache-catalog-mgmt.md)**  
Regenerate the cache associated with product offerings or product offering catalogs after changing the Unit of Measure in a product offering or category-related hierarchies in a product offering catalog.

**Parent Topic:**[Maintaining and scaling the product catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/maintaining-scaling-product-catalog.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

