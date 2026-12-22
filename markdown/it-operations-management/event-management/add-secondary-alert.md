---
title: Add secondary alert manually to an existing alert group
description: Add any relevant alert discovered during the review of an automated alert group as a secondary alert to improve the group's completeness and utility for incident troubleshooting.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/event-management/add-secondary-alert.html
release: brazil
product: Event Management
classification: event-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Manual alert grouping, Alert grouping types and creation methods, Alert grouping, Configure, Event Management, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Add secondary alert manually to an existing alert group

Add any relevant alert discovered during the review of an automated alert group as a secondary alert to improve the group's completeness and utility for incident troubleshooting.

## Before you begin

Role required: evt\_mgmt\_admin

## About this task

The alert you select to add to a new group may already be part of another group. Adding it to the new group will automatically remove it from its current group, changing its group association. Alternatively, you can update the alert’s parent to move it to a different group. By specifying a new parent, the alert is transferred to the new parent’s group and removed from the previous one. This can be accomplished by updating the **Parent** field on the alert form or by modifying the **Parent** column in the Alerts list.

**Note:** When you add an alert to a group, this action is logged as feedback for alert grouping as part of the process. Currently, the feedback option is available but does not trigger further actions after being logged. Future enhancements to this feature are being considered.

## Procedure

1.  Navigate to **All** &gt; **Event Management** &gt; **All Alerts**.

2.  Select the alert number to open the alert.

3.  In the **Parent** field, search for the alert you want to assign as the parent for the selected alert.

    \[Omitted image "em-parent-alert.png"\] Alt text: Window from which you can choose a primary alert to add the current alert as a secondary alert.

4.  Select the parent alert number.

5.  Select **Update**.


## Result

The alert is added as a secondary alert to the selected parent alert.

**Parent Topic:**[Manual alert grouping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/manual-alert-grouping.md)

