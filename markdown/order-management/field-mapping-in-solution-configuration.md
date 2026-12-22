---
title: Field mapping in solution configuration
description: Field mapping defines how field values pass from a parent blueprint to a child blueprint. Values transfer when a child configuration is created or when a mapped source field changes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/field-mapping-in-solution-configuration.html
release: brazil
topic_type: concept
last_updated: "2026-12-05"
reading_time_minutes: 3
keywords: [field mapping, parent blueprint, child blueprint, value transfer, read-only fields, system fields, mapping restrictions]
breadcrumb: [Solution configurations, ServiceNow CPQ Configurator, Configure, price, quote, Explore, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Field mapping in solution configuration

Field mapping defines how field values pass from a parent blueprint to a child blueprint. Values transfer when a child configuration is created or when a mapped source field changes.

## How field mapping works

When you define a configurable product action in a parent blueprint, you can specify field mappings that connect fields from the parent to fields in the child blueprint. Field mapping is directional — values flow only from parent to child, one level at a time.

Field mapping occurs at two moments:

-   When a child configuration is created: Any mapped source fields in the parent pass their current values to the mapped target fields in the child.
-   When a source field changes: If a buyer changes a mapped source field value during the session, the new value immediately syncs to the target field in the child.

Target fields become read-only in the child configuration — the buyer cannot directly edit a value that was mapped from the parent. To continue mapping across multiple blueprint levels, define the mappings on each blueprint in the chain independently.

## Example use case

Consider a PC solution with a parent blueprint \(PC\) and child blueprints \(CPU, Memory, Storage\).

-   The parent PC blueprint has a field "Employee ID".
-   Each child blueprint has an "Employee ID" field that should match the parent.
-   By mapping parent "Employee ID" to each child "Employee ID", all child configurations automatically receive the same employee identifier.
-   If the buyer updates the parent "Employee ID", all child configurations immediately reflect the change.
-   Child buyers cannot edit the "Employee ID" field in their configurations — it's read-only and controlled by the parent.

## Supported field types for mapping

You can map fields only when both the source and target field are the same type. The following field types support mapping:

-   Number
-   Text
-   Boolean
-   Picklist

You cannot perform type conversions in mapping — for example, you cannot map a Picklist to a Text field.

## Mapping restrictions and limitations

-   **Read-only target fields**

    Once a field value is mapped to a target field in a child configuration, the buyer cannot change that value directly. The target field is read-only and updates only when the source field changes.

-   **System fields**

    System fields \(like "Created On" or "Last Modified"\) can be source fields, but cannot be set as target fields. System fields always reflect values from the source configuration that initiated the solution.

-   **Sets cannot be mapped directly**

    An entire Set cannot be mapped as a single unit. However, individual fields inside a Set can be mapped to fields in the child.

-   **Product Pickers cannot be mapped**

    Entire Product Pickers and their subfields cannot be mapped to child blueprint fields.

-   **One level per mapping**

    Mappings are one level only: parent → child. If you have a 3-level hierarchy \(grandparent → parent → child\), define separate mappings at each level.


## To configure field mapping

Field mapping is defined as part of a configurable product action in the parent blueprint's rules. See [Define field mappings for a solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/define-field-mappings-sol-config.md) for step-by-step instructions.

**Related topics**  


[Solution configuration limits for buyers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-solution-configuration-limits.md)

**Configure field mapping**  


[Define field mappings for a solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/define-field-mappings-sol-config.md)

**Understand the basics**  


[Solution configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/solution-configurations.md)

[Create a configurable product action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-configurable-product-action.md)

**Know the constraints**  


