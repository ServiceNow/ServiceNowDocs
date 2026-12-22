---
title: Field Service Capacity and Reservations Management release notes
description: Version history for the ServiceNow Field Service Capacity and Reservations Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-fsm-field-service-capacity-reservations-mgmt.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 3
breadcrumb: [ServiceNow Store - Field Service Management version history release notes, ServiceNow Store version history release notes]
---

# Field Service Capacity and Reservations Management release notes

Version history for the ServiceNow® Field Service Capacity and Reservations Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 30.3.1 - December 2026**
    -   Changed:
        -   When a task covers more than one capacity bucket, Appointment Booking offers a time slot only if every bucket has enough remaining capacity and there is no gap between them. When the appointment is booked, capacity is deducted from each of those buckets.
        -   Appointments booked through capacity-based booking now hold capacity from the Draft state onward. You can change the states in which tasks hold capacity by overriding theFSMCapacityConstants script include.
        -   Daily capacity assignment overrides start and end on the day in the capacity assignment's time zone, including days when daylight saving time starts or ends.
    -   Fixed:
        -   Territory managers can create capacity assignments only for the territories they manage.
        -   When two capacity assignment overrides apply to the same day, availability, capacity demand metrics, and booking use the highest-ranked override.
        -   Users with capacity roles but without the wm\_read role can now view and update the capacity bucket fields on capacity assignment overrides.
        -   Rebuilding capacity demand metrics no longer incorrectly sets booked and assigned capacity to 0.
        -   Availability and capacity calculations now use the override defined for each capacity bucket.
        -   An issue where a reservation override used the capacity definition of another capacity assignment when a territory had more than one capacity assignment for the same dates. Capacity used by new tasks also didn't appear in the capacity demand metrics. Reservation overrides now use the capacity definition of their own capacity assignment, and new task capacity appears in the metrics as expected.
        -   The capacity check on the work order task form no longer counts capacity assignments that start after the task.
        -   The Travel outside of work hours setting is now applied when deciding whether travel time counts against capacity.
        -   Form annotations in the workspace are now translated.
    -   Removed:
        -   The sample client scriptmy\_client\_script.
        -   Business ruleLogStateChange.
-   **Version 30.2.1 - October 2026**
    -   Audit of Capacity and Reservation Management usage patternsYou can access detailed metrics on how capacity and reservation management is configured and used, including assignment targeting, territory and group distribution, demand channels, and reservation rule configurations.
    -   Territory list filtering by active capacity assignmentsCapacity planners can filter the territory list to show only territories with active capacity assignments within a selected date range, reducing clutter and improving operational focus.
    -   Performance evaluation for demand channel mapping in Dynamic SchedulingVerified that the system efficiently handles high-volume territory resource demand channel records during schedule optimization and assignment operations.
    -   MaintenanceContains internal code updates with no impact to existing functionality or user-facing behavior.
-   **Version 30.1.6 - June 2026**

    Fixed minor defects related to timezone and performance

-   **Version 30.0.3 - March 2026**
    -   Field Service Capacity and Reservations Management gives field service organizations a rules-based way to plan, reserve, and distribute work across internal technicians and contractor teams based on defined capacity — not manual judgment or whoever has an open slot.
    -   Organizations can reserve portions of available capacity for specific work types, such as high-priority or same-day tasks, and define capacity using multiple inputs: agent schedules, task counts, or hours. Assignment overrides allow planners to respond dynamically when operational priorities shift without dismantling the underlying structure.
    -   Organizations get visibility into how capacity is being consumed across the operation, so adjustments to coverage, contractor commitments, and service demand can be made before they become scheduling problems.

**Parent Topic:**[ServiceNow Store - Field Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-fsm-highlight.md)

