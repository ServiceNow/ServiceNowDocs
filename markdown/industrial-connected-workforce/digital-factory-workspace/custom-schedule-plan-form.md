---
title: Custom schedule plan form
description: Use this reference to understand the fields available when configuring a custom schedule. This form is also used to configure a schedule for a work set sub-activity.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/industrial-connected-workforce/digital-factory-workspace/custom-schedule-plan-form.html
release: australia
product: Digital Factory Workspace
classification: digital-factory-workspace
topic_type: reference
last_updated: "2026-09-03"
reading_time_minutes: 1
breadcrumb: [Industrial Standards, Reference, Digital Factory Workspace, Industrial Connected Workforce]
category: translation-type:source
---

# Custom schedule plan form

Use this reference to understand the fields available when configuring a custom schedule.This form is also used to configure a schedule for a work set sub-activity.

<table id="table_rmv_hpz_khc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Schedule time zone notice

</td><td>

Schedule time zone, which is the time zone of the currently logged-in user.

 The system resolves the default time zone in the following order:

 1.  Time zone of the site defined on the functional location of the schedule plan or sub-activity, if available.
2.  Otherwise, time zone of the standard's location, if available.
3.  Otherwise, time zone of the current user, if available.
4.  Otherwise, you must specify a time zone.

</td></tr><tr><td>

Recurrence

</td><td>

How often the task runs. Options are:-   Daily
-   Weekly
-   Monthly

</td></tr><tr><td>

Start date

</td><td>

Date and time when the task begins. Format: yyyy-MM-dd HH:mm:ss.

 If shift-based scheduling is enabled, this field changes from a date-time field to a date-only field. Select only the date from which the schedule plan starts releasing tasks. The time is automatically calculated from the shift configuration.

</td></tr><tr><td>

End date

</td><td>

Date and time when the task ends. Format: yyyy-MM-dd HH:mm:ss.

 The time format is not displayed when shift-based scheduling is enabled. The end time frame is automatically calculated from the selected shifts and production day configuration.

</td></tr><tr><td>

Repeat until

</td><td>

Last date for recurrence. Format: yyyy-MM-dd.Not available when configuring a schedule for a work set sub-activity.

</td></tr><tr><td>

Every x Day\(s\)

</td><td>

Interval for recurrence. Enter a number to indicate how many days between task runs.

</td></tr><tr><td>

Every x Week\(s\)

</td><td>

Interval for recurrence. Enter a number to define how many weeks between runs.

</td></tr><tr><td>

Every x Month\(s\)

</td><td>

Interval for recurrence. Enter a number to define how many months between runs.

</td></tr><tr><td>

Repeat on

</td><td>

-   For weekly recurrence, select specific days of the week for the recurrence \(Mon–Sun check boxes\).
-   For monthly recurrence, select the recurrence within the month. Options are:
    -   Same day of the month
    -   Same day of the week
    -   Last day of the month
    -   First weekday of the month

</td></tr><tr><td>

Define shift\(s\) toggle

</td><td>

Option to enables shift selection. When active, tasks are scheduled for selected shifts only.

</td></tr><tr><td>

Available items

</td><td>

Shifts that are available.

</td></tr><tr><td>

Selected items

</td><td>

Shifts that you selected.

 For shift-based schedules you aren't required to manually enter start and end times.

</td></tr></tbody>
</table>**Parent Topic:**[Industrial Standards reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/industrial-connected-workforce/digital-factory-workspace/industrial-standards-reference.md)

