---
title: Create an Appointment Schedule Override
description: An appointment schedule override modifies default slot configurations for specific dates or scenarios, providing flexible appointment management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/field-service-scheduling/create-appt-sched-override.html
release: brazil
product: Field Service Scheduling
classification: field-service-scheduling
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure Advanced Appointment Booking, Configuring Appointment Booking, Additional scheduling configuration options, Setting up a Field Service scheduling method, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create an Appointment Schedule Override

An appointment schedule override modifies default slot configurations for specific dates or scenarios, providing flexible appointment management.

## Before you begin

Role required: sn\_apptmnt\_booking.appointment\_booking\_admin

Ensure that the Advanced Appointment Booking plugin is active. For more information, see [Activate Advanced Appointment Booking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/field-service-scheduling/activate-adv-appt-booking.md).

Ensure you have already created an **Appointment Window** and a **Service configuration mapping**. For more information, see [Create an Appointment window configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/field-service-scheduling/create-appt-window-config.md) and [Create an Appointment service configuration mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/field-service-scheduling/create-appt-svc-config-mapping.md).

## Procedure

1.  Navigate to **All** &gt; **Appointment Booking** &gt; **Appointment service mapping**.

2.  Select an existing Appointment service configuration mapping.

3.  Select the **Appointment Schedule Override**

4.  Select **New**.

5.  On the form, fill in the fields.

6.  |Field|Description|
|-----|-----------|
|Service configuration mapping|Name of the service configuration mapping, such as "POSI + SF" or "POSI".|
|Date|The appointment date that will be overridden.|
|Appointment slot|The appointment slot that will be overridden.|
|Number of appointments|The number of appointments that will be made available at the override date and slot.|

7.  Click **Submit**.


## Result

By adding an override, the specific slot and date will have available slots regardless of what was defined in the appointment schedule.

