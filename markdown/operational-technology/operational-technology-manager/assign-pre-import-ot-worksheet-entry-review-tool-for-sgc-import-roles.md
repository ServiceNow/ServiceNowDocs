---
title: Assign pre-import OT worksheet entry review roles
description: Assign roles to the users  or user groups so that you can manage the Service Graph Connector for Microsoft Excel staging table and ETL.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/operational-technology-manager/assign-pre-import-ot-worksheet-entry-review-tool-for-sgc-import-roles.html
release: brazil
product: Operational Technology Manager
classification: operational-technology-manager
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 2
keywords: [SGC Excel, SGC Excel rules]
breadcrumb: [Configuring the Service Graph Connector for Microsoft Excel, Service Graph Connector for Microsoft Excel, Use, Operational Technology Manager, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Assign pre-import OT worksheet entry review roles

Assign roles to the users  or user groups so that you can manage the Service Graph Connector for Microsoft Excel staging table and ETL.

## Before you begin

Role required: admin or user\_admin

## About this task

Users with the roles that are listed in the following table have access to Excel SGC import tasks, staging records, remediation tasks:

<table id="table_t1h_q5y_qtb"><thead><tr><th>

Role

</th><th>

Description

</th></tr></thead><tbody><tr><td>

OT Staging User \[ot\_staging\_user\]

</td><td>

Can create, edit, and view records in the staging table.

</td></tr><tr><td>

CMDB Inst Admin \[cmdb\_inst\_admin\]

</td><td>

Can view and edit ETL.

</td></tr><tr><td>

OT Excel Import User \[ot\_excel\_import\_user\]

</td><td>

Can create, edit, and view Import Tasks. This is the minimum role to perform Excel SGC imports via Import Tasks. This role contains ot\_staging\_user.It also contains Equipment Model Viewer All \[cmdb\_ot\_isa\_viewer\_all\], which enables you who runs the import to view all equipment model entities. This access is required to import the Equipment model entity path of OT devices. You need the \[cmdb\_ot\_isa\_viewer\_all\] role to assign devices to the correct site \(parent equipment model entity\) and also to map an OT device to correct Equipment model entity.

</td></tr><tr><td>

CMDB OT Editor \[cmdb\_ot\_editor\]

</td><td>

Can view and reassign Excel SGC Remediation Tasks. Needs additional ot\_staging\_user role to perform Remediation Tasks.

</td></tr><tr><td>

CMDB OT Admin \[cmdb\_ot\_admin\]

</td><td>

Can perform both Import and Remediation Tasks. This role contains both ot\_excel\_import\_user and cmdb\_ot\_editor.

</td></tr></tbody>
</table>**Warning:**

In some scenarios you may not be able to view equipment model entity. For example: during import, while creating a record, or while updating a site field.

If an equipment model entity can't be found, then it may be because an equipment model entity record with matching name might not exist. However, no error message appears.

Don't remove the cmdb\_ot\_isa\_viewer\_all role from the ot\_excel\_import\_user role. For more information about the equipment model roles, see [Components installed with Industrial Process Manager](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/components-installed-with-industrial-process-manager.md).

## Procedure

1.  Assign roles to users and groups by using the ServiceNow AI Platform user administration feature.

    |Task|User administration feature|
    |----|---------------------------|
    |**Assign a role to a user**|See [Assign a role to a user](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AssignARoleToAUser.md).|
    |**Assign a role to a group**|See [Assign a role to a group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AssignRoleToGroup.md).|


**Parent Topic:**[Configuring the Service Graph Connector for Microsoft Excel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/operational-technology-manager/configuring-service-graph-connector-for-excel.md)

