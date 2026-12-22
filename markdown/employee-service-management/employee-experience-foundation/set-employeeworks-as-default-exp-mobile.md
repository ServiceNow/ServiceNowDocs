---
title: Set EmployeeWorks as the default experience in Now Mobile
description: Set EmployeeWorks as the default experience so it opens when users launch Now Mobile.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/employee-experience-foundation/set-employeeworks-as-default-exp-mobile.html
release: australia
product: Employee Experience Foundation
classification: employee-experience-foundation
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 1
keywords: [EmployeeWorks, Now Mobile, default experience]
breadcrumb: [Set up using Configuration console, Configure EmployeeWorks in Now Mobile, Mobile, EmployeeWorks Web App channels, EmployeeWorks, Employee Service Management]
---

# Set EmployeeWorks as the default experience in Now Mobile

Set EmployeeWorks as the default experience so it opens when users launch Now Mobile®.

## Before you begin

Role required: mobile\_admin and mobile\_admin\_experience

## Procedure

1.  If you're using ServiceNow EmployeeWorks Web App Brazil Patch 02 and later, or Australia Patch 8 and later, do the following:

    1.  Navigate to **ServiceNow EmployeeWorks Web App**.

    2.  Select **Configure**.

    3.  Under Mobile Experience, select **Mobile setup**.

    4.  On the Mobile setup page, enable **Set EmployeeWorks as default mobile experience**.

    5.  Select **Mark as configured** to save the changes.

2.  If you're using ServiceNow EmployeeWorks Web App Brazil Patch 00 and 01, Australia Patch 7 and previous, or Zurich Patch 13, do the following:

    1.  Navigate to **System Mobile** &gt; **Mobile Branding** &gt; **Mobile App Configs**.

    2.  Open the **EmployeeWorks** Mobile config record.

    3.  In the **Order** field, enter a value as `0`.

        Setting the Order value to 0 or any value lower than other experiences, will set the EmployeeWorks as the default experience.

    4.  Select **Save**.


## Result

EmployeeWorks opens by default for users with access in Now Mobile®. Users can still switch to the classic experience from their mobile app settings.

**Parent Topic:**[Set up mobile experience from ServiceNow EmployeeWorks Web App Configuration console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/employee-experience-foundation/configure-mobile-experience-of-employeeworks.md)

