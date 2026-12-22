---
title: Components installed with Task-Outage Relationship
description: Activating the Task-Outage Relationship plugin \(com.snc.task\_outage\) adds a role and a table for relating tasks to outages.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/task-outage/components-instld-with-task-outage.html
release: brazil
product: Task Outage
classification: task-outage
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Activate Task-Outage Relationship, Task outages, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Components installed with Task-Outage Relationship

Activating the Task-Outage Relationship plugin \(com.snc.task\_outage\) adds a role and a table for relating tasks to outages.

**Note:** The Application Files table lists the components that are installed with this application. For instructions on how to access this table, see [Find components installed with an application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/find-components.md).

## Roles installed

|Role title|Description|Contains roles|
|----------|-----------|--------------|
|sn\_task\_outage\_admin|Can configure all Task Outage features, including the mapping between the Task \[task\] table and the Outage \[cmdb\_ci\_outage\] table.|None|

## Table installed

<table id="table_fbz_45z_vdb"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Task Outage\[task\_outage\]

</td><td>

A many-to-many table that stores references to the Task \[task\] and Outage \[cmdb\_ci\_outage\] tables.

</td></tr></tbody>
</table>**Parent Topic:**[Activate Task-Outage Relationship](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/task-outage/activate-task-outage.md)

