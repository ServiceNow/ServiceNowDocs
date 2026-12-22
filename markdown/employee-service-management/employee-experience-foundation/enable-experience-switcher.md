---
title: Enable Experience switcher
description: Add the Experience switcher so users can move between EmployeeWorks and any of their custom or classic experience in Now Mobile.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/employee-experience-foundation/enable-experience-switcher.html
release: australia
product: Employee Experience Foundation
classification: employee-experience-foundation
topic_type: task
last_updated: "2026-11-23"
reading_time_minutes: 1
keywords: [Experience switcher, EmployeeWorks, Now Mobile]
breadcrumb: [Set up using Configuration console, Configure EmployeeWorks in Now Mobile, Mobile, EmployeeWorks Web App channels, EmployeeWorks, Employee Service Management]
---

# Enable Experience switcher

Add the Experience switcher so users can move between EmployeeWorks and any of their custom or classic experience in Now Mobile®.

## Before you begin

Role required: mobile\_admin and mobile\_admin\_experience

## Procedure

1.  If you're using ServiceNow EmployeeWorks Web App Brazil Patch 02 and later, or Australia Patch 8 and later, do the following:

    1.  Navigate to **ServiceNow EmployeeWorks Web App**.

    2.  Select **Configure**.

    3.  Under Mobile Experience, select **Mobile setup**.

    4.  On the Mobile setup page, enable **Enable experience switcher**.

    5.  Select **Mark as configured** to save the changes.

2.  If you're using ServiceNow EmployeeWorks Web App Brazil Patch 00 &amp; 01, Australia Patch 7 and previous, or Zurich Patch 13, do the following:

    1.  In the navigation, type and search `sys_sg_properties.list`.

    2.  Select **New**, and set the Application scope to **Global**.

    3.  Enter the following details:

        -   **Name**: **glide.sg.enable\_experience\_switching.request**
        -   **Description**: Enable Experience Switcher on Mobile App type Request.
        -   **Type**: `string`
        -   **Value**: `true`
    4.  Select **Save**.


## Result

Users can switch between EmployeeWorks and their custom or classic experience in Now Mobile®. Users must log out and log in again to see the Experience switcher in their **Settings**.

**Parent Topic:**[Set up mobile experience from ServiceNow EmployeeWorks Web App Configuration console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/employee-experience-foundation/configure-mobile-experience-of-employeeworks.md)

