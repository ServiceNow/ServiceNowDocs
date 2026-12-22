---
title: Enable or disable seismic appointment booking calendar
description: Use the seismic appointment booking calendar across all user interfaces to ensure a consistent and seamless scheduling experience.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/field-service-scheduling/enable-or-disable-seismic-appointment-booking-calendar.html
release: brazil
product: Field Service Scheduling
classification: field-service-scheduling
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure Appointment Booking, Configuring Appointment Booking, Additional scheduling configuration options, Setting up a Field Service scheduling method, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Enable or disable seismic appointment booking calendar

Use the seismic appointment booking calendar across all user interfaces to ensure a consistent and seamless scheduling experience.

## Before you begin

Role required: sn\_apptmnt\_booking.appointment\_booking\_admin

## About this task

Seismic appointment booking calendar is enabled by default.

Enhance scheduling support for appointment slot recommendations, customized themes, and an improved user interface.

## Procedure

1.  Navigate to **All** and search for `sys_properties.list`.

2.  Search for the property `sn_apptmnt_booking.use_unified_appt_widget`.

3.  In the **Value** field:

    -   Enter true to **enable** the Seismic Appointment Booking calendar.

    -   Enter false to **disable** the Seismic Appointment Booking calendar.

4.  Select **Update**.


## Result

Users will experience appointment scheduling based on your configuration setting.

**Related topics**  


[Managing appointments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/appointment-booking/managing-appointments.md)

[Configure Appointment Booking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/field-service-scheduling/configure-appointment-booking.md)

