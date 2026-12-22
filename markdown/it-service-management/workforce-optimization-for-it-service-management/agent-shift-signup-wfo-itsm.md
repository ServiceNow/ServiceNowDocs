---
title: Enable your teams to sign up for work shifts
description: Empower your teams to sign up for work shifts based on their availability and preference.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/workforce-optimization-for-it-service-management/agent-shift-signup-wfo-itsm.html
release: brazil
product: Workforce Optimization for IT Service Management
classification: workforce-optimization-for-it-service-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Scheduling your teams' work, Scheduling, Workforce Optimization for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Enable your teams to sign up for work shifts

Empower your teams to sign up for work shifts based on their availability and preference.

## Before you begin

**Important:** Starting with the Brazil release, Workforce Optimization for ITSM is being prepared for future deprecation. It will be hidden and no longer installed on new instances but will continue to be supported. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support Knowledge Base.

Role required: sn\_shift\_planning.admin

## About this task

When a schedule plan is enabled for sign-up, you can receive notifications. You can also receive notifications when the schedule plan that's open for sign up is due on the current day or when it's due soon.

**Important:** Your administrator must set the value in the **glide.ui\_notification.max\_recipients** property to the maximum number of agents for which you want to send the notifications.

## Procedure

1.  Navigate to **All** &gt; **Workforce Optimization for ITSM** &gt; **Manager Workspace**

2.  Select the Schedule icon \(\[Omitted image "schedule-icon.png"\] Alt text: Schedule icon\).

3.  Add a schedule plan.

    1.  Select the **Team Calendar** tab.

    2.  In the Contextual side panel, click the Show Schedules icon \[Omitted image "show-schedules-icon.png"\] Alt text: Show Schedules icon. to display the schedules.

        **Tip:** Select the filter icon \(\[Omitted image "show-filter-icon.png"\] Alt text: Filter schedule\) and then select the desired sign-up state and sign-up dates to narrow down the schedule plans enabled for sign-up.

<table id="table_fnk_m3l_bvb"><thead><tr><th>

In the filters, to add the desired

</th><th>

Do this

</th></tr></thead><tbody><tr><td>

**Sign-up state**

</td><td>

1.  Double-click one or more sign-up states in the **Available** column to move them to the **Applied** column.
2.  Select **Apply**.


</td></tr><tr><td>

**Sign-up dates**

</td><td>

1.  Select a predefined option such as **Last 7 days** or select the start and end date for which you want to see the schedule plans enabled for sign-up.
2.  Select **Apply**


</td></tr></tbody>
</table>    3.  In the Schedules panel, select the + icon.

        You can duplicate an existing schedule to create another one. After you duplicate a schedule that has the shift sign up enabled, you can update the start date, end date, and the date for which the agents must sign up for the schedule.

        **Note:** If there are no agents associated with the schedule, then the shifts associated with the schedule aren’t duplicated.

    4.  Fill in the required fields on the form.

        The image below shows an example of a filled-in Schedule form.

        \[Omitted image "create-shift-signup.png"\] Alt text: Create shift sign-up

    5.  To enable your agents to sign up for work shifts, do the following:

        1.  Enable the **Request Agent Signup** check box.
        2.  In the **Agents must sign-up by** field, enter the date by which they must sign up for shifts within that schedule.
        **Tip:** If your agents have signed up for their preferred shifts, the **Assigned To** field is auto-populated with those agents.

    6.  Select **Save schedule**.

4.  Add a work shift to the schedule plan.

    1.  Select the schedule plan you've created.

        The image below displays the schedule plan that was created.

        \[Omitted image "select-schedule-shift-signup.png"\] Alt text: Select schedule for shift sign-up

    2.  Select **Add Shift**.

        The image below provides an example of a form to enter the details for a shift.

        \[Omitted image "add-shift-signup.png"\] Alt text: Add shift sign-up

    3.  In the **Shift** field, select the work shift that you want to add to the schedule plan.

        **Note:** If the schedule plan has been enabled for agents to sign up for shifts, the following fields are automatically enabled:

        -   **Request agent sign-up**
        -   **Enable auto-assignment of agents**
        If you want to assign agents manually, you can disable these check boxes at any time.

    4.  If the shifts are enabled for sign-up, you can select **Send for signup**.

        All shifts that have been enabled for sign-up are sent to the agents to sign up for their shifts. You can select **Close sign-up** to close agent sign-up for a shift before the sign-up due date and manually assign the agents.

        -   The **Enabled for sign-up** highlighted label changes to **Closed for sign-up**.
        -   The system will automatically close the sign ups after the sign-up due date.
5.  Add agents to the work shifts.

<table id="choicetable_ejp_3fs_dvb"><thead><tr><th align="left" id="d427142e393">

To

</th><th align="left" id="d427142e396">

Do this

</th></tr></thead><tbody><tr><td id="d427142e402">

**Auto-assign agents**

</td><td>

Enable the **Enabled for auto-assignment for agents** check box. Your agents who have set the shift to be their top preference is auto-assigned. The number of shifts auto-assigned is based on the value set in the **sn\_shift\_planning.max\_shifts\_to\_autoassign** system property.

</td></tr><tr><td id="d427142e417">

**Assign agents manually**

</td><td>

1.  In the **Assign agents** field, search for agents and add one or more agents to add to the shift.
2.  To add agents who had signed up for shifts, select **+Add signed up agents**

You can view the agents who had signed up and their preferred ranking to work on that shift. If you don't want to display the agents who have already been assigned to a shift in that schedule plan, enable the **Hide agents already assigned to other shifts** toggle button.

**Note:** This option is only available after you've closed agent sign-ups for the shift.

3.  Select **Save selection**.


</td></tr></tbody>
</table>6.  Select **Save shift**.

    The state for the schedule plan changes to **Generating Preview**.

7.  To publish the schedule plan, select **Publish**.

    **Note:** It may take a few minutes for the screen to refresh.

    The table describes the different shift sign-up states in the schedule plan.

<table id="table_j1v_nsl_bvb"><thead><tr><th>

Schedule plan sign up state

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Sign-up not enabled

</td><td>

The schedule plan isn’t enabled for sign-up.

</td></tr><tr><td>

Enabled for sign-up

</td><td>

-   Schedule plan is enabled for sign-up but isn’t yet ready for agents to sign up for shifts.
-   Schedule plan can’t be published when enabled for sign-up.
 ​

</td></tr><tr><td>

Open for sign-up

</td><td>

-   Schedule plan is enabled for sign-up and is ready for agents to sign up.
-   Schedule plan can’t be published or deleted when it's open for sign-up.
-   When open for sign-up:
    -   The sign-up due date can’t be changed.
    -   The work shift details can’t be changed.
    -   New shifts can’t be added.
    -   If enabled for auto-assign, the agent assignment in a shift can’t be changed.


</td></tr><tr><td>

Closed for sign-up

</td><td>

Schedule plan is closed for agents to sign up.

</td></tr></tbody>
</table>
**Parent Topic:**[Scheduling your teams' work in Workforce Optimization for ITSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/workforce-optimization-for-it-service-management/scheduling-configurable-workforce-optimization-itsm.md)

