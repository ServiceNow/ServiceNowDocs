---
title: Create appointment booking advanced configuration
description: Create advanced appointment schedules to offer customers specific time slots—like Morning, Afternoon, and Evening—for scheduling appointments. Advanced schedules let you customize availability to meet unique business needs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/field-service-management/field-service-scheduling/appintment-booking-day-level-config.html
release: australia
product: Field Service Scheduling
classification: field-service-scheduling
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 4
breadcrumb: [Configure Appointment Booking, Configuring Appointment Booking, Additional scheduling configuration options, Setting up a Field Service scheduling method, Configure, Field Service Management]
---

# Create appointment booking advanced configuration

Create advanced appointment schedules to offer customers specific time slots—like Morning, Afternoon, and Evening—for scheduling appointments. Advanced schedules let you customize availability to meet unique business needs.

## Before you begin

Role required: sn\_apptmnt\_booking.appointment\_booking\_admin

The **Advanced Configuration** option must be enabled in the service configuration, and a service configuration rule must exist. For more information, see [Create or modify service configuration for Appointment Booking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/field-service-scheduling/appt-booking-create-service-config.md) and [Create service configuration rules for a service configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/field-service-scheduling/create-appt-booking-service-config-rules.md).

## About this task

Each service can have multiple advanced configurations. Each configuration requires either a rule or a start date and an end date. If you specify dates, the configuration applies between those dates. Otherwise, it applies when the conditions in the rule are met.

**Note:**

Advanced configurations take precedence over the service configuration:

-   The Bookable days in an advanced configuration override the bookable days in the service configuration. Days that you don't select aren't available for booking while that configuration applies.
-   An advanced configuration that has a start date and an end date replaces all other configurations for its entire date range.

## Procedure

1.  Navigate to **All** &gt; **Appointment Booking** &gt; **Appointment Booking Configuration**.

2.  Select the desired configuration.

    -   To configure different appointment schedules for work orders, select **Field Service Order Configuration**
    -   To configure different appointment schedules for work order tasks, select **Field Service Task Configuration**
3.  In the Appointment Booking Service Configuration related list, click a service configuration to which you want to configure different appointment schedules.

4.  Select **Enable advanced configurations** check box if not already selected.

5.  In the Advanced Configurations related list, select **New**.

6.  On the form, fill in the fields.

7.  <table id="table_lws_gcg_fqb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Descriptive name of the configuration, such as Morning, Afternoon, or Evening.

</td></tr><tr><td>

Active

</td><td>

Option to activate the advanced schedule.

</td></tr><tr><td>

Start date

</td><td>

Start date of the appointment booking window.

</td></tr><tr><td>

End date

</td><td>

End date of the appointment booking window.**Note:** Specify both a start date and an end date if you don't select a rule for the advanced configuration.

</td></tr><tr><td>

Daily start time

</td><td>

The start of the work day and the earliest start time for an appointment window.

</td></tr><tr><td>

Daily end time

</td><td>

The end of the work day and the latest end time for an appointment window.

</td></tr><tr><td>

Bookable days

</td><td>

The days of the week for which appointments can be booked. The default is Monday through Friday.

</td></tr><tr><td>

Service configuration

</td><td>

The name of the service configuration for which you are scheduling configurations on an advanced level, for example, Point-of-Sale Installation.**Note:** The Point-of-Sale Installation is available only for the **Field Service Order Configuration**.

</td></tr><tr><td>

Rule

</td><td>

The name of the service configuration rule based on which you are scheduling appointments on an advanced level.The advanced configuration is applied when the conditions of the rule are met.

**Note:** You must specify a rule if you don't specify start or end dates.

</td></tr><tr><td>

Work duration

</td><td>

Estimated time needed to complete the tasks created by the record producer. Work duration for a task is set when the task is created and is used to determine the availability.

</td></tr><tr><td>

Travel Duration \(round trip\)

</td><td>

Average round-trip travel time for the assigned agent. Travel Duration is used to determine availability. The default time is 15 minutes.

</td></tr><tr><td>

Appointment window

</td><td>

Duration of each appointment slot. **Note:** Allow enough time for the work to be started and completed within this window.

</td></tr><tr><td>

Appointments per window

</td><td>

Number of appointments available per slot. Applicable primarily for manual task assignment method.

This number determines the available appointments that are displayed on the **Select Appointment** window. If the task assignment method is either auto-assignment or by dynamic scheduling, this setting does not apply unless you provide a location.

The configuration defaults to the number of appointments per window if the location is not provided.

</td></tr><tr><td>

Include daily break

</td><td>

Enable to schedule a consistent daily break period. Select the break start time and end time. You can define one break which applies to all the days.

</td></tr><tr><td>

Appointment booking preview

</td><td>

Provides a preview of the appointment windows and times based on the selected start and end times, break time, and appointment window.

</td></tr></tbody>
</table>8.  Select **Submit**.


## Result

The advanced appointment schedule is active. Customers can select specific time slots such as morning, afternoon, or evening appointments based on this configuration.

## What to do next

\(Optional\) [Enable or disable seismic appointment booking calendar](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/field-service-scheduling/enable-or-disable-seismic-appointment-booking-calendar.md)

[Customize Appointment Booking email and SMS notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/field-service-scheduling/appointment-booking-notifications.md)

**Related topics**  


[Managing appointments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/appointment-booking/managing-appointments.md)

