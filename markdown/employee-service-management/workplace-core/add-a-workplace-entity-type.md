---
title: Add a workplace entity type
description: Create an entity type according to your organizational requirement. You can group your workplace entities under this entity type and perform various actions on all entities that belong to this type at a time.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-core/add-a-workplace-entity-type.html
release: brazil
product: Workplace Core
classification: workplace-core
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure Workplace entities and entity types, Manage, Workplace Core, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add a workplace entity type

Create an entity type according to your organizational requirement. You can group your workplace entities under this entity type and perform various actions on all entities that belong to this type at a time.

## Before you begin

Role required: Workplace manager

## Procedure

1.  Navigate to **All** &gt; **Workplace Core** &gt; **Administration** &gt; **Workplace Entity Types**.

2.  Select **New**.

3.  On the form, fill in the fields.

<table id="table_uhn_t14_tyb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the entity type. For example, Business Unit, Marketing Units, Projects and more.

</td></tr><tr><td>

Entity-mapping column

</td><td>

Workplace entity reference column from the Workplace Entity table where the denormalized workplace entity information is stored.This column links the entity type to a reference column on the Workplace Entity table \(sn\_wsd\_core\_workplace\_entity\).That column stores denormalized hierarchy data.

</td></tr><tr><td>

Order

</td><td>

Order of an entity type based on its level in the hierarchy. The lower the order, the higher the entity type is set in the hierarchical structure. The lowest ordered entity type is set in the highest level in the hierarchy. For example, if you set ABC with order 1000 and XYZ with order 600, XYZ appears at the top of the hierarchy. ABC is set to the lowest level.

</td></tr><tr><td>

Active

</td><td>

Option to activate the entity type.

</td></tr></tbody>
</table>4.  Select **Submit**.


## Result

The entity type is created.

## What to do next

[Add workplace entities to an entity type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-core/add-workplace-entities-to-an-entity-type.md)

**Parent Topic:**[Configure Workplace entities and entity types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-core/workplace-entity.md)

