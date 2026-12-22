---
title: Monitor alerts for an application services
description: To view information for application services only, navigate to the application services list. From this list, you can open service maps to view and manage alerts for the CIs in each service.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/event-management/t\_EMMonitorManualService.html
release: brazil
product: Event Management
classification: event-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Monitor service health, Use, Event Management, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Monitor alerts for an application services

To view information for application services only, navigate to the application services list. From this list, you can open service maps to view and manage alerts for the CIs in each service.

## Before you begin

Role required: evt\_mgmt\_admin, evt\_mgmt\_operator, or evt\_mgmt\_user

## Procedure

1.  Navigate to **All** &gt; **Event Management** &gt; **Services** &gt; **Application Services**.

    \[Omitted image "application-service-list.png"\] Alt text: Application service list

2.  In the row of the required application services, click **View Map**.

3.  Do one or more of the following.

<table id="choicetable_manualservices"><thead><tr><th align="left" id="d514348e114">

Option

</th><th align="left" id="d514348e117">

Action

</th></tr></thead><tbody><tr><td id="d514348e123">

**View alert details for a CI**

</td><td>

In the service map:1.  Click a CI tile.
2.  Below the map, click the **Alerts** tab and review the listed alerts.


</td></tr><tr><td id="d514348e144">

**View impact on the CI parent**

</td><td>

In the service map:1.  Click a CI tile.
2.  Below the service map, click the **Impact** tab and review the listed impact rules.
3.  Adjust the impact rules as necessary.


</td></tr><tr><td id="d514348e168">

**Change the map display, map layout, or map indicators**

</td><td>

In the service map header:1.  Click the menu icon.
2.  Configure the appropriate settings.


</td></tr><tr><td id="d514348e186">

**Navigate to another application services**

</td><td>

In the service map header:1.  Click the down arrow next to the service name or the folder icon for all services.
2.  Search for and select another application services \(\[Omitted image "EventManagementManualBSIcon.png"\] Alt text: Manual application service icon\).
 The icon color represents the highest impact or severity for active alerts on the application services.

-   **Critical**: Red \(highest severity\).
-   **Major**: Orange.
-   **Minor**: Yellow.
-   **Warning**: Blue \(lowest severity\).


</td></tr><tr><td id="d514348e236">

**View properties for a CI**

</td><td>

In the service map:1.  Click a CI tile.
2.  In the side pane, click the **Properties** tab and review information about the CI.
3.  If you want to view more detailed information, scroll to the end of the pane and click **Detailed Properties**.


</td></tr></tbody>
</table>
**Parent Topic:**[Monitor service health](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/t_EMViewDashboard.md)

