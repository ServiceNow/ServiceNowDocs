---
title: Create and assign project tasks from Project Workspace
description: Add new tasks for your projects and assign them to your team directly from the new Project Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/project-workspace/create-a-project-task-from-project-workspace.html
release: brazil
product: Project Workspace
classification: project-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Manage projects, Project Workspace, Project Portfolio Management, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create and assign project tasks from Project Workspace

Add new tasks for your projects and assign them to your team directly from the new Project Workspace.

## Before you begin

Role required: it\_project\_manager

## Procedure

1.  Open a project from the home page of Project Workspace.

    For information, see [Access the Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/access-new-project-workspace.md).

2.  Select **Add Task**.

    A new row is added to the bottom of the data grid of the planning page, with **New Task** as the default name for the task.

    Alternatively, select a project task row and select the Add task below icon \(\[Omitted image "add-task-below-icon.png"\] Alt text: Add task icon.\). This action adds a new task right after the task that you selected. To add a task above or below a selected task, use the row context menu \(\[Omitted image "icon-row-context-menu.png"\] Alt text: Row context menu.\).

3.  Edit the details of the task.

    For example, task name, planned dates, assigned to, and others.

4.  Press the Enter key to save the details and create a row for another task.

    **Note:** Pressing Enter saves the new row as a task record named **New Task**. Delete any new tasks that you don't use.

5.  Select anywhere on the data grid outside the task fields to save the details.

6.  Assign a task to a user by updating the **Assigned to** field.

    The user who is assigned this task to, is sent an email notification and is also notified in the ServiceNow® instance when they log in.

    For notifications to work, your admin must enable them by setting the **Project task assigned to** notification record as **true** in Email Notifications and Provider Notifications.

    Team members can access project tasks assigned to them from Collaborative Work Management workspace. For more information, see [Managing SPM work in Collaborative Work Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/cwm-team-member-roles.md).


## What to do next

-   To make the new task a subtask, select **Indent task** from the row context menu. The parent task shows the number of its child tasks next to its name.
-   [Update a project task from the Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/update-project-task-from-project-workspace.md).

-   **[Update a project task from the Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/update-project-task-from-project-workspace.md)**  
Update the details of existing tasks from the planning page of the Project Workspace.

**Parent Topic:**[Managing projects with Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/use-projects-pw.md)

