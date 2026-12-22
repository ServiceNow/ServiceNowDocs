---
title: Add Delegated Developer to HR Administrator
description: For an HR Administrator \[sn\_hr\_core.admin\] to perform some platform duties, the delegated developer role must be added.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/hr-service-delivery/t\_HRAdminRoles.html
release: brazil
product: HR Service Delivery
classification: hr-service-delivery
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Manage HR roles, HR Administration, Configure, Case and Knowledge Management, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Add Delegated Developer to HR Administrator

For an HR Administrator \[sn\_hr\_core.admin\] to perform some platform duties, the delegated developer role must be added.

## Before you begin

Role required: sn\_hr\_core.admin

-   **HR Administrator with Delegated Developer role**

    The HR Administrator role with the delegated developer role can:

    -   Add and update script includes.
    -   Add and update ACLs.
    -   Configure forms.
    -   Configure related lists.
    -   Configure and create COEs. For more information, see [HR Centers of Excellence data model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/hr-service-delivery/hr-centers-of-excellence-coes.md).

        **Note:** The Lifecycle Event Administrator \(sn\_hr\_le.admin\) role with the Delegated Developer \(delegated\_developer\) role can also configure and create new COEs.


To add the delegated developer role to a user:

## Procedure

1.  Log in as admin.

2.  From the Filter navigator, enter **sys\_store\_app.list**.

    The **Store Application** list appears.

3.  Click **Human Resources: Core**.

4.  Under **Related Links**, click **Manage Developers**.

5.  Ensure **Developers** is highlighted.

6.  Enter the name of HR Administrator.

7.  Click all items \(green bar moves to the left\) to grant permission.

8.  Click **Save**.

9.  Log out and log back in to ensure that the changes take effect.


**Parent Topic:**[Manage HR roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/hr-service-delivery/c_ManageRoles.md)

