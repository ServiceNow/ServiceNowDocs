---
title: FSM: Work Order Management release notes
description: Version history for the ServiceNow FSM: Work Order Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-fsm-work-order-mgmt.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Field Service Management version history release notes, ServiceNow Store version history release notes]
---

# FSM: Work Order Management release notes

Version history for the ServiceNow® FSM: Work Order Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 3.1.6 - December 2026**
    -   Changed: Service Location records now respect the viewing user's access permissions.- Dynamic Scheduling components were reorganised to resolve installation errors.
    -   Fixed:
        -   Corrected territory, assignment group, state and scheduling behaviour on work order tasks.
        -   Travel duration and multi-day task calculations corrected, including for crew-assigned tasks.
        -   Resolved appointment booking and rescheduling failures from the portal.
        -   Corrected agent relocation and Dynamic Scheduling agent selection.
        -   Service Location no longer accepts invalid latitude and longitude values.
        -   Improved performance and stability of agent time-off re-assignment and schedule calculations.
        -   Added Arabic translations across work order, appointment and configuration screens.
-   **Version 2.1.8 - December 2026**

    Fixed: For the agent persona, Close Incomplete on  Work Order Task now works with Follow-up both on and off.

-   **Version 3.1.3 - November 2026**

    When Schedule Optimization is enabled, you can retrieve pre-shift and post-shift travel times for agents through the AgentScheduleAttributePlanUtilSNCAPI.

-   **Version 3.0.2 - October 2026**

    Maintenance release. Contains internal code updates with no impact to existing functionality or user-facing behavior.

-   **Version 2.1.6 - September 2026**

    Service teams often manage work requests, scheduling, parts, and cost tracking across disconnected tools which slows dispatch and makes job costing unreliable. Work Order Management gives dispatchers and technicians one native record for the full requirement: creating and managing work orders and tasks, tracking parts, labor, and costs, and applying templates for repeat work. Work moves from request to close without handoffs between separate systems.


**Parent Topic:**[ServiceNow Store - Field Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-fsm-highlight.md)

