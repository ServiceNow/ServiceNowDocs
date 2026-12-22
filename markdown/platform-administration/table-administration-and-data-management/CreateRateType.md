---
title: Create a rate type
description: You can create rate types using the Rate Types feature.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/table-administration-and-data-management/CreateRateType.html
release: brazil
product: Table Administration and Data Management
classification: table-administration-and-data-management
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Time Card management, Working with Task table, Table admin, Tables and data, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Create a rate type

You can create rate types using the Rate Types feature.

## Before you begin

Role required: timecard\_admin

## About this task

The rate type functionality is used to categorize different types of work. For example, Standard versus Overtime. It can also instruct down-stream, third-party product about the nature of the work performed.

For example:

-   A user works extra time during the day and must differentiate standard time from overtime.
-   A technician may be paid at a higher rate based on different types of work involved in the execution of a task.
-   An appliance repair task may be billed at one rate for the first hour and a different rate for the remaining hours.
-   A service call may last four hours during which specialized equipment is used for one hour. The company must capture the use of the specialized equipment for purposes ranging from additional billing to legal compliance or warranty tracking.

## Procedure

1.  Navigate to **All** &gt; **Time Sheets** &gt; **Administration** &gt; **Rate Types**.

2.  Click **New** and fill the form.

<table id="choicetable_vbp_jpj_l1b"><thead><tr><th align="left" id="d119322e111">

Field

</th><th align="left" id="d119322e114">

Description

</th></tr></thead><tbody><tr><td id="d119322e120">

**Name**

</td><td>

Provide a suitable name for the rate type.

</td></tr><tr><td id="d119322e129">

**Description**

</td><td>

\(Optional\) Summarize the purpose of the rate type.

</td></tr><tr><td id="d119322e138">

**Active**

</td><td>

Deselect the check box to mark the rate type as inactive.**Note:** Inactivating a rate type does not remove it from records where it exists. When time card processing encounters an inactive rate type on the time card, no matching labor rate card is found. In this case, the system rate is used for generating the expense line.

</td></tr></tbody>
</table>3.  Click **Submit**.


## Result

-   The rate type is displayed in the **Rate Types** list.
-   The rate type if active is also displayed in the **Rate Type** field in the Labor Rate Cards form, Time Worked form, Time Card form, and Time Sheet Portal.

**Parent Topic:**[Time Card Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/table-administration-and-data-management/time-card-management.md)

