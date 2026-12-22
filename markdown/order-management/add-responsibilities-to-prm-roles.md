---
title: Add responsibilities to PRM roles
description: Add responsibilities to PRM roles to define relationships between partner entities and control access to partner records.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/add-responsibilities-to-prm-roles.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 2
breadcrumb: [Roles and components installed with PRM, Partner Relationship Management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add responsibilities to PRM roles

Add responsibilities to PRM roles to define relationships between partner entities and control access to partner records.

## Before you begin

-   The Business Location \(sn\_bus\_loc\) application must be installed. The default responsibilities are installed with it.

The **Register Partner Staff** option appears only to an Enterprise Partner admin or to a member of an active channel partner.

Role required: sn\_prm.enterprise\_partner\_admin, sn\_prm.enterprise\_partner\_rel\_manager, or sn\_prm.external\_partner\_manager

## About this task

Related party configurations define the title of a relationship between an entity and an organization or a user. These configurations also enable linking related party types with responsibility definitions to grant access as needed.

|Type|Default responsibility|
|----|----------------------|
|Enterprise Partner Relationship Manager \[sn\_prm.enterprise\_partner\_rel\_manager\]|Location Relationship Manager \[sn\_bus\_loc.location\_relationship\_manager\]|
|Partner Associate \[sn\_prm.external\_partner\_associate\]|Location Contributor \[sn\_customerservice.service\_organization\_contributor\]|
|Partner Manager \[sn\_prm.external\_partner\_manager\]|Location Manager Contributor \[sn\_customerservice.svc\_location\_manager\_contributor\]|

**Note:** The default responsibilities are automatically installed with the Business Location plugin \( sn\_bus\_loc\).

## Procedure

1.  Navigate to **All** &gt; **Partner Relationship Management** &gt; **Channel Partners**.

2.  Open a channel partner record.

<table id="choicetable_y1y_n4r_dfc"><thead><tr><th align="left" id="d58950e156">

Task

</th><th align="left" id="d58950e159">

Description

</th></tr></thead><tbody><tr><td id="d58950e165">

**Register an external staff member**

</td><td>

1.  On the channel partner record, select **Register Partner Staff**.

The Register member form opens.

2.  In the **Register Staff** field, select **New Staff** to add a new user, or **Existing Staff** to transfer a user who is already registered.
3.  In the **Partner Organization** field, select the partner organization.
4.  Enter the sn\_bus\_loc**First Name**, **Last Name**, **User ID**, and **Email** of the staff member.
5.  In the **Role Type** field, select **Partner Associate** or **Partner Manager**.

The role type determines the default responsibility that the user receives.

6.  Select **Submit**.


</td></tr><tr><td id="d58950e239">

**Register an enterprise Partner Relationship Manager**

</td><td>

1.  On the channel partner record, in the Members related list, select **Edit**.
2.  In the Edit Members page, move the enterprise user from the **Collection** list to the **Members List**, and then select **Save**.
3.  In the Members related list, select the name of the user.
4.  In the Organization Member Responsibilities related list, select **New**.

The Member field is already filled in with the user.

5.  In the **Type** field, select **Enterprise Partner Relationship Manager**.
6.  Select **Submit**.


</td></tr></tbody>
</table>
## Result

The user is registered as a member of the channel partner and has the responsibility that matches the selected role type. The responsibility gives the user access to the records of that partner.

**Parent Topic:**[Roles and components installed with Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/roles-and-components-of-partner-relationship-management.md)

