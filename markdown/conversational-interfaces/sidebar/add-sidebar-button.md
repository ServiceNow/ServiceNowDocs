---
title: Adding the Discuss button
description: To use Sidebar, you must add the Discuss button to assets that do not have it automatically installed and to custom workspaces where you must enable Sidebar on an asset. After you add the Discuss button, you can create Sidebar discussions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/conversational-interfaces/sidebar/add-sidebar-button.html
release: brazil
product: Sidebar
classification: sidebar
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Configuring Sidebar, Sidebar, Conversational Interfaces]
category: translation-type:source
solution_area: Platform
solution_area_id: SOLU014
---

# Adding the Discuss button

To use Sidebar, you must add the **Discuss** button to assets that do not have it automatically installed and to custom workspaces where you must enable Sidebar on an asset. After you add the **Discuss** button, you can create Sidebar discussions.

## Before you begin

Role required: admin

## About this task

You don’t need to add the **Discuss** button to these workspaces because it’s automatically installed for the specified types:

|Workspace|Button shipped with base system|
|---------|-------------------------------|
|CSM Configurable Workspace|Case, interaction|
|CSM Manager Workspace|Case, interaction|
|FSM Dispatcher Workspace|Task or work order|
|HR Agent Workspace \(Configurable only\)|Case|
|HR Manager Workspace|Case, catalog task, change request, change task, incident, interaction, problem, request item|
|ITSM Manager Workspace|Catalog task, change request, incident, interaction, request, request item|
|Vendor Management Workspace|Change request, CMDB CI outage, core company, service credit|

## Procedure

1.  Identify the table that you want to configure the Discuss button for.

2.  Determine whether the table extends the task.

    If the table extends the task, then continue. If the table does not extend the task, then see the KB article.

3.  From the home screen, select the workspace you want to use.

    \[Omitted image "add-discuss-workspace-select.png"\] Alt text: ServiceNow home screen with the Workspaces menu open, listing workspaces including Asset Workspace, CMDB Workspace, and Knowledge Center.

4.  Change the application scope so it matches the workspace.

    \[Omitted image "add-discuss-scope-select.png"\] Alt text: Application scope menu opened from the highlighted globe icon, with asset entered in the search field and matching scopes listed.

5.  In the navigation filter, enter `sys_ux_form_action_layout_list.do` so the UX Form Actions Layouts screen appears.

    \[Omitted image "add-discuss-ux-forms-screen.png"\] Alt text: UX Form Actions Layouts list with columns including Name, Action Config, Active, and Table, the New button at upper right, and the globe icon highlighted in the banner.

6.  On the UX Forms Action Layouts screen, select **New**.

    \[Omitted image "add-discuss-new-action-layouts.png"\] Alt text: UX Form Actions Layout New record form with Name, Description, Application, Table, and Action Config fields and a Submit button; the globe icon is highlighted.

7.  On the UX Forms Actions Layout New record screen, fill out the fields.

    -   Name
    -   Description
    -   Application - this defaults to the workspace you selected.
    -   Table - from the drop-down list, select **Task**.
    -   Action Config - select the workspace.
    -   Active - this checkbox should be selected.
    \[Omitted image "add-discuss-new-action-layouts-filled.png"\] Alt text: UX Forms Actions Layout New record screen.

8.  Select **Submit**.

9.  On the UX Form Actions Layouts screen, select the record that you created.

    \[Omitted image "add-discuss-select-layout.png"\] Alt text: UX Form Actions Layouts list that includes the Task layout in Asset Workspace record, with the globe icon highlighted in the banner.

10. On the UX Forms Action Layout screen, from the UX Form Action Layout Items tab, select **Edit**.

    \[Omitted image "add-discuss-task-layout.png"\] Alt text: UX Form Actions Layout record Task layout in Asset Workspace, with the Edit button highlighted on the UX Form Action Layout Items tab.

    If the Edit button does not appear, check that admin is the same scope as the UX Form Actions layout record.

11. On the Edit Members screen, select **Discuss** from the Collection column.

    \[Omitted image "add-discuss-edit-members.png"\] Alt text: Edit Members dialog with Discuss highlighted in the Collection list and the Task layout in Asset Workspace items list on the right, with Save and Cancel buttons.

12. Select the right-pointing arrow \[Omitted image "add-discuss-right-arrow.png"\] Alt text: to move **Discuss** to the Task layout column.

13. Select **Save**.


## What to do next

If you want to enable Sidebar for non-task tables and add the Discuss button to the layout, see [Adding the Discuss button for non-task tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/sidebar/add-sidebar-button-advanced.md).

After you add the **Discuss** button, you must configure the activity stream. For more information, see [Activity stream in Sidebar](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/sidebar/activity-stream-sidebar.md).

