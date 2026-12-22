---
title: Solution configuration design reference
description: Solution configurations follow specific design constraints and structural patterns, including hierarchy limits, layout inheritance rules, and bill-of-materials construction logic.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/solution-configuration-design-reference.html
release: brazil
topic_type: concept
last_updated: "2026-12-05"
reading_time_minutes: 3
keywords: [solution configuration design, hierarchy depth, layout inheritance, bill of materials]
breadcrumb: [Setting up Solution configuration, ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Solution configuration design reference

Solution configurations follow specific design constraints and structural patterns, including hierarchy limits, layout inheritance rules, and bill-of-materials construction logic.

## Design considerations and constraints

Use the following design constraints and patterns to guide your configuration architecture:

-   Unidirectional flow: Data flows only from parent to child configurations. You cannot map values from a child back to a parent.
-   Single-level propagation: Field values are mapped one level at a time—from parent to child or child to grandchild. To propagate values across multiple levels, define mappings independently on each blueprint in the chain.
-   Type consistency: Fields can only be mapped to fields of the same type. Text cannot be converted to number, picklist cannot be converted to boolean, and so on.
-   Supported types: Only Number, Text, Boolean, and Picklist fields can be mapped.
    -   Mapping an entire Set or Product Picker is not supported.
    -   Individual fields within a Set can be mapped to a target field.
    -   Product Picker subfields cannot be mapped.
-   Target field constraints: Target fields become read-only during configuration. Buyers cannot change mapped values directly.
-   System fields: System fields can be used as source fields but cannot be target fields. When a system field is a source, the value is taken from the configuration that started the session.

## Layout and solution navigation design

-   Header action scope: Header actions are defined per blueprint and function scoped to that blueprint's configuration.
-   Solution navigation sidebar: The navigation sidebar appears automatically when the first child configuration is added to a solution. It provides controls for managing the configuration nodes.
-   Layout inheritance: Each solution component displays its own layout from the layouts associated with the current blueprint. When viewing a solution, the header, background style, buttons, and product list display come from the solution root layout defined in the root blueprint.

## Bill of materials \(BOM\) construction

-   Solution BOM vs. individual BOMs: The solution bill of materials is the aggregated rollup of all products across all configurations. It differs from the BOM of an individual configuration, which shows only products in that single configuration.
-   Solution hierarchy vs. BOM hierarchy: The solution hierarchy \(the parent-child links defined through configurable product actions\) does not determine the BOM hierarchy. Products appear in the BOM based on how they were added within each configuration, not based on the solution hierarchy.
-   Default product list replacement: When a configuration becomes part of a solution \(has child configurations\), the default product list component is hidden and replaced by a **View Full Solution** button in all configurations. This button displays the entire solution BOM. Additional product lists added as tiers reflect only the currently selected configurable product and child configurations below it.
-   Unique identifiers for solution nodes: Set-based configurations with multiple nodes require each node to be uniquely identified in the BOM. Use a unique identifier field or naming convention to distinguish nodes.

## Hierarchy structure and depth

-   Maximum depth: Solutions can have a maximum hierarchy depth of 4 levels, including the solution root. See [Solution configuration limits for buyers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-solution-configuration-limits.md) for all structural limits.
-   Circular references: A blueprint cannot appear more than once in any path from a child configuration back to the solution root. This prevents circular dependencies.
-   Multi-level inheritance: When a child blueprint itself has child configurations \(becoming a parent\), data can be mapped across each parent-child boundary independently by defining mappings on each blueprint.

## Design general guidelines

-   Plan your hierarchy upfront: Sketch out the parent-child blueprint relationships and field mappings before creating the configurable product actions.
-   Minimize re-mapping: When possible, define all needed field mappings at each level rather than relying on data to propagate through multiple levels.
-   Use meaningful conditions: Make the conditions in configurable product actions clear and distinct so that child configurations are added predictably.
-   Test in a sandbox: Deploy your solution configuration in a non-production environment to verify field mapping, layout inheritance, and BOM construction before releasing to production.
-   Document your structure: Keep a diagram or document of your solution hierarchy and field mapping strategy for maintenance and future enhancements.

**Related information**  


[Enable solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-solution-configuration.md)

[Create a configurable product action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-configurable-product-action.md)

[Define field mappings for a solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/define-field-mappings-sol-config.md)

