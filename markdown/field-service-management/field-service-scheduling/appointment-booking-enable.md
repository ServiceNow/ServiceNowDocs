---
title: Enable or disable appointment booking
description: Turn the Appointment Booking feature on or off for an application and its individual services.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/field-service-scheduling/appointment-booking-enable.html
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

# Enable or disable appointment booking

Turn the Appointment Booking feature on or off for an application and its individual services.

## Before you begin

Role required: sn\_apptmnt\_booking.appointment\_booking\_admin

[Activate Appointment Booking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/field-service-scheduling/activate-plugins-for-appointment-booking.md)

## Procedure

1.  Navigate to **All** &gt; **Appointment Booking** &gt; **Appointment Booking Configuration**.

2.  Select an application-level configuration.

    -   To enable the appointment booking feature for work orders, select **Field Service Order Configuration**
    -   To enable appointment booking for work order tasks, select **Field Service Task Configuration**
    **Note:** You can enable one or both configurations based on your requirement.

3.  Do either of the following

    -   Select the **Active** check box to enable appointment booking for the application.

    -   Clear the **Active** check box to disable appointment booking for the application.

4.  Enable or disable bookings for specific services in the **Appointment Booking Service Configuration** related list.

    1.  Select the name of a service.

    2.  Select the **Active** check box to enable booking, or clear it to disable booking for that service.

5.  Select **Update**.


## Result

Appointment booking is enabled or disabled based on your configuration settings.

## What to do next

[Create or modify an application configuration for Appointment Booking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/field-service-scheduling/appt-booking-create-app-config.md)

**Related topics**  


[Domain Separation and Appointment Booking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/field-service-scheduling/domain-separation-appt-booking.md)

