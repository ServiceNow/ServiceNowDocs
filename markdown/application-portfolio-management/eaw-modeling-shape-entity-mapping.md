---
title: Entity mapping for shapes in the Enterprise Modeling and Visualization
description: Shapes in the Enterprise Modeling and Visualization can be mapped to tables so that a shape on a diagram represents an actual record. An entity configuration defines each table that shapes can connect to, and each shape library element points to one entity configuration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/application-portfolio-management/eaw-modeling-shape-entity-mapping.html
release: zurich
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 3
keywords: [entity configuration, shape library element, backend table]
breadcrumb: [Exploring Enterprise Modeling and Visualization in the EA Workspace, Explore, Enterprise Architecture Workspace, Enterprise Architecture \(formerly Application Portfolio Management\)]
---

# Entity mapping for shapes in the Enterprise Modeling and Visualization

Shapes in the Enterprise Modeling and Visualization can be mapped to tables so that a shape on a diagram represents an actual record. An entity configuration defines each table that shapes can connect to, and each shape library element points to one entity configuration.

## Shape and entity mapping

A shape on a diagram in the Enterprise Modeling and Visualization can represent a record from a table, such as a business application or an AI function. To connect a shape to a table, the shape library element for that shape must reference an entity configuration.

In the Enterprise Modeling and Visualization, an entity configuration defines a table that shapes can connect to. It also specifies the field displayed as the shape label, such as the name, display name, or short description of the record. Only tables with an entity configuration are available for mapping.

## Why map shapes to tables

When you model an architecture, you place multiple shapes on a diagram to represent its parts. For example, a diagram of a payment process might include the business process and the business applications and services that support it. It can also include the information objects that store its data, the related capability, and activities in the flow, such as authentication and approval.

Mapping connects each of these shapes to the actual record that it represents. If a business application or an activity already exists on your instance, you can connect the shape on your diagram directly to that record.

## How mapping changes affect diagrams

The entity configuration of a shape library element applies to all users and all diagrams.

A shape that's already on a diagram keeps the entity configuration that applied when it was added. If you change the entity configuration of a shape library element, only shapes added after the change use the new configuration. This applies to both new and existing diagrams.

## Shapes mapped to tables by default

Some shapes are mapped to tables by default, including all CSDM shapes. For more information, see [ArchiMate shapes support in the Enterprise Modeling and Visualization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/application-portfolio-management/eaw-modeling-archimate.md) and [AWS shapes support in the Enterprise Modeling and Visualization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/application-portfolio-management/ea-modeling-aws.md).

## Considerations

-   You can map an entity configuration to any shape that's available in the Shapes panel.
-   You can only map shapes that don't have an entity configuration by default.
-   You can map general shapes to tables, but this usage isn't typical.
-   The shape updates automatically with the entity configuration. You can reload the diagram page if the entity configuration change is not visible on the shape.

**Parent Topic:**[Exploring Enterprise Modeling and Visualization in the EA Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/application-portfolio-management/eaw-modeling.md)

**Related topics**  


[Map a shape to an entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/application-portfolio-management/eaw-modeling-map-shape-entity.md)

[Add or edit an entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/application-portfolio-management/eaw-add-edit-entity.md)

[Synchronize a shape to the database](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/application-portfolio-management/eaw-modeling-sync-shape.md)

