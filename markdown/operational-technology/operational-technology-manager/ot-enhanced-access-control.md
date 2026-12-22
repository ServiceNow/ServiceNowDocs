---
title: Enhanced Access Control for Operational Technology
description: Operational Technology \(OT\) Enhanced Access Control provides data filters, deny unless ACLs \(access control lists\), and ACL query rules to control access to your data. Granular access control extends these protections to individual ISA 95 hierarchy nodes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/operational-technology-manager/ot-enhanced-access-control.html
release: brazil
product: Operational Technology Manager
classification: operational-technology-manager
topic_type: concept
last_updated: "2026-11-18"
reading_time_minutes: 3
keywords: [enhanced access control, enhanced RBAC, OT device access, OT site-based access]
breadcrumb: [Explore, Operational Technology Manager, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Enhanced Access Control for Operational Technology

Operational Technology \(OT\) Enhanced Access Control provides data filters, deny unless ACLs \(access control lists\), and ACL query rules to control access to your data. Granular access control extends these protections to individual ISA 95 hierarchy nodes.

## Enhanced Access Control

Enhanced Access Control provides the following components for access control configurations for your data to help avoid misconfiguration and security issues.

-   **Data filters**

    Controls access at the query level.

-   **Deny unless ACLs**

    Denies access to data unless the specific conditions are met.

-   **ACL Query Rules**

    Exact query and range query ACL operations to control query privileges.


## Enhanced Access Control for OT

Deny unless ACLs help enforce IT and OT separation and site-based access.

**Note:** Enhanced Access Control is only enforced at the OT CI level and is currently not applicable to the Operational Technology Service Management applications, including Operational Technology Incident Management and Operational Technology Change Management.

**IT and OT separation**

Non-OT users can't view OT devices in Configuration Management Database \(CMDB\) tables. If a device is classified as an OT CI, only users assigned the cmdb\_ot\_viewer role, or the cmdb\_ot\_editor role can access it. The following table describes each role.

<table id="table_lgz_3w2_fgc"><thead><tr><th>

Role

</th><th>

Description

</th></tr></thead><tbody><tr><td>

OT Viewer \(cmdb\_ot\_viewer\)

</td><td>

Read-only access to OT device records.

</td></tr><tr><td>

OT Editor \(cmdb\_ot\_editor\)

</td><td>

Create, read, update, and delete access for [Operational Technology \(OT\) extension classes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/cmdb-ci-class-models-operation-technology.md).**Note:** Users assigned the cmdb\_ot\_editor role can edit and delete only OT configuration items \(CIs\) and can't edit IT CIs.

</td></tr></tbody>
</table>There are also restrictions on OT users who can edit or delete IT configuration items \(CIs\). Users assigned the cmdb\_ot\_editor role, or the cmdb\_ot\_admin role can't edit or delete IT CIs in the following related lists:

-   IP Address
-   Network Adapter
-   Storage Device
-   File System
-   Memory Module
-   Patch
-   Package
-   Managed Network

This restriction is part of CMDB CI Class Models and applies whether or not Enhanced Access Control is installed.

**Site-based access**

Site-based access specifies which users can view, edit, and delete OT devices for a designated site. You can assign site-based access to users by using Can Read or Can Edit user criteria. For more information about assigning Can Read access, see [Assign user criteria for Can Read access to a site](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/assign-user-criteria-for-can-read-access.md). For more information about assigning Can Edit access, see [Assign user criteria for Can Edit access to a site](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/assign-user-criteria-for-can-edit-access.md).

The following table describes the site-based access for users assigned the cmdb\_ot\_viewer role or the cmdb\_ot\_editor role.

<table id="table_td2_jy2_fgc"><thead><tr><th>

Role

</th><th>

Site-based permission

</th></tr></thead><tbody><tr><td>

cmdb\_ot\_viewer

</td><td>

With Can Read access, users assigned the cmdb\_ot\_viewer role can only view OT devices for a designated site.For example, if a user is assigned the cmdb\_ot\_viewer role and has Can Read access to the Atlanta site, that user can only view the site's OT devices and can't edit or delete the OT devices associated with Atlanta.

</td></tr><tr><td>

cmdb\_ot\_editor

</td><td>

To edit OT devices, users with the cmdb\_ot\_editor role must have Can Edit access for the site, or sites they belong to.For example, if a user is assigned the cmdb\_ot\_editor role but only has Can Read access to the Atlanta site, that user can only view the devices associated with Atlanta. If a user is assigned the cmdb\_ot\_editor role and has Can Edit access to the San Diego site, that user can edit or delete the devices associated with San Diego.

</td></tr></tbody>
</table>## Enhanced Access Control for OT CMDB CI related record tables

Non-OT users can't view OT devices in the following OT CMDB CI related record tables:

-   IP Address \[cmdb\_ci\_ip\_address\]
-   Network Adapter \[cmdb\_ci\_network\_adapter\]
-   Serial Number \[cmdb\_serial\_number\]

If a related record is an OT device, only users assigned the cmdb\_ot\_viewer role or the cmdb\_ot\_editor role can view or edit the OT device respectively.

Related records also adhere to site-based access restrictions. With Can Read access, users assigned the cmdb\_ot\_viewer role can only view the OT-related CMDB CI records for a designated site. Users with the cmdb\_ot\_editor role must be assigned Can Edit access for a site to edit or delete the OT-related CMDB CI records of the designated site.



**Parent Topic:**[Exploring the Operational Technology Manager](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/operational-technology-manager/exploring-operational-technology-manager.md)

