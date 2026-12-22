---
title: Specify the refresh duration for user presence in Service Operations Workspace
description: Define the duration after which the user presence should be refreshed for all collaboration channels in Service Operations Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/service-operations-workspace/specify-refresh-duration-user-presence.html
release: brazil
product: Service Operations Workspace
classification: service-operations-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configuring Service Operations Workspace for ITSM to improve your experience, Configuring Service Operations Workspace for ITSM, Service Operations Workspace for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Specify the refresh duration for user presence in Service Operations Workspace

Define the duration after which the user presence should be refreshed for all collaboration channels in Service Operations Workspace.

## Before you begin

Role required: admin

## About this task

The **sn\_sow\_collab.user\_presence\_refresh\_duration** property specifies the refresh duration of user presence for all collaboration channels in Service Operations Workspace. However, if the user presence refresh duration is also defined for an individual collaboration channel, then the maximum of these two values is considered for that channel.

For example, consider the following scenario where the user presence refresh duration is defined individually for Microsoft Teams and also for all collaboration channels in Service Operations Workspace.

-   The **sn\_tcm\_collab\_hook.teams.presence\_status\_cache\_invalidate\_duration** property value is set to 240 seconds. For information about defining the user presence refresh duration for Microsoft Teams, see [Configure cache duration for the user presence status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/configure-cache-duration.md).
-   The **sn\_sow\_collab.user\_presence\_refresh\_duration** property value is set to 180 seconds.

In this case, the value specified for the **sn\_tcm\_collab\_hook.teams.presence\_status\_cache\_invalidate\_duration** property is considered to refresh the user presence in Microsoft Teams.

## Procedure

1.  From the **All** menu, navigate to **sys\_properties.list**.

2.  Select the **sn\_sow\_collab.user\_presence\_refresh\_duration** property.

3.  In the **Value** field, specify the duration after which you want the user presence to refresh.

4.  Select **Update**.


**Parent Topic:**[Configuring Service Operations Workspace for ITSM to improve your experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/configuring-sow-to-improve-experience.md)

