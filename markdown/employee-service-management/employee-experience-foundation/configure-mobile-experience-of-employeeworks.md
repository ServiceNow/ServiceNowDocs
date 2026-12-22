---
title: Set up mobile experience from ServiceNow EmployeeWorks Web App Configuration console
description: Turn on the mobile experience and configure who can use it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/employee-experience-foundation/configure-mobile-experience-of-employeeworks.html
release: australia
product: Employee Experience Foundation
classification: employee-experience-foundation
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Configure EmployeeWorks in Now Mobile, Mobile, EmployeeWorks Web App channels, EmployeeWorks, Employee Service Management]
---

# Set up mobile experience from ServiceNow EmployeeWorks Web App Configuration console

Turn on the mobile experience and configure who can use it.

## Before you begin

The following procedure applies if you're using ServiceNow EmployeeWorks Web App with one of these versions:

-   Brazil Patch 02 and later
-   Australia Patch 8 and later

If you're using previous versions, refer to [Set up mobile experience manually for ServiceNow EmployeeWorks Web App](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/employee-experience-foundation/set-up-mobile-experience-manually-for-servicenow-employeeworks.md).

Role required: mobile\_admin and mobile\_admin\_experience

## Procedure

1.  Enable the **sn\_ex\_emp\_hub\_mw.enable\_mobile\_experience** system property.

    This turns on the mobile experience for your instance.

    1.  In the navigation, type and search `sys_properties.list`.

    2.  From the list, select **sn\_ex\_emp\_hub\_mw.enable\_mobile\_experience**.

    3.  Enable the property.

2.  Configure mobile experience.

    1.  Navigate to **ServiceNow EmployeeWorks Web App** &gt; **Configure**.

    2.  Under Mobile Experience, select **Mobile setup**.

    3.  In the Mobile setup page, do the following:

        1.  Enable **Make EmployeeWorks available on mobile** to make it available to the users.
        2.  Specify who can use EmployeeWorks on Now Mobile® using the **Define roles below to limit access to specific groups** option.
        3.  Enable **Set EmployeeWorks as default mobile experience**.

            EmployeeWorks opens by default for users with access. Users can switch to the classic experience at any time using their mobile app settings.

        4.  Select **Enable experience switcher** if you want users to switch between EmployeeWorks and the classic experience.
        \[Omitted image "mobile-experience-empworks-setup.png"\] Alt text: EmployeeWorks Mobile setup

3.  Select **Mark as configured** to complete the configuration.


## Result

The mobile experience is available to users with access.

-   **[Disable EmployeeWorks on Now Mobile](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/employee-experience-foundation/disable-empworks-on-mob.md)**  
Turn off EmployeeWorks so it's hidden for all users in Now Mobile®.
-   **[Enable Experience switcher](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/employee-experience-foundation/enable-experience-switcher.md)**  
Add the Experience switcher so users can move between EmployeeWorks and any of their custom or classic experience in Now Mobile®.
-   **[Set EmployeeWorks as the default experience in Now Mobile](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/employee-experience-foundation/set-employeeworks-as-default-exp-mobile.md)**  
Set EmployeeWorks as the default experience so it opens when users launch Now Mobile®.

**Parent Topic:**[Mobile experience setup for ServiceNow EmployeeWorks Web App](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/employee-experience-foundation/mobile-experience-setup-for-servicenow-employeeworks.md)

**Related topics**  


[Set up mobile experience manually for ServiceNow EmployeeWorks Web App]()

