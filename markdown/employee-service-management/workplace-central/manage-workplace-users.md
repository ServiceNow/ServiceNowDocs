---
title: Manage workplace profiles using Space Planning
description: Manage the workplace user profiles, their details, and their assignments using the Space Planning module.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-central/manage-workplace-users.html
release: brazil
product: Workplace Central
classification: workplace-central
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Working with Space Planning, Use, Workplace Central, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Manage workplace profiles using Space Planning

Manage the workplace user profiles, their details, and their assignments using the Space Planning module.

## Before you begin

Role required: sn\_wsd\_core.workplace\_manager or sn\_wsd\_spcmgmt.space\_planner

**Note:** The sn\_wsd\_core.scenario\_reader role has access to view the user profiles and their location assignments.

## Procedure

1.  Navigate to **All** &gt; **Workplace Central** &gt; **Workplace Central**.

2.  On the side navigation, select the **Space Planning** module.

    The Space Planning workspace opens with the **Floor plan** tab selected by default.

3.  Select the **Workplace users** tab.

    The list of user profiles opens with details like their name, primary location, and allocation.

4.  Manage the users based on your requirement.

<table id="choicetable_d2c_yt5_g3c"><thead><tr><th align="left" id="d347111e105">

Action

</th><th align="left" id="d347111e108">

Steps

</th></tr></thead><tbody><tr><td id="d347111e114">

**Create a workplace profile**

</td><td>

1.  On the Workplace users list, select **New**.
2.  On the User Workplace Profile form, fill in the fields.

For a description of the field values, see [User Workplace Profile form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-central/user-workplace-profile-form.md).

3.  Select **Save**.


</td></tr><tr><td id="d347111e150">

**Edit user assignments**

</td><td>

1.  Select the users who you want to edit the assignments for.
2.  Select **Assign**.

The Assign users pop-up opens.

3.  Select either of the following assignment type for the users.
    -   **Location**: Creates a location assignment on the workplace profiles.
    -   **Neighborhood**: Creates a neighborhood assignment on the workplace profiles.
4.  Enter the details of the location that the users must be assigned to. You must enter at least the campus and building to assign the user.

For the **Neighborhood** assignment, you must select the neighborhood you want to assign the users to.

</td></tr><tr><td id="d347111e196">

**Remove user assignments**

</td><td>

1.  Select the users who you want to edit.
2.  Select the context menu next to **Assign**, then select **Unassign**.
3.  Select the following options based on your requirement.
    -   **From their primary location**: Removes the primary location assignment from the selected users.
    -   **From all location assignments**: Removes all location assignments from the selected users.
    -   **From all neighborhood assignments**: Removes all neighborhood assignments from the selected users.
4.  Select **Confirm**.


</td></tr><tr><td id="d347111e246">

**Edit user details**

</td><td>

1.  On the Workplace users list, select the users who you want to edit.
2.  Select **Edit**.
3.  Edit the details based on your requirement.

**Important:** The value that you enter in any field is applied to all the selected users. For example, if you change the **Workplace entity**, all the users are allocated to the selected entity.

4.  Select **Update**.


</td></tr><tr><td id="d347111e285">

**Export user profile details**

</td><td>

1.  On the Workplace users list, select the users who you want to export.

If you don't select any users, the system exports the details of all the workplace profiles in your instance.

2.  Select **Export**.
3.  On the **Export** pop-up, select a **File Type** based on your preference.
    -   Excel
    -   CSV
    -   JSON
    -   PDF
4.  Select the Delivery Type based on your preference.
    -   **Download**: Downloads the file to your local system.
    -   **Email**: Sends the file as an attachment to the specified email address.

If you select email, you must enter the email address of the recipient.

5.  Select **Export**.


</td></tr></tbody>
</table>
**Parent Topic:**[Working with Space Planning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-central/working-with-space-planning.md)

