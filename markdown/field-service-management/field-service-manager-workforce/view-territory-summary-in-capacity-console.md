---
title: View territory and demand channel summary in the contextual side panel
description: The Capacity Console provides a comprehensive summary of territories and demand channels, enabling capacity planners and managers to make informed decisions about resource allocation and management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/field-service-management/field-service-manager-workforce/view-territory-summary-in-capacity-console.html
release: australia
product: Field Service Manager Workforce
classification: field-service-manager-workforce
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Using the Capacity Console, Capacity, Managing workforce, Use, Field Service Management]
---

# View territory and demand channel summary in the contextual side panel

The Capacity Console provides a comprehensive summary of territories and demand channels, enabling capacity planners and managers to make informed decisions about resource allocation and management.

## Before you begin

Role required: sn\_fsm\_adv\_cap.wm\_capacity\_planner, sn\_fsm\_capacity\_mg.wm\_capacity\_write, sn\_fsm\_capacity\_mg.wm\_capacity\_read

## About this task

When you select an event in the calendar or a specific data row, the Contextual Side Panel \(CSP\) automatically appears on the right side of the screen. This panel provides a dynamic, context-specific interface, displaying relevant information and actionable options tailored to the selected event or capacity data row. It streamlines workflows by offering quick access to key details and actions without requiring navigation to other screens.

## Procedure

1.  Navigate to **All** &gt; **CSM/FSM configurable workspace** &gt; **Capacity console**.

    Alternatively, navigate to **All** &gt; **Field Service** &gt; **Capacity Management** &gt; **Capacity Console**.

2.  View territory or demand channel summary.

<table id="choicetable_awp_znf_c2c"><thead><tr><th align="left" id="d64269e106">

To

</th><th align="left" id="d64269e109">

Do this

</th></tr></thead><tbody><tr><td id="d64269e115">

**View territory summary grouping by territory**

</td><td>

1.  Select **Territory** in the **Group by** filter.
2.  Locate the **Summary** row under the territory section.

**Note:** **Summary** row appears only when **Group By** is set to **Territory**.

3.  Select an event in the calendar to view the territory summary in the CSP.


</td></tr><tr><td id="d64269e155">

**View territory summary grouping by demand channel**

</td><td>

1.  Select **Demand Channel** in the **Group by** filter.
2.  Select an event under the demand channel associated with the selected territory.


</td></tr><tr><td id="d64269e179">

**View each demand channel details by territory**

</td><td>

1.  Select **Territory** in the **Group by** filter.
2.  Select an event under the demand channel associated with the selected territory.


</td></tr></tbody>
</table>
## Result

The contextual side panel opens to display summaries tailored to the selected context, providing key information and enabling actionable insights for users. Depending on the selection, the CSP may display:

-   Territory summary: Displays details about the selected territory, including the number of assigned agents, capacity assignment type, and available hours for the specified period. The details are based on the capacity definition type of the capacity assignment, helping capacity planners make informed decisions.
-   Demand channel summary: Displays an overview of demand channel details, including reservation and calculated capacity value for the selected period.

## What to do next

You can change the capacity value and reservation in the contextual side panel.

**Related topics**  


[Capacity and Reservations Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/capacity-management.md)

[Field Service Territory Planning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/territory-planning-fsm.md)

[Configuring Field Service Territory Planning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/workforce-optimization-for-field-service/configuring-territory-planning-fsm.md)

[Configuring Field Service Capacity and Reservations Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/workforce-optimization-for-field-service/configuring-capacity-management.md)

