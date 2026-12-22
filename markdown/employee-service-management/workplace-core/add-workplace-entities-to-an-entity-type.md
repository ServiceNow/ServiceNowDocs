---
title: Add workplace entities to an entity type
description: Create workplace entities based on your organization's business structure. Specify the entity type to which they belong. You can also specify a parent to the entity based on its hierarchy.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-core/add-workplace-entities-to-an-entity-type.html
release: brazil
product: Workplace Core
classification: workplace-core
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Configure Workplace entities and entity types, Manage, Workplace Core, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add workplace entities to an entity type

Create workplace entities based on your organization's business structure. Specify the entity type to which they belong. You can also specify a parent to the entity based on its hierarchy.

## Before you begin

[Add a workplace entity type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-core/add-a-workplace-entity-type.md)

Role required: Workplace manager

## About this task

Create and associate a workplace entity with an entity type so that it can be easily classified. Assign the entity to a parent.

## Procedure

1.  Navigate to **All** &gt; **Workplace Core** &gt; **Administration** &gt; **Workplace Entities**.

2.  Select **New**.

3.  On the form, fill in the fields.

<table id="table_lzk_n24_tyb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the workplace entity.

</td></tr><tr><td>

Parent

</td><td>

Locate the Parent field or hierarchy configuration option on the entity form.If this entity sits beneath another custom entity, select the parent record to build your tree structure.

**Note:** Deactivating a parent entity will automatically deactivate all child entities.

Select the higher-level entity in the structural chain. For example, select a Building as the parent for a Floor, or a Floor as the parent for a Room.

The order of parent workplace entity should be less than current workplace entity order.

</td></tr><tr><td>

Entity type

</td><td>

Entity type to which the workplace entity belongs.

</td></tr><tr><td>

Active

</td><td>

Option to activate the workplace entity. Select the checkbox so that the entity appears in Workplace Central.

</td></tr><tr><td>

Managed by group

</td><td>

Group that manages the workplace entity. Users of the selected group receive a notification when an allocation for the entity is going to expire.

</td></tr><tr><td>

Managed by

</td><td>

User that manages the workplace entity. The selected user receives a notification when an allocation for the entity is going to expire.

</td></tr></tbody>
</table>4.  Select **Submit** to save the record to establish the parent-child relationship for an entity.


## Result

The workplace entity is created and assigned to the selected parent and entity type.

## What to do next

For more information about how workplace entities and other allocations work, refer to [Allocation types and their impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/setting-an-allocation-and-its-impact.md).

To populate the Entity-mapping column for existing workplace entities, the application provides you with the following flows:

-   **Set hierarchy from scratch via subflow**: Run this flow to recalculate the entity-mapping columns for the complete hierarchy.
-   **Process entity updates via subflow**: This flow runs everyday to update the workplace entity-mapping columns only for those workplace entities where the 'update\_type' column is set.

**Parent Topic:**[Configure Workplace entities and entity types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-core/workplace-entity.md)

