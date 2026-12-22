---
title: Disable EmployeeWorks on Now Mobile
description: Turn off EmployeeWorks so it's hidden for all users in Now Mobile.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/employee-experience-foundation/disable-empworks-on-mob.html
release: australia
product: Employee Experience Foundation
classification: employee-experience-foundation
topic_type: task
last_updated: "2026-11-19"
reading_time_minutes: 1
keywords: [EmployeeWorks, Now Mobile]
breadcrumb: [Set up using Configuration console, Configure EmployeeWorks in Now Mobile, Mobile, EmployeeWorks Web App channels, EmployeeWorks, Employee Service Management]
---

# Disable EmployeeWorks on Now Mobile

Turn off EmployeeWorks so it's hidden for all users in Now Mobile®.

## Before you begin

Role required: mobile\_admin and mobile\_admin\_experience

## Procedure

1.  If you're using ServiceNow EmployeeWorks Web App Brazil Patch 02 and later, or Australia Patch 8 and later, do the following:

    1.  Navigate to **ServiceNow EmployeeWorks Web App**.

    2.  Select **Configure**.

    3.  Under Mobile Experience, select **Mobile setup**.

    4.  On the Mobile setup page, disable **Make EmployeeWorks available on mobile**.

    5.  Select **Mark as configured** to save the changes.

2.  If you're using ServiceNow EmployeeWorks Web App Brazil Patch 00 &amp; 01, Australia Patch 7 and previous, or Zurich Patch 13, do the following:

    1.  Navigate to **System Mobile** &gt; **Mobile Branding** &gt; **Mobile App Configs**.

    2.  Open the **EmployeeWorks** Mobile app config record.

    3.  In the **Required Roles** filed, remove all roles from the record.


## Result

EmployeeWorks is hidden from all users in Now Mobile®.

**Parent Topic:**[Set up mobile experience from ServiceNow EmployeeWorks Web App Configuration console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/employee-experience-foundation/configure-mobile-experience-of-employeeworks.md)

