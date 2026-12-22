---
title: Automated alert grouping
description: Automated alert grouping uses historical data to organize similar alerts so you can spot patterns, manage recurring problems, and reduce alert noise.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/event-management/c\_SACorrelatedAlertGroups.html
release: brazil
product: Event Management
classification: event-management
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 4
breadcrumb: [Alert grouping types and creation methods, Alert grouping, Configure, Event Management, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Automated alert grouping

Automated alert grouping uses historical data to organize similar alerts so you can spot patterns, manage recurring problems, and reduce alert noise.

Imagine you’re monitoring a city’s traffic system. You get a lot of alerts—like reports of accidents, traffic jams, and road closures. Automated alert grouping works like a smart assistant that organizes these alerts based on patterns, so you can see related issues together and respond to them. These automated alert groups are displayed in the Express List within the Service Operations Workspace.

## Enabling automated alert grouping

To enable machine learning-based automation for alert correlation, set the property **Enable ML based Automation correlation** \(**sa\_analytics.specific\_patterns\_enabled**\) to true.

If the Domain Support - Domain Extensions Installer is activated, alert aggregation patterns are created based on the domain level defined in the **sa\_analytics.agg.learner\_domain\_level** property. By default, this domain level is set to two, which corresponds to the second level in the domain hierarchy. For example, in a company, Level 1 might represent the company itself, while Level 2 could represent departments or teams within the company. Alerts are grouped based on this second level, like sorting them by department or team. For more details, see [Domain separation and Event Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/domain-separation-event-management.md).

## Automated alert grouping process

Automated alert grouping uses machine learning \(ML\) and historical data to identify patterns among alerts. It examines pattern identifiers—such as issue type, affected system, CI, or metric—that recur within a similar time period to determine whether alerts are related. The Alert Aggregation Learner uses algorithms to group alerts based on patterns. Specifically, it uses pattern-based algorithms and probabilistic methods to analyze incoming alerts and identify related ones.

Think of it like noticing that accidents often happen at a particular intersection at rush hour. The system groups similar alerts \(like recurring traffic jams at the same spot\) together based on certain identifiers \(like location or type of problem\). The system follows these key steps to group alerts effectively:

-   Analyze historical data: The system analyzes past alerts to detect patterns and relationships.
-   Apply machine learning: ML algorithms analyze historical alert data to identify patterns and relationships among alerts. It trains the system on past incidents to improve how it groups similar alerts over time.
-   Group similar alerts: Alerts with matching patterns are automatically grouped together.

Imagine you're managing a city's traffic system, and you receive multiple alerts:

-   8:00 a.m.: Accident on Main Street
-   8:05 a.m.: Traffic jam near Main Street
-   8:10 a.m.: Road closure on Main Street

Automated alert grouping works like a smart assistant by analyzing these alerts and recognizing a pattern. It groups them together because they all relate to Main Street, likely stemming from the same accident. This helps you see the bigger picture quickly and focus on resolving the root cause \(the accident\), rather than addressing each alert separately.

## Primary alert selection

When alerts are grouped, one alert is designated the primary alert, and the remaining alerts are secondary alerts. Event Management selects the oldest alert with the highest severity in the group as the primary alert. Severity takes precedence. If two alerts share the highest severity, the earlier alert is chosen.

Because the primary alert is re-evaluated as the group changes, it can change during the lifetime of a group. For example, a newly grouped alert that has a higher severity than the current primary alert becomes the primary alert.

The **Role in Group** field describes the role of an alert relative to its group. In some group configurations, every member alert displays the secondary role, and the group itself acts as the parent. This is expected behavior and does not indicate that primary alert selection failed. To confirm which alert is the primary alert, open the alert group record instead of the individual member alerts.

## Group closure and the parent-child lifecycle

The group alert is the parent of the alerts in the group. Its state depends on the state of the alerts in the group, including the primary alert.

-   Group closure: The group alert closes only after no active alerts remain in the group. While at least one alert in the group is still active, the group alert stays open. If the property **evt\_mgmt.close\_groups\_with\_only\_ok\_severity** is true, the group also closes when only alerts with OK severity remain. The default value is false.
-   Clear event: A clear event closes only the alert that it matches. It does not close the group alert while other alerts in the group are still active.
-   Related incident: Whether closing an alert also closes its related incident is controlled separately by the alert and incident closure properties, such as **evt\_mgmt.alert\_closes\_incident**. By default, closing an alert closes its related incident unless the incident is already resolved or closed. Closing a secondary alert affects only the incident that is related to that alert. The incident that is related to the group alert closes only when the group alert closes.
-   Alert reopens: A reopened alert is evaluated again for grouping. The group alert reopens when its primary alert reopens. Because the primary alert is also a member of the group, a reopened primary alert makes the group active again.

## Benefits

-   Find recurring issues: Quickly spot patterns \(like a server consistently overheating\).
-   Save time: Handle groups of related alerts instead of individual ones.
-   Improve response: Focus on fixing the root cause rather than dealing with scattered issues.

