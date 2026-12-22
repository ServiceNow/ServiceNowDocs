---
title: Components installed with Segment Management
description: Components are installed with activation of the Segment Management \(sn\_seg\) plugin, including tables and user roles.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/components-installed-with-segment-management.html
release: brazil
topic_type: reference
last_updated: "2026-12-06"
reading_time_minutes: 1
keywords: [segment management, roles, tables]
breadcrumb: [Partner Relationship Management, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Components installed with Segment Management

Components are installed with activation of the Segment Management \(sn\_seg\) plugin, including tables and user roles.

## Roles installed

<table id="table_hfq_vyx_llc"><thead><tr><th>

Role title \[name\]

</th><th>

Description

</th><th>

Contains roles

</th></tr></thead><tbody><tr><td>

Segment admin

\[sn\_seg.segment\_mgmt\_admin\]

</td><td>

Maintains and configures segment data. Sets up and manages segmentation logic for the enterprise.

</td><td>

sn\_seg.segment\_mgmt\_writer

</td></tr><tr><td>

Segment writer

\[sn\_seg.segment\_mgmt\_writer\]

</td><td>

Reads, writes, and edits segment data.

</td><td>

sn\_seg.segment\_mgmt\_data\_viewer

</td></tr><tr><td>

Segment data viewer

\[sn\_seg.segment\_mgmt\_data\_viewer\]

</td><td>

Reads segment data.

</td><td>

None

</td></tr></tbody>
</table>## Tables installed

<table id="table_lfq_vyx_llc"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Segment

\[sn\_seg\_segment\]

</td><td>

Stores the segments that map customers and partners to tiers, and the life cycle status of each segment.

</td></tr></tbody>
</table>**Parent Topic:**[Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/partner-relationship-management-reference.md)

