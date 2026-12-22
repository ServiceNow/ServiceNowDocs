---
title: Assign Operational Technology Manager roles
description: Assign roles to your users so that you can control their access to the features, capabilities, and data in the Operational Technology Manager application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/operational-technology-manager/assign-operational-technology-manager-roles.html
release: brazil
product: Operational Technology Manager
classification: operational-technology-manager
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [assign, OTM roles]
breadcrumb: [Configure, Operational Technology Manager, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Assign Operational Technology Manager roles

Assign roles to your users so that you can control their access to the features, capabilities, and data in the Operational Technology Manager application.

## Before you begin

Role required: admin

## About this task

Users with the roles that are listed in the following table can use the Operational Technology Manager application.

To configure site users, you can create and assign user criteria for equipment model entity site users. For more information, see [Manage equipment model site access for non-administrators](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/create-user-criteria-for-equipment-model-entity-site-users.md).

<table id="table_q55_vpq_4nb"><thead><tr><th>

Role

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Operational Technology Discovery Administrator \[ot\_discovery\_admin\]

</td><td>

Access to run the Discovery for Operational Technology process. Can't access the Configuration Management Database \(CMDB\) to view configuration items \(CIs\) and related Operational Technology \(OT\) entities created from discovered items. See [Create and run the OT Discovery schedule and the Discovery process](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/run-discovery-for-operational-technology.md).

</td></tr><tr><td>

Operational Technology Manager Viewer \[cmdb\_ot\_viewer\]

</td><td>

Read-only access to Operational Technology \(OT\) device records.

</td></tr><tr><td>

Operational Technology Manager Editor \[cmdb\_ot\_editor\]

</td><td>

Create, read, update, and delete access for [Operational Technology \(OT\) extension classes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/cmdb-ci-class-models-operation-technology.md).**Note:**

Users assigned the cmdb\_ot\_editor role can edit and delete only OT configuration items \(CIs\), but they can't edit IT CIs.

They can still edit and delete records in related tables, such as IP Address and Network Adapter, when those records belong to an OT CI.

</td></tr><tr><td>

Operational Technology Manager Admin \[cmdb\_ot\_admin\]

</td><td>

Create, read, update, and delete access for Operational Technology \(OT\) device records. Can also edit and manage specific configurations in the OT entity type. To learn more, see [Operational Technology \(OT\) extension classes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/cmdb-ci-class-models-operation-technology.md).**Note:**

Users assigned the cmdb\_ot\_admin role can edit and delete only OT configuration items \(CIs\), but they can't edit IT CIs.

They can still edit and delete records in related tables, such as IP Address and Network Adapter, when those records belong to an OT CI.

</td></tr></tbody>
</table>## Procedure

-   Assign roles to users and groups by using the ServiceNow AI Platform user administration feature.

    |Task|User administration feature|
    |----|---------------------------|
    |**Assign a role to a user**|See [Assign a role to a user](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AssignARoleToAUser.md).|
    |**Assign a role to a group**|See [Assign a role to a group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AssignRoleToGroup.md).|


**Parent Topic:**[Configuring the Operational Technology Manager](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/operational-technology-manager/configuring-operational-technology-manager.md)

