---
title: Relating and bundling product offerings
description: Create relationships and relationship groups between product offerings to sell them together as bundles or configurable packages.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/relating-bundling-product-offerings.html
release: brazil
topic_type: concept
last_updated: "2026-11-18"
reading_time_minutes: 1
breadcrumb: [Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Relating and bundling product offerings

Create relationships and relationship groups between product offerings to sell them together as bundles or configurable packages.

Relationships link a parent offering to child offerings. Relationship groups set how many child offerings an agent can or must select, and quantity settings control how child quantities follow the parent.

Relationships are needed only for configurable and bundled offerings. Agents can't configure a package correctly unless these rules are in place.

Create the parent and child offerings first. After you set up relationships, publish the offerings.

-   **[Create product offering relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-offering-relationships.md)**  
Create product relationships to bundle products and services together to make ordering more convenient. Product offering relationships drive the order capture experience by letting you group multiple product offerings into bundles. Bundles can also be added to other bundles in relationship groups.
-   **[Create product offering relationship groups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-relationship-groups.md)**  
Use relationship groups to organize child offer options or relationships into logical groups and set up cardinality rules at the group level in Sales Customer Relationship Management. Groups of product offerings then appear on the product configurator.
-   **[Multiple configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/multiple-child-offering-configurations.md)**  
As a product catalog manager, when you define a configurable product offering, you can enable agents to add multiple configurations of a child product offering. When agents add multiple configurations, they can change the quantity for each configuration of the offering, define each configuration as a separate line item, and select the appropriate options and characteristics for each configuration.
-   **[Control cascading quantity values in child product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-activate-cascade-quantity.md)**  
Control how the quantities for child line items in a product offering for an opportunity, quote, or order are calculated by using the **sn\_prd\_pm.enable\_cascade\_quantity** system property.

**Parent Topic:**[Configuring product offerings and catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-managing-product-catalogs.md)

