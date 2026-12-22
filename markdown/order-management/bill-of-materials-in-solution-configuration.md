---
title: Bill of materials in solution configuration
description: The solution bill of materials \(BOM\) consolidates products from all configurations in a session into a single, unified view that includes child and grandchild configurations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/bill-of-materials-in-solution-configuration.html
release: brazil
topic_type: concept
last_updated: "2026-12-05"
reading_time_minutes: 2
keywords: [bill of materials, solution BOM, product hierarchy, solution hierarchy, unique identifier, parent product, configuration]
breadcrumb: [Solution configurations, ServiceNow CPQ Configurator, Configure, price, quote, Explore, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Bill of materials in solution configuration

The solution bill of materials \(BOM\) consolidates products from all configurations in a session into a single, unified view that includes child and grandchild configurations.

## What is a solution BOM

The solution BOM is a roll-up of all products added across every configuration in a session. It includes the solution root and every child and grandchild configuration to any depth.

Unlike the solution hierarchy, which describes the parent-child relationships between configurations, the solution BOM shows the product hierarchy. Individual products nest within each other based on the product action properties defined in each blueprint.

## Solution hierarchy vs. BOM hierarchy

The solution hierarchy and BOM hierarchy are independent and may not reflect each other:

-   Solution hierarchy: Describes how configurations relate to each other — parent → child → grandchild. Maximum depth is 4 levels.
-   BOM hierarchy: Describes how products nest within each other, controlled by the **parentProduct** and **uniqueIdentifier** properties in each product action. Can have arbitrary depth.

Example: A child configuration might add products at the top level of the BOM, even though the configuration itself sits deeper in the solution hierarchy.

## How the solution BOM builds

When a child configuration is created, the products added in that configuration are incorporated into the solution BOM based on their **parentProduct** and **uniqueIdentifier** settings. If a product already exists in the BOM at that parent level with the same ID, the unique identifier distinguishes it. The new product appears as a separate line item.

## Unique identifier requirement

When two child products share the same **parentProduct** and **productID** but should appear as distinct entries in the BOM, each requires a unique **uniqueIdentifier** value.

Example: Two child configurations each add a CPU product with the same parent and product ID. One uses **uniqueIdentifier** `CPU-01` and the other uses `CPU-02`. Both appear as separate line items in the BOM.

## Viewing the solution BOM

Buyers can view the solution BOM during a configuration session using the **View Full Solution** button in the solution navigation sidebar. See [View the solution bill of materials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-solution-bom.md) for step-by-step instructions.

**Related topics**  


[View the solution bill of materials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-solution-bom.md)

[Solution configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/solution-configurations.md)

[Understand Solution navigation and layout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/solution-navigation-layout.md)

[Create a configurable product action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-configurable-product-action.md)

