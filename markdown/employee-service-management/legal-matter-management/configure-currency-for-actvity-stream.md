---
title: Configure the currency symbol for activity stream
description: Configure currency to be displayed in the activity stream.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-matter-management/configure-currency-for-actvity-stream.html
release: australia
product: Legal Matter Management
classification: legal-matter-management
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Configure Legal Matter Management with outside counsel, Configure, Legal Matter Management, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Configure the currency symbol for activity stream

Configure currency to be displayed in the activity stream.

## Before you begin

Role required: sn\_lg\_ops.legal\_config

## About this task

By default, the activity stream displays currency and price fields converted into the user's session locale. Configure the system property `glide.sys.audit_currency_value` to view the currency and price fields as in the value field.

## Procedure

1.  In the filter navigator, enter `sys_properties.list`.

2.  In the **Name** column, search for the `glide.sys.audit_currency_value` property.

3.  Select the property.

4.  Update the **Value** field to `true`.

5.  Select **Update**.


**Parent Topic:**[Configure Legal Matter Management to engage with outside counsel using Legal Tracker](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-matter-management/configurations-for-legal-tracker-integration.md)

