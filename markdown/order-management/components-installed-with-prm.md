---
title: Components installed with PRM
description: Several types of components are installed with activation of the Partner Relationship Management \(sn\_prm\) plugin, including tables and user roles.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/components-installed-with-prm.html
release: brazil
topic_type: reference
last_updated: "2026-12-06"
reading_time_minutes: 1
keywords: [partner relationship management, roles, tables]
breadcrumb: [Partner Relationship Management, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Components installed with PRM

Several types of components are installed with activation of the Partner Relationship Management \(sn\_prm\) plugin, including tables and user roles.

## Roles installed

<table id="table_pdm_rxx_llc"><thead><tr><th>

Role title \[name\]

</th><th>

Description

</th><th>

Contains roles

</th></tr></thead><tbody><tr><td>

Enterprise Partner admin

\[sn\_prm.enterprise\_partner\_admin\]

</td><td>

Administers the partner enterprise. Creates and manages channel partners, partner programs, program relationships, segments, and criteria.

</td><td>

-   sn\_customerservice.csm\_workspace\_user
-   sn\_prm.channel\_partner\_writer
-   sn\_prm.partner\_program\_rel\_writer
-   sn\_prm.partner\_program\_writer
-   sn\_prm.program\_segment\_writer
-   sn\_prm\_dr.deal\_reg\_admin
-   sn\_req\_criteria.admin
-   sn\_seg.segment\_mgmt\_admin
-   sn\_service\_org.writer

</td></tr><tr><td>

Enterprise Partner Relationship Manager

\[sn\_prm.enterprise\_partner\_rel\_manager\]

</td><td>

Belongs to an enterprise and manages cases associated with the partner hierarchy.

</td><td>

-   sn\_bus\_loc.location\_relationship\_manager
-   sn\_customerservice.csm\_workspace\_user
-   sn\_prm.partner\_data\_viewer
-   sn\_prm\_dr.enterprise\_deal\_reg\_rel\_manager
-   sn\_prm\_sales.partner\_sales\_relationship\_mgr
-   sn\_req\_criteria.viewer

</td></tr><tr><td>

Enterprise Partner Agent

\[sn\_prm.enterprise\_partner\_agent\]

</td><td>

Belongs to an enterprise and fulfills partner cases.

</td><td>

-   sn\_customerservice\_agent
-   sn\_prm.partner\_data\_viewer
-   sn\_req\_criteria.viewer

</td></tr><tr><td>

Partner Manager

\[sn\_prm.external\_partner\_manager\]

</td><td>

Belongs to a partner entity and reports cases associated with the partner hierarchy on the portal.

</td><td>

-   sn\_customerservice.svc\_location\_manager\_contributor
-   sn\_prm.partner\_data\_viewer
-   sn\_prm\_dr.partner\_deal\_reg\_manager
-   sn\_prm\_sales.partner\_sales\_manager

</td></tr><tr><td>

Partner Associate

\[sn\_prm.external\_partner\_associate\]

</td><td>

Belongs to a partner entity and reports cases associated with the partner on the portal.

</td><td>

-   sn\_customerservice.service\_organization\_contributor
-   sn\_prm.partner\_data\_viewer

</td></tr><tr><td>

Channel Partner Writer

\[sn\_prm.channel\_partner\_writer\]

</td><td>

Edits the Channel Partner table.

</td><td>

sn\_prm.partner\_data\_viewer

</td></tr><tr><td>

Partner Program Writer

\[sn\_prm.partner\_program\_writer\]

</td><td>

Edits the Partner Program table.

</td><td>

-   sn\_prm.partner\_data\_viewer
-   sn\_req\_criteria.viewer

</td></tr><tr><td>

Partner Program Relationship Writer

\[sn\_prm.partner\_program\_rel\_writer\]

</td><td>

Edits the Partner Program Relationship table.

</td><td>

-   sn\_prm.partner\_data\_viewer
-   sn\_req\_criteria.viewer

</td></tr><tr><td>

Program Segment Writer

\[sn\_prm.program\_segment\_writer\]

</td><td>

Creates, reads, and edits program segment data.

</td><td>

-   sn\_prm.partner\_data\_viewer
-   sn\_req\_criteria.viewer

</td></tr><tr><td>

Partner Data Viewer

\[sn\_prm.partner\_data\_viewer\]

</td><td>

Reads the Channel Partner, Partner Program, and Partner Program Relationship tables.

</td><td>

sn\_seg.segment\_mgmt\_data\_viewer

</td></tr><tr><td>

Channel Partner Viewer

\[sn\_prm.channel\_partner\_viewer\]

</td><td>

Reads the Channel Partner table.

</td><td>

None

</td></tr><tr><td>

Experience

\[sn\_prm.partner\_ui\]

</td><td>

Provides granular access to organization staff to ensure a consistent experience across all user interfaces.

</td><td>

None

</td></tr></tbody>
</table>## Tables installed

<table id="table_tdm_rxx_llc"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Channel Partner

\[sn\_prm\_channel\_partner\]

</td><td>

Stores the partner organizations that the enterprise works with. Extends the External Organization table.

</td></tr><tr><td>

Partner Program

\[sn\_prm\_partner\_program\]

</td><td>

Stores the programs that partners can join.

</td></tr><tr><td>

Partner Program Relationship

\[sn\_prm\_partner\_program\_relationship\]

</td><td>

Stores each channel partner's membership in a partner program.

</td></tr><tr><td>

Program Criteria

\[sn\_prm\_program\_criteria\]

</td><td>

Maps a partner program to entity criteria.

</td></tr><tr><td>

Program Segment Criteria

\[sn\_prm\_program\_segment\_criteria\]

</td><td>

Stores the criteria that decide which partners belong to a program segment.

</td></tr><tr><td>

Program Segment Mapping

\[sn\_prm\_program\_segment\_mapping\]

</td><td>

Maps a partner program to a segment.

</td></tr></tbody>
</table>**Parent Topic:**[Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/partner-relationship-management-reference.md)

