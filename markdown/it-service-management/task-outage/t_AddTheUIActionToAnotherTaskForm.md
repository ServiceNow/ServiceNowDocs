---
title: Add the Create Outage UI action to another task form
description: Add the Create Outage UI action to other task forms so that users can create outages from those records. By default, the UI action is available on the incident, change request and problem forms.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/task-outage/t\_AddTheUIActionToAnotherTaskForm.html
release: brazil
product: Task Outage
classification: task-outage
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Task outages, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Add the Create Outage UI action to another task form

Add the **Create Outage** UI action to other task forms so that users can create outages from those records. By default, the UI action is available on the incident, change request and problem forms.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **UI Actions**.

2.  Select the **Create Outage** UI action for the Task \[task\] table.

    By default, the condition is:

    `current.getRecordClassName() == 'incident' || current.getRecordClassName() == 'problem'`

3.  Modify the **Condition** field as described in the following examples.

    |Goal|Condition|
    |----|---------|
    |**To add this UI action to the Ticket \[ticket\] table**|`current.getRecordClassName() == 'incident' || current.getRecordClassName() == 'problem' || current.getRecordClassName() == 'ticket'`|
    |**To use the UI action on only the Problem \[problem\] table**|`current.getRecordClassName() == 'problem'`|

4.  Select **Update**.


**Parent Topic:**[Task outages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/task-outage/task-outage.md)

