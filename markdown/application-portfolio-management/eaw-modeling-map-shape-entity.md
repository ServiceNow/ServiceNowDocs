---
title: Map a shape to an entity
description: Map a shape to an entity so that the shape can represent records from the entity's table on Enterprise Modeling and Visualization diagrams.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-portfolio-management/eaw-modeling-map-shape-entity.html
release: australia
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 2
keywords: [entity configuration, shape library element, map shape]
breadcrumb: [Configure Enterprise Modeling and Visualization, Configure EA Workspace using the Setup page, Configure, Enterprise Architecture Workspace, Enterprise Architecture]
---

# Map a shape to an entity

Map a shape to an entity so that the shape can represent records from the entity's table on Enterprise Modeling and Visualization diagrams.

## Before you begin

An entity configuration must exist for the table that you want to map. For more information, see [Add or edit an entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/eaw-add-edit-entity.md).

Role required: sn\_apm.apm\_admin

## About this task

Mapping a shape to an entity links the shape to a table on your instance. When users add the shape to a diagram, they can connect it to an existing record in that table, and the shape then shows that record's details. A shape that isn't mapped can't be connected to a record and stays a visual element on the diagram. You can map any shape that doesn't have a default entity configuration.

## Procedure

1.  Navigate to **Workspaces** &gt; **Enterprise Architecture Workspace**.

2.  Open the Setup page by selecting the Setup icon \(\[Omitted image "eaw-icon-setup.png"\] Alt text: setup icon.\).

3.  Select the expand row icon \(\[Omitted image "ExpandIcon.png"\] Alt text: expand row icon.\) next to **Enterprise Modeling and Visualization**.

4.  Select **Shape Libraries**.

5.  Open the shape library that contains the shape.

    For example, open the Business Layer shape library, which contains the Business Event shape.

6.  Select the **Shape Library Elements** tab.

7.  Select the shape to add an entity configuration to.

    For example, select Business Event.

8.  On the **Details** tab, select the entity configuration in the **Entity configuration** field.

    The **Entity configuration** field shows the entity that the shape is mapped to. If the field is empty, the shape isn't mapped yet. You can add an entity configuration only to a shape that doesn't have one by default. If a shape has a custom entity configuration, you can change it in the **Entity configuration** field.

    For field information, see [Shape library element form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/eaw-modeling-shape-library-element-form.md).

9.  Select **Save**.


## Result

When you add the shape to a diagram, the shape displays the records related to the entity.

**Note:** Shapes that are already on a diagram keep the mapping that applied when they were added. To use the new mapping in an existing diagram, add the shape to the diagram again.

**Parent Topic:**[Configure Enterprise Modeling and Visualization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/eaw-setup-modeling.md)

**Related topics**  


[Entity mapping for shapes in the Enterprise Modeling and Visualization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/eaw-modeling-shape-entity-mapping.md)

[Add or edit an entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/eaw-add-edit-entity.md)

[View all entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/eaw-view-entity-config.md)

[Add a shape library element](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/eaw-modeling-add-shape-library-element.md)

[View all shape libraries](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/eaw-view-shape-libraries.md)

[Synchronize a shape to the database](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-portfolio-management/eaw-modeling-sync-shape.md)

