---
title: ISA-95 equipment model
description: The ISA-95 equipment model is an industry standard for organizing industrial facilities and production equipment into hierarchical levels.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/industrial-process-manager/isa-95-equipment-model.html
release: brazil
product: Industrial Process Manager
classification: industrial-process-manager
topic_type: concept
last_updated: "2026-12-02"
reading_time_minutes: 3
keywords: [ISA-95, ISA-95 template]
breadcrumb: [Explore the Industrial Process Manager, Industrial Process Manager, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# ISA-95 equipment model

The ISA-95 equipment model is an industry standard for organizing industrial facilities and production equipment into hierarchical levels.

## ISA-95 standard

The ISA-95 equipment model defines a four-level hierarchy for organizing industrial facilities and their production equipment. Apply it when you map equipment entities, manage multiple site operations, or control user access to site-specific data.

By applying an ISA-95 template, you can complete these tasks:

-   Map your equipment model entities and create a hierarchical structure.
-   Create multiple equipment models for multiple industrial sites.
-   Assign users to each site so you can manage their access to equipment model information for specific sites. For example, you can designate that users in Atlanta can access only the Atlanta site information but not the data for a site in Michigan. For more information, see [Manage equipment model site access for non-administrators](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/create-user-criteria-for-equipment-model-entity-site-users.md).

## Equipment model hierarchy

The ISA-95 equipment model consists of four hierarchical levels, starting at the site level. Each level represents a distinct organizational unit within your industrial facility.

|Level|Name|Description|
|-----|----|-----------|
|1|Site|A physical facility or plant.|
|2|Area|A sub facility or department within a site.|
|3|Work Center|A section within an area.|
|4|Work Unit|A specific unit or section within a work center.|

Equipment model entity records are stored in the equipment model entity \[cmdb\_ci\_ot\_isa\_entity\] table.

ISA-95 equipment model entity and class extensions

The ISA equipment model entity \[cmdb\_ci\_ot\_isa\_entity\] extends the OT CMDB service classes. The equipment model entity is a hierarchical table that has a parent field pointing back to its table. The root element in the tree is considered an ISA Site, and anything with a parent is a child equipment model entity.

In the equipment model entity class chain as shown in the following image, the equipment model entity is the child.

\[Omitted image "eme-hierarchy.png"\] Alt text: Class chain for equipment model entity

Business rules that are built on parent classes of cmdb\_ci\_ot\_isa\_entity apply to equipment model entities and could reclassify them.

## Work Center types

The Work Center level \(Level 3\) has the following type options, and each type serves a specific function within your manufacturing facility:

-   **Process Cell**

    An area within a manufacturing facility dedicated to a particular stage of production. It includes all necessary equipment such as PLCs \(programmable logic controllers\), sensors, and actuators to automate and monitor processes. Process cell data is collected for control, quality monitoring, and diagnostics.

    Example: A robotic welding cell in an automotive factory.

-   **Production unit**

    A group of process cells that perform related manufacturing operations. It coordinates process cell activities and manages material and data flow.

    Example: A car manufacturing plant production unit might include cells for welding, painting, assembling, and packaging.

-   **Production line**

    A sequence of process cells or production units that manufacture a product from start to finish. It provides overall control and monitoring, and coordinates activities across all cells and units. It also manages the entire process from raw materials to finished goods.

    Example: An automotive assembly line where parts are assembled into a complete vehicle.

-   **Storage zone**

    A designated area for storing raw materials, work-in-progress items, or finished goods. Inventory management systems maintain material flow and availability.

    Example: A warehouse for raw materials before production or finished goods awaiting shipment.


## Work Unit types

The Work Unit level \(Level 4\) has the following type options, and work units exist beneath work centers and represent the most granular level in the equipment model:

-   **Unit**

    A generic work unit designation for operational purposes.

-   **Work cell**

    A designated area where grouped machines and resources work together to complete a specific task or process efficiently.

-   **Storage unit**

    A designated space or structure for keeping specific equipment, materials, or products.

    Example: A car manufacturing plant uses storage units for car paint, electrical accessories, and raw steel.


The following graphic shows the standard ISA-95 default template delivered when you install the Industrial Process Manager.

\[Omitted image "ot-equip-model-entity-types-atlanta.png"\] Alt text: Equipment model template for Atlanta site

**Parent Topic:**[Explore Industrial Process Manager](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/exploring-manufacturing-process-mgr.md)

