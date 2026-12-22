---
title: Add field security in HR
description: You can secure a field on a form so that specific HR users cannot view it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/hr-service-delivery/FieldSecurity.html
release: brazil
product: HR Service Delivery
classification: hr-service-delivery
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [HR Profile, Case and Knowledge Management, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Add field security in HR

You can secure a field on a form so that specific HR users cannot view it.

## Before you begin

Role required: sn\_hr\_core.admin, security\_admin

## About this task

Use **Access Control** \(ACL\) on a field to secure it.

**Note:** This example shows how to secure the **Ethnicity** field on an **HR Profile** form so users with the HR Manager \[hr\_manager\] role or below cannot view it.

## Procedure

1.  Navigate to **All** &gt; **HR Profile**.

2.  Elevate your role to add **security\_admin**.

    Select your login name and select **Elevate Roles**.\[Omitted image "ElevateRoles.png"\] Alt text: Select Elevate Roles from login name.

3.  Check **security\_admin**.

4.  Select **OK**.

5.  Select an HR profile record to edit.

    It can be any record.

6.  Right-click the **Ethnicity** field and select **Configure Security**.

    \[Omitted image "HRProfile.png"\] Alt text: Reveal the Configure Security field from the HR profile form.

7.  The **Security Mechanic** menu appears.

    Change the **Operation to secure** field to **read**. \[Omitted image "SecurityMechanic.png"\] Alt text: Operation Secure field on Security Mechanic menu.

8.  Move a role that you want to view the field to the **Selected** column.

    For example, move **sn\_hr\_core.admin**. By selecting **read** and adding **sn\_hr\_core.admin**, any role below this role, cannot read the field. For example, **sn\_hr\_core.manager** is below this role and cannot view this field after completing the steps.

9.  Click **OK**.

    Because HRSM is a scoped application, you have to ensure that you are in the scoped version within the form.

    -   Click the Settings \[Omitted image "Banner\_GearIcon.png"\] Alt text: Gear icon icon.
    -   Select **Developer** under **System Settings**.
    -   Change **Application** to **Human Resources: Core**.\[Omitted image "ChangeScope.png"\] Alt text: Change to scoped version of HR through System Settings.
    -   Close the window.

**Parent Topic:**[HR Profile](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/hr-service-delivery/c_HRProfileRecords.md)

**Related topics**  


[Access control list rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/access-control-rules.md)

