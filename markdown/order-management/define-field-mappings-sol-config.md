---
title: Define field mappings for a solution configuration
description: Define field mappings on a configurable product action to pass field values from the parent blueprint to the child blueprint when a child configuration is created.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/define-field-mappings-sol-config.html
release: brazil
topic_type: task
last_updated: "2026-12-05"
reading_time_minutes: 4
keywords: [field mapping, source field, target field, configurable product action, admin]
breadcrumb: [Setting up Solution configuration, ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Define field mappings for a solution configuration

Define field mappings on a configurable product action to pass field values from the parent blueprint to the child blueprint when a child configuration is created.

## Before you begin

-   A configurable product action exists on the parent blueprint. For more information, see [Create a configurable product action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-configurable-product-action.md).
-   Both the source fields \(on the parent blueprint\) and the target fields \(on the child blueprint\) exist and are of the same field type.

Role required: admin

## About this task

Field mapping is directional — values flow only from parent to child, one level at a time. Field mapping occurs at two moments:

-   When a child configuration is created: Any mapped source fields in the parent pass their current values to the mapped target fields in the child.
-   When a source field changes: If a buyer changes a mapped source field value during the session, the new value immediately syncs to the target field in the child.

Example: Consider a PC solution with a parent blueprint \(PC\) and child blueprints \(CPU, Memory, Storage\). The parent PC blueprint has a field "Employee ID". By mapping parent "Employee ID" to each child "Employee ID", all child configurations automatically receive the same employee identifier. If the buyer updates the parent "Employee ID", all child configurations immediately reflect the change. Child buyers cannot edit the "Employee ID" field in their configurations — it's read-only and controlled by the parent.

Key constraints and restrictions:

-   Field type must match: You can map fields only when both the source and target field are the same type. Supported types are Number, Text, Boolean, and Picklist. No type conversions are possible.
-   Read-only target fields: Once a field value is mapped to a target field in a child configuration, the buyer cannot change that value directly. The target field is read-only and updates only when the source field changes.
-   System fields: System fields \(like "Created On" or "Last Modified"\) can be source fields, but cannot be set as target fields.
-   No Sets or Product Pickers: An entire Set cannot be mapped as a single unit. However, individual fields inside a Set can be mapped. Product Pickers and their subfields cannot be mapped.
-   One level per mapping: Mappings are one level only: parent → child. If you have a 3-level hierarchy \(grandparent → parent → child\), define separate mappings at each level.

## Procedure

1.  Navigate to **All** &gt; **CPQ Administration**.

    The ServiceNow CPQ Administration panel opens.

2.  Open the parent blueprint in the ServiceNow CPQ admin console.

3.  Select **Rules** and open the rule that contains the configurable product action where you want to add field mappings.

4.  Open the configurable product action by clicking its row to expand it.

5.  In the **Field Mapping** section, click **Add Mapping**.

    A new mapping row appears with Source Field and Target Field columns.

6.  In the **Source Field** column, select the dropdown and select the field on the parent blueprint whose value you want to pass to the child.

7.  In the **Target Field** column, select the dropdown and select the field on the child blueprint that will receive the value.

    The field type must exactly match the source field type. For a list of supported field types and mapping constraints, see [Define field mappings for a solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/define-field-mappings-sol-config.md).

8.  Repeat steps 4–6 to add additional field mappings.

9.  Save and deploy the parent blueprint.

    The field mappings are now active. When a buyer creates a child configuration, the mapped values are populated and synchronized.


## Result

Field values from the parent blueprint are now passed to the corresponding fields in the child blueprint when the child configuration is created. If a buyer changes a source field value, the mapped target field in the child configuration updates automatically. Target fields remain read-only to buyers.

## Field mapping form reference

|Column|Description|
|:-----|:----------|
|Source Field|A field on the parent blueprint whose value is passed to the child configuration. Supported types: Number, Text, Boolean, and Picklist. System fields can be used as source fields.|
|Target Field|A field on the child blueprint that receives the value from the source field. Must be the same type as the source field. Becomes read-only in the child configuration. System fields cannot be target fields.|

## What to do next

After defining field mappings:

-   To test mapping behavior, launch the parent product in the quoting application and verify that the target fields in the child configuration receive the expected values. See [Launch a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/launch-solution.md).
-   To review the complete list of supported field types and mapping constraints, see [Solution configuration limits for buyers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-solution-configuration-limits.md) and [Solution configuration terminology](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-solution-configuration-terminology.md).
-   To troubleshoot mapping issues, see [Troubleshoot configurable product actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/troubleshoot-configurable-product-actions.md).

**Related topics**  


[Create a configurable product action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-configurable-product-action.md)

