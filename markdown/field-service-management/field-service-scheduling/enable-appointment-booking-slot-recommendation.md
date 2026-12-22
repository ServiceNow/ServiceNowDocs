---
title: Enable appointment booking slot recommendation
description: Appointment booking slot recommendations help users quickly select the best available appointment times based on your configured scheduling rules.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/field-service-scheduling/enable-appointment-booking-slot-recommendation.html
release: brazil
product: Field Service Scheduling
classification: field-service-scheduling
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Appointment slot recommendation, Configure Appointment Booking, Configuring Appointment Booking, Additional scheduling configuration options, Setting up a Field Service scheduling method, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Enable appointment booking slot recommendation

Appointment booking slot recommendations help users quickly select the best available appointment times based on your configured scheduling rules.

## Before you begin

Role required: sn\_apptmnt\_booking.appointment\_booking\_admin

## Procedure

1.  Navigate to **All**, enter `sys_properties.list` and press **Enter**.

2.  Search for the property `sn_adv_apptmnt.show_recommended_slots`.

3.  Set the **Value** as follows:

    -   Enter true to **enable** slot recommendations.

    -   Enter false to **disable** slot recommendations.

4.  Select **Update**.


## Result

Appointment booking slot recommendation is enabled or disabled based on your selection, and you will see recommended appointment slots accordingly.

## What to do next

[Create or modify an appointment booking slot recommendation rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/field-service-scheduling/create-or-modify-an-appointment-booking-slot-recommendation-rule.md)

