---
title: Configure offline cache downloads
description: Configure the work-schedule source, server-side processing, and mobile app settings so that eligible users can receive offline cache updates before scheduled shifts.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/mobile/configure-offline-cache-downloads.html
release: brazil
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 3
breadcrumb: [Scheduled offline caching, Configure offline cache to devices, Offline mode setup options, Offline mode, Before implementation, Configuration detail, Configuring the Mobile Platform, Mobile Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Configure offline cache downloads

Configure the work-schedule source, server-side processing, and mobile app settings so that eligible users can receive offline cache updates before scheduled shifts.

## Before you begin

Role required: mobile\_admin, admin

Identify a table that stores users' work schedules, including a field that identifies the user and fields for shift start and end times.

## About this task

For users to receive offlince cache updates before schedules shifts the following steps are required, and are detailed in this topic:

1.  Prepare the work schedule table.
2.  Create an offline download schedule record.
3.  Enable scheduled offline downloads and review system properties.
4.  Confirm that the scheduled job is active and adjust the job's interval, if required.
5.  Enable background downloading in the mobile app.
6.  Test the configuration.

## Procedure

1.  Prepare the work-schedule table.

    1.  Use an existing schedule table, such as agent\_work\_schedule or cmn\_schedule\_span, or a custom table.
    2.  Confirm that the table includes a user field, a shift start time field, and a shift end time field.

        **Note:** The shift start time field must have the technical name `start`. The scheduled job uses this literal field name when querying upcoming shifts, even when a different field is selected in the **Start Field** configuration.

    3.  Populate the table with users' shift records. If needed, use a scheduler script to populate these records.
2.  Create an offline download schedule record.

    1.  In the application navigation filter, enter `sys_sg_offline_download_schedule.list` and select **Enter**.
    2.  Select **New**.
    3.  Complete the fields in the following table.

<table id="table_u3f_gvk_klc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Download schedule table

</td><td>

Table that stores the users' work-schedule records.

</td></tr><tr><td>

User field

</td><td>

Field that identifies the user associated with a schedule record.

</td></tr><tr><td>

Start field

</td><td>

Field that contains the shift start time.**Note:** The underlying field must be named `start`

</td></tr><tr><td>

End field

</td><td>

Field that contains the shift end time.

</td></tr><tr><td>

Default start time

</td><td>

Fallback start time when a schedule record doesn't have a start time value.

</td></tr><tr><td>

Default end time

</td><td>

Fallback end time when a schedule record doesn't have an end time value.

</td></tr><tr><td>

Required roles

</td><td>

Roles a user must have for the schedule configuration to apply.

</td></tr><tr><td>

Order

</td><td>

Priority when more than one record matches a user's roles. A lower order value takes precedence.

</td></tr><tr><td>

Client type

</td><td>

Mobile client that the record applies to. If left empty, the default client is Agent.

</td></tr></tbody>
</table>    4.  Select **Save**.

        **Note:** You can create multiple offline download schedule records for different roles, departments, or mobile client types. The scheduled job evaluates the configured records.

3.  Enable scheduled offline downloads and review system properties.

    1.  Navigate to sys\_properties.list.
    2.  Set **glide.sg.offline.scheduled\_download.enabled** to **true** to enable the feature across the instance.
    3.  Review the following related properties and adjust their values as needed.

        |System property|Purpose|Default|
        |---------------|-------|-------|
        |glide.sg.offline.scheduled\_download.enabled|Enables or disables the feature at the instance level.|false|
        |glide.sg.offline.scheduled\_download.cachesync\_offset|Number of minutes before a shift starts during which the scheduled job can identify that shift for cache generation.|60|
        |glide.sg.offline.scheduled\_download.reminder\_offset|Number of minutes before a shift starts when the app shows a download reminder if automatic downloading hasn't finished.|15|
        |glide.sg.offline\_payload.refresh\_frequency|Interval, in minutes, at which an offline payload is refreshed after it has been downloaded.|480|

4.  Confirm that the scheduled job is active and adjust job’s interval if needed.

    1.  Navigate to `sysauto_script.list`.
    2.  Locate the scheduled script execution named Scheduled Download of Offline Payload.
    3.  Confirm that Active is selected.The job runs periodically \(hourly by default\), checks the configured schedules for upcoming shifts within the cache synchronization offset, and queues payload-generation events. No change to its schedule is normally required.
5.  Enable background downloading in the mobile app.

    1.  Sign in to a ServiceNow mobile app.
    2.  Open **Settings** &gt; **Offline mode** and enable **Background Downloading**.
    3.  To receive download reminders, enable notifications under **Settings** &gt; **Preferences** &gt; **Notifications**.

        **Note:**

        -   The user's opt-in is stored as the sys\_user\_preference named glide.sg.offline.scheduled\_download.enabled, which defaults to false.
        -   This user preference is separate from the instance-wide system property with the same name.
        -   The user must be logged in to the mobile app when the scheduled job runs. Without an active session, the system can't deliver the payload to a specific device through silent push.
6.  Test the configuration.

    1.  Create or update a test user's shift record so that its start time falls within the next configured cachesync\_offset window.
    2.  Run a Scheduled download of offline payload by selecting **Execute Now**, or wait for the job's next scheduled run.
    3.  Open sysevent.list and check for a payload-generation event associated with the generate\_offline\_payload handler for the user.
    4.  On the test user's mobile device, navigate to **Settings** &gt; **Offline** and verify that the updated offline payload was received before the shift begins.

## Result

Eligible users who have enabled background downloading and are logged in to the mobile app receive their updated offline cache automatically before their scheduled shifts.

**Parent Topic:**[Scheduled offline caching](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/mobile/offline-caching-scheduled.md)

