---
title: Schedule Optimization release notes
description: Version history for the ServiceNow Schedule Optimization application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-fsm-schedule-optimization.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 7
breadcrumb: [ServiceNow Store - Field Service Management version history release notes, ServiceNow Store version history release notes]
---

# Schedule Optimization release notes

Version history for the ServiceNow® Schedule Optimization application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 30.0.5 - December 2026**
    -   Intraday optimization now starts on schedule. Previously, the system could skip a run if the previous run finished a few seconds before the configured interval ended.
    -   The system now uses your session time zone to check when the next intraday run is due.
    -   Intraday optimization now ignores stale intraday jobs left over from earlier runs.
    -   Intraday optimization now skips locked tasks \(tasks already committed to an agent\), including when \[insert official crew plugin name\] is active.
    -   The system now logs a scheduling conflict when an intraday job optimizes a task that is already being optimized. Previously, the system could read the job’s configuration incorrectly, miss the task, and log no conflict.
    -   Optimization now accounts for work schedule entries and personal events, such as appointments or time off, that overlap the optimization period.
    -   The optimizer now selects a crew’s starting location by a defined order of priority. Previously, it could miss the location and produce inaccurate travel estimates.
    -   Agents who belong to a crew are no longer dropped from optimization when the crew is available for only part of their shift. The optimizer now keeps their remaining availability.
    -   The optimizer now trims agent shifts that overlap crew shifts, so it does not count the same time twice.
    -   The system now clears the previously assigned crew before it assigns a new crew. Previously, the old and new assignments could mix.
    -   The system now sends task bundles to the optimizer with the combined skills of their tasks \(duplicates removed\) and their combined optimization value. Previously, bundles had no skills or value, so the optimizer could not match them to qualified agents or weigh their importance.
    -   Multi-day tasks, including locked tasks, now keep their task dependencies, such as one task finishing before another starts. Previously, an issue prevented these tasks from receiving their dependencies.
    -   The system now ignores skill records that have no skill defined when it collects agent and task skills.
    -   The real-time travel time configuration now applies to the correct day in all time zones. Previously, between UTC midnight and \[local\] midnight, the system could apply the configuration to the wrong day and drop it, so the optimizer used less accurate travel times.
    -   You can no longer add the same objective to a policy twice. Duplicate objectives could skew how the optimizer weighs its goals.
    -   Users with the Schedule Optimization Planner role can now see the Flow field and Processing window choices on Intraday configurations. Previously, these were blank for them.
    -   Users with the Schedule Optimization Planner role can now read Work Management tasks and view the FSM Scheduling Health dashboard widgets.
    -   The Schedule Optimization User role now includes read access to Territory Planning records. Users with this role no longer need a separate role for it.
    -   Task filters work with work configurations: When you select a work configuration, the task table now fills in correctly.
    -   The informational text and the “no run time found” message on the Schedule Optimization tab of the FSM Scheduling Health dashboard now meet Web Content Accessibility Guidelines \(WCAG\) color-contrast requirements. Previously, both were hard to read against their background.
-   **Version 29.1.12 - December 2026**
    -   Intraday optimization now runs on schedule when the previous run finishes earlier than the configured interval.
    -   Intraday optimization now ignores stale intraday jobs.
    -   Intraday optimization now skips locked tasks consistently, including when the crew plugin name is active.
    -   Optimization now accounts for personal schedule events that overlap the optimization window.
    -   The optimizer now resolves crew location correctly.
    -   Agents who belong to a crew are no longer dropped when the crew window covers only part of their shift.
    -   The system now clears the previously assigned crew before it reassigns a crew.
    -   Bundled tasks now send their combined skills \(without duplicates\) and their total optimization value to the optimizer.
    -   The real-time travel time configuration now applies correctly between UTC midnight and local midnight.
    -   Users with the Schedule Optimization Planner role can now see the Flow field and the Processing window reference on Intraday configurations. The role now includes the wm\_basic role.
    -   The informational text and the “no run time found” message on the Schedule Optimization tab of the FSM Scheduling Health dashboard now meet WCAG 1.4.3 Contrast \(Minimum\) requirements.
-   **Version 29.1.11 - November 2026**

    New: Embedded Break support for Australia customers. The assignment workflow has been updated to process embedded break attributes directly from solver responses, improving scheduling accuracy for tasks with breaks.

-   **Version 30.0.3 - October 2026**
    -   New:
        -   Support for overlapping territories in Prioritized optimization — tasks and agents from overlapping territories are now considered together during optimization runs
        -   Dynamically trigger Prioritized optimization based on configurable max-agent and event-count thresholds
        -   Time-bound availability of demand channels in a territory
        -   Optional skill level support in Schedule Optimization
        -   Schedule Optimization now respects skill validity periods
        -   Shift-level visibility in run results — Run Summary and Run Detail now include optimization horizon, shift, and resource columns; new Run Summary Shift table with related lists for Agent Schedules and Work Order Tasks
    -   Fixed:
        -   Scheduled intraday flow querying events from previous days, with a hard limit of 1000 events
        -   Locked tasks not sent when window end has passed
        -   Tasks with window end beyond the optimization horizon end not considered
        -   Re-using scope from an already active batch incorrectly activating a new batch
-   **Version 30.0.2 - September 2026**
    -   New:
        -   Support for overlapping territories in Prioritized optimization — tasks and agents from overlapping territories are now considered together during optimization runs
        -   Dynamically trigger Prioritized optimization based on configurable max-agent and event-count thresholds
        -   Time-bound availability of demand channels in a territory
        -   Optional skill level support in Schedule Optimization
        -   Schedule Optimization now respects skill validity periods
        -   Shift-level visibility in run results — Run Summary and Run Detail now include optimization horizon, shift, and resource columns; new Run Summary Shift table with related lists for Agent Schedules and Work Order Tasks
    -   Fixed:
        -   Scheduled intraday flow querying events from previous days, with a hard limit of 1000 events
        -   Locked tasks not sent when window end has passed
        -   Tasks with window end beyond the optimization horizon end not considered
        -   Re-using scope from an already active batch incorrectly activating a new batch
-   **Version 29.1.7 - September 2026**
    -   New:
        -   Overlapping territory support for prioritized optimization.
        -   Admin configuration to setup minimum event count for prioritized optimization.
        -   Enhanced Schedule Optimization admin page to manage all system properties.
        -   New Matching rules for Prioritized optimization
            -   retrieve tasks based on skills, retrieve technicians based on skills, retrieve tasks within radius and retrieve technicians within radius
    -   Changed: Prioritized optimization configuration pages are reclassified from MAINT to Admin accessible.
    -   Fixed:
        -   Prioritized intraday jobs getting stuck in queued state
        -   Intraday optimization incorrectly scheduling tasks for the next day
        -   Enhanced location validation to not allow 0,0 or invalid coordinates.
        -   Fixed a race condition in run summary processing where concurrent optimization events could create duplicate run\_summary.jsonattachments on the same run summary record.
-   **Version 29.0.22 - August 2026**
    -   Fixed:
        -   Made Security enhancements on Schedule Optimization store app compatible to Australia release
        -   No Actions needed from customer while upgrading to this version
-   **Version 29.1.6 - July 2026**
    -   Fixed:
        -   Conflict task status overwrite: Unchanged tasks display correct status in Run Detail.
        -   Intraday task optimization: Corrected horizon date consideration for next-day task assignment.
        -   Dynamic Qualifier matching: Resolved cache population, deduplication, and fallback logic.
-   **Version 29.1.4 - June 2026**
    -   New:
        -   Speed up scheduling results by configuring matching rules to define which tasks and technicians are affected when a prioritized event occurs, such as identifying all technicians with matching certifications when someone calls in sick. You can enable matching rules per qualifier, then set criteria such as radius, skills, or time thresholds.
        -   Security Directive Changes to enhance cross scope access implementation
    -   Changed: The Enable assignments only with preferred/secondary agents constraint has been renamed to Enable assignments based on technician assignment preference and updated to restrict task assignment exclusively to technicians marked as required on the work order task. If no required technician is available or eligible, the task is dropped from optimization and is logged in the run summary.
-   **Version 29.0.13 - March 2026**
    -   Schedule Optimization is an advanced scheduling engine that uses Operational Research and Machine Learning models to determine the best assignment for every job — balancing technician availability, travel time, skills, priority, and SLA requirements across your entire workforce simultaneously.
    -   Most scheduling tools optimize locally. Schedule Optimization works across the full picture — fitting more jobs into working hours, routing technicians efficiently, reducing overtime, and giving priority work the placement it needs to meet commit times. When conditions change mid-day, it adapts rather than leaving dispatchers to manually rebuild the schedule.
    -   The result is a schedule that does more with the same workforce: fewer miles driven, higher first-time fix rates, less overtime, and less time dispatchers spend solving problems the system should handle automatically.

**Parent Topic:**[ServiceNow Store - Field Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-fsm-highlight.md)

