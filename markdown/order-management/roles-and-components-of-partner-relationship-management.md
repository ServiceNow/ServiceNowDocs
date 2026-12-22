---
title: Roles and components installed with Partner Relationship Management
description: The Partner Relationship Management application uses roles to manage access, identify users, and establish relationships between enterprises and channel partners.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/roles-and-components-of-partner-relationship-management.html
release: brazil
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 5
breadcrumb: [Partner Relationship Management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Roles and components installed with Partner Relationship Management

The Partner Relationship Management application uses roles to manage access, identify users, and establish relationships between enterprises and channel partners.

The PRM plugin \(sn\_prm\) installs the following components:

-   Roles: functional and granular roles that control access for enterprise and channel partner users.
-   Tables: the tables that store channel partners, partner programs, and partner program relationships.
-   System properties: properties that control the fields shown in partner activity lists and the Partner portal.

The plugins that install with PRM, such as Deal Registration and Sales Common for Channel Partners, add their own roles and tables.

The PRM application provides access and permissions to users part of both the enterprise and the channel partner ecosystem.

## Functional and granular roles

Functional roles help provide authorized related parties access to enterprise and channel partner members. A granular model helps to protect data by granting the required level of access to the relevant enterprise or channel partner entities. With this functionality, each role is associated with a set of privileges or responsibilities that determine users' access to certain information.

You can set granular policies that authorize individuals to do their jobs.

## Roles and descriptions

Functional roles are a set of granular roles to perform a function that requires access to multiple entities. The following table lists the functional roles for Partner Relationship Management.

<table id="table_xpn_vcw_1fc"><thead><tr><th>

Role

</th><th>

Description

</th><th>

Contains roles

</th></tr></thead><tbody><tr><td>

Enterprise Partner admin \(sn\_prm.enterprise\_partner\_admin\)

</td><td>

A user who is an admin for the partner enterprise.

</td><td>

-   sn\_service\_org.writer
-   sn\_prm.channel\_partner\_writer
-   sn\_prm.partner\_program\_writer
-   sn\_prm.partner\_program\_rel\_writer
-   sn\_customerservice.csm\_workspace\_user
-   sn\_seg.segment\_mgmt\_admin
-   sn\_prm.program\_segment\_writer
-   sn\_req\_criteria.admin
-   sn\_prm\_dr.deal\_reg\_admin

</td></tr><tr><td>

Enterprise Partner Relationship Manager \(sn\_prm.enterprise\_partner\_rel\_manager\)

</td><td>

Contributor who belongs to an enterprise and is responsible for managing cases associated with the partner hierarchy.

</td><td>

-   sn\_bus\_loc.location\_relationship\_manager
-   sn\_prm.partner\_data\_viewer
-   sn\_customerservice.csm\_workspace\_user
-   sn\_req\_criteria.viewer
-   sn\_prm\_dr.enterprise\_deal\_reg\_rel\_manager
-   sn\_prm\_sales.partner\_sales\_relationship\_mgr

</td></tr><tr><td>

Enterprise Partner Agent \(sn\_prm.enterprise\_partner\_agent\)

</td><td>

Fulfiller who belongs to an enterprise and is responsible for fulfilling partner cases.

</td><td>

-   sn\_customerservice\_agent
-   sn\_prm.partner\_data\_viewer
-   sn\_req\_criteria.viewer

</td></tr><tr><td>

Partner Manager \(sn\_prm.external\_partner\_manager\)

</td><td>

Contributor who belongs to a partner entity and is responsible for reporting cases associated with their partner hierarchy on the portal.

</td><td>

-   sn\_customerservice.svc\_location\_manager\_contributor
-   sn\_prm.partner\_data\_viewer
-   sn\_prm\_dr.partner\_deal\_reg\_manager
-   sn\_prm\_sales.partner\_sales\_manager

</td></tr><tr><td>

Partner Associate \(sn\_prm.external\_partner\_associate\)

</td><td>

Contributor who belongs to a partner entity and is responsible for reporting cases associated with their partners on the portal.

</td><td>

-   sn\_customerservice.service\_organization\_contributor
-   sn\_prm.partner\_data\_viewer

</td></tr></tbody>
</table>The following table lists the granular roles installed with Partner Relationship Management.

<table id="table_zfq_wdw_1fc"><thead><tr><th>

Role

</th><th>

Description

</th><th>

Inherited roles

</th></tr></thead><tbody><tr><td>

Channel partner writer \(sn\_prm.channel\_partner\_writer\)

</td><td>

This role provides granular edit access to the channel partner table.

</td><td>

Partner Data Viewer \(sn\_prm.partner\_data\_viewer\)

</td></tr><tr><td>

Partner Program Writer \(sn\_prm.partner\_program\_writer\)

</td><td>

This role provides granular edit access to the partner program table.

</td><td>

-   Partner Data Viewer \(sn\_prm.partner\_data\_viewer\)
-   Request Criteria Viewer \(sn\_req\_criteria.viewer\)

</td></tr><tr><td>

Partner Program Relationship Writer \(sn\_prm.partner\_program\_rel\_writer\)

</td><td>

This role provides granular edit access to the partner program relationship table.

</td><td>

-   Partner Data Viewer \(sn\_prm.partner\_data\_viewer\)
-   Request Criteria Viewer \(sn\_req\_criteria.viewer\)

</td></tr><tr><td>

Partner Data Viewer \(sn\_prm.partner\_data\_viewer\)

</td><td>

This role provides granular read access to the channel partner, partner program, and partner program relationship tables.

</td><td>

Segment Data Viewer \(sn\_seg.segment\_mgmt\_data\_viewer\)

</td></tr><tr><td>

Experience \(sn\_prm.partner\_ui\)

</td><td>

This role provides granular access to organization staff to provide a consistent experience across all user interfaces.**Note:** The Experience role must be manually inherited into other roles to view the Partner Relationship Management modules on ServiceNow platform, CRM Workspace, and the Partner portal.

</td><td>

N/A

</td></tr><tr><td>

Program Segment Writer \(sn\_prm.program\_segment\_writer\)

</td><td>

This role provides users with the create, read, and update access to the Program segment mapping \(sn\_prm\_program\_segment\_mapping\) table.

</td><td>

-   Partner Data Viewer \(sn\_prm.partner\_data\_viewer\)
-   Segment Data Viewer \(sn\_seg.segment\_mgmt\_data\_viewer\)
-   Request Criteria Viewer \(sn\_req\_criteria.viewer\)

</td></tr></tbody>
</table>## Tables

The following tables are added when you install Partner Relationship Management and its required plugins. For the fields in each table, see [Data model for Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/data-model-for-partner-relationship-management.md).

|Table|Name|Description|Installed with|
|-----|----|-----------|--------------|
|Channel Partner|sn\_prm\_channel\_partner|Stores the partner organizations that the enterprise works with. Extends the External Organization table.|Partner Relationship Management \(sn\_prm\)|
|Partner Program|sn\_prm\_partner\_program|Stores the programs that partners can join.|Partner Relationship Management \(sn\_prm\)|
|Partner Program Relationship|sn\_prm\_partner\_program\_relationship|Stores each channel partner's membership in a partner program.|Partner Relationship Management \(sn\_prm\)|
|Program Segment Mapping|sn\_prm\_program\_segment\_mapping|Maps a partner program to a segment.|Partner Relationship Management \(sn\_prm\)|
|Program Segment Criteria|sn\_prm\_program\_segment\_criteria|Stores the criteria that decide which partners belong to a program segment.|Partner Relationship Management \(sn\_prm\)|
|Program Criteria|sn\_prm\_program\_criteria|Maps a partner program to entity criteria.|Partner Relationship Management \(sn\_prm\)|
|Deal Registration|sn\_prm\_dr\_deal\_registration|Stores the deals that partners register.|Deal Registration \(sn\_prm\_dr\)|
|Deal Registration Line Item|sn\_prm\_dr\_deal\_registration\_line\_item|Stores the products on a registered deal.|Deal Registration \(sn\_prm\_dr\)|
|Deal Registration Type|sn\_prm\_dr\_deal\_registration\_type|Defines the types of deal that partners can register.|Deal Registration \(sn\_prm\_dr\)|
|Program Deal Reg Type Relationship|sn\_prm\_dr\_program\_deal\_registration\_type\_relationship|Links a partner program to the deal registration types that it allows.|Deal Registration \(sn\_prm\_dr\)|
|Deal Registration Task|sn\_prm\_dr\_deal\_registration\_task|Stores the tasks that enterprise teams complete when they review a deal. Extends the Task table.|Deal Registration \(sn\_prm\_dr\)|

## System properties

Navigate to **All** &gt; **Partner Relationship Management** &gt; **Properties**. The Enterprise Partner admin \(sn\_prm.enterprise\_partner\_admin\) has the read and write access to the following properties.

-   **glide.ui.sn\_prm\_partner\_program\_activity.fields**
-   **glide.service\_portal.resize\_text.partner.enable\_rem\_conversion**
-   **glide.ui.sn\_prm\_partner\_program\_relationship\_activity.fields**
-   **glide.ui.sn\_prm\_channel\_partner\_activity.fields**

-   **[Partner Relationship Management roles by persona](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/prm-roles-by-persona-reference.md)**  
Find the Partner Relationship Management \(PRM\) roles required for your job function and features that support your workflows.
-   **[Add responsibilities to PRM roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/add-responsibilities-to-prm-roles.md)**  
Add responsibilities to PRM roles to define relationships between partner entities and control access to partner records.

**Parent Topic:**[Configuring Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-prm.md)

**Related topics**  


[Install Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-partner-relationship-management.md)

[Data model for Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/data-model-for-partner-relationship-management.md)

