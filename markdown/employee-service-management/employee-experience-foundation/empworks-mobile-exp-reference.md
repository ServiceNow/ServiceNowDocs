---
title: Supporting information for Mobile experience
description: Review what to expect in EmployeeWorks in Now Mobile and troubleshoot common setup and access issues.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/employee-experience-foundation/empworks-mobile-exp-reference.html
release: australia
product: Employee Experience Foundation
classification: employee-experience-foundation
topic_type: reference
last_updated: "2026-11-18"
reading_time_minutes: 2
keywords: [EmployeeWorks, Now Mobile, mobile experience, experience switcher, mobile\_admin]
breadcrumb: [EmployeeWorks in Now Mobile - Reference, Mobile, EmployeeWorks Web App channels, EmployeeWorks, Employee Service Management]
---

# Supporting information for Mobile experience

Review what to expect in EmployeeWorks in Now Mobile® and troubleshoot common setup and access issues.

## Mobile experience - Important information

-   **Notifications**: Notifications are available in-app only. You can also use the Moveworks notifications functionality.

    -   Notification are marked as read when opened.
    -   Unread counts are displayed on the Notification bell in the app header.
    **Note:** Push notifications aren't supported.

-   **Offline use**: EmployeeWorks can be used only when the use is online. It can't be used when offline.
-   **Custom mobile experiences**: Custom mobile experiences that is built on Now Mobile® must be redesigned for EmployeeWorks. The custom experience will be available in the **Experience switcher**.
-   **Language**: To show a single Language option in the Account language settings, set **glide.sg.unify\_language\_settings** to true.

    **Note:** In Brazil Patch 02, Australia Patch 8 and later versions, the property is enabled by default. In earlier versions, you must set it manually. For more information, refer to [Configure the Language menu to be a single option](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/mobile/language-unification-config.md).


## Troubleshooting

**Important:** The Mobile experience must be configured based on their installed version.

**Manual path**: Applies to Brazil Patch 00 and 01, Australia Patch 7 and previous, and Zurich Patch 13.

**Configuration Console**: Applies to Brazil Patch 02 and later, and Australia Patch 8 and later.

<table id="table_troubleshooting_mobile_exp"><thead><tr><th>

Problem

</th><th>

Troubleshoot

</th></tr></thead><tbody><tr><td>

The experience switcher doesn't appear

</td><td>

Manual path: Confirm that the **glide.sg.enable\_experience\_switching.request** system property is available in the Global application scope and that the **Value** is set as **True**.Configuration Console: Confirm that the **Enable experience switcher** is enabled, and save the changes by selecting **Mark as configured**.

Users must log out and log in again on Now Mobile® to see the changes.

</td></tr><tr><td>

EmployeeWorks doesn't appear for a user

</td><td>

Manual path: Confirm that the Mobile App config record has at least one role assigned.Configuration Console: Confirm that **Make EmployeeWorks available on mobile** option is enabled.

For both paths, confirm that the user has one of the selected roles, and that Now Mobile® and the EmployeeWorks version meet the prerequisites.

</td></tr><tr><td>

The wrong experience opens by default

</td><td>

Manual path: Review the Order values of the EmployeeWorks Mobile App config record and other classic config records.Configuration Console: Confirm that the **Set EmployeeWorks as default mobile experience** option is enabled.

</td></tr><tr><td>

Navigation or settings render incorrectly

</td><td>

Manual path: On the EmployeeWorks Mobile App config record, check the **EmployeeWorks Navigation** and **EmployeeWorks Settings** AI UX configuration records for customizations.

</td></tr><tr><td>

Setup options are missing or can't be saved

</td><td>

Manual path: Confirm that the admin has both the mobile\_admin and mobile\_admin\_experience role.Configuration Console: Confirm that the admin user has both the mobile\_admin and mobile\_admin\_experience roles, and that **sn\_ex\_emp\_hub\_mw.enable\_mobile\_experience** systerm property is set to **True**.

</td></tr></tbody>
</table>**Parent Topic:**[EmployeeWorks in Now Mobile - Reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/employee-experience-foundation/mobile-exp-reference.md)

**Related topics**  


[Components of mobile experience]()

[Properties installed with the mobile experience]()

