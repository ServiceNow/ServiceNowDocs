---
title: Field Service Advanced Capacity and Reservations Management release notes
description: Version history for the ServiceNow Field Service Advanced Capacity and Reservations Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-fsm-field-service-advanced-capacity-reservations-mgmt.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Field Service Management version history release notes, ServiceNow Store version history release notes]
---

# Field Service Advanced Capacity and Reservations Management release notes

Version history for the ServiceNow® Field Service Advanced Capacity and Reservations Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 30.4.3 - December 2026**
    -   Fixed:
        -   Territory resource managers can create, change or delete territory resource demand channel association records only for territories they manage.
        -   Creating capacity values and reservation overrides from the Capacity Console now requires the capacity write role.
        -   When a technician hasAll eligible demand channel records across separate time periods, the system no longer treats the gap days as technician support for every demand channel.
        -   Messages shown by client scripts are now translated.
-   **Version 30.3.2 - October 2026**
    -   New: Contains internal code updates with no impact to existing functionality or user-facing behavior.
    -   Fixed: Warning message for manual scheduling with recurrence in the territory demand channel table.- Corrected dates in the Capacity Console CSP view \(double timezone conversion\).- Performance improvement — recurrence objects now cached during batch range processing in demand channel mapping.
-   **Version 30.2.5 - June 2026**

    New: Supports territory-specific, recurrence-based demand channel association with technicians. It enables planners to assign technicians to demand channels with complex recurrence patterns \(specific weekdays, weeks, or month-days\) and define start or end dates.

-   **Version 30.0.3 - March 2026**
    -   Field Service Advanced Capacity and Reservations Management gives organizations with complex service demand granular control over how capacity is defined, reserved, and allocated across work types, demand channels, time periods, and both internal teams and external contractors.
    -   It provides access to Capacity Console, a dedicated workspace view that gives planners real-time visibility into allocated, used, and unused capacity alongside reservations, assigned tasks, and booked work. Planners can monitor consumption, identify gaps, and adjust before demand outpaces availability.
    -   Integrated with Dynamic Scheduling, it automates work assignment based on configured capacity rules and real-time availability so the schedule reflects actual capacity.

**Parent Topic:**[ServiceNow Store - Field Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-fsm-highlight.md)

