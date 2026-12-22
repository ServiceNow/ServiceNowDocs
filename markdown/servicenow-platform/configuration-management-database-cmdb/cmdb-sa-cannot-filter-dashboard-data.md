---
title: Cannot filter dashboard data
description: Resolve the pa\_viewer role warning on an advisor dashboard so that you can use the dashboard filters.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/configuration-management-database-cmdb/cmdb-sa-cannot-filter-dashboard-data.html
release: brazil
product: Configuration Management Database \(CMDB\)
classification: configuration-management-database-cmdb
topic_type: topic
last_updated: "2026-11-10"
reading_time_minutes: 1
keywords: [pa\_viewer role warning, advisor dashboard filters, Reset filters, sn\_cmdb\_user filters]
breadcrumb: [Reference, CMDB success advisor, Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Cannot filter dashboard data

Resolve the pa\_viewer role warning on an advisor dashboard so that you can use the dashboard filters.

## Symptom

When you open the advisor dashboard for Hardware Asset Management \(HAM\), Data Foundations, or Software Asset Management \(SAM\), a warning message displays. The warning indicates that the pa\_viewer role is required to filter data.

## Cause

The user account doesn't have the pa\_viewer role. The dashboard filters, including **Reset filters**, require the pa\_viewer role.

The sn\_cmdb\_user role doesn't include the pa\_viewer role.

## Resolution

Role required: admin

## Procedure

-   Assign the pa\_viewer role to the user or to a group that includes the user.

    For the steps, see [Assign a role to a user](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AssignARoleToAUser.md) or [Assign a role to a group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AssignRoleToGroup.md).


**Parent Topic:**[CMDB success advisor reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/cmdb-sa-reference.md)

**Related topics**  


[Assign roles for CMDB success advisor users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/cmdb-sa-assign-roles.md)

