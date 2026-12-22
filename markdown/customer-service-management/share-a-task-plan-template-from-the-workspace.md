---
title: Share a task plan template from the workspace
description: Share a task plan template with specific users, groups, business organizations, or organization criteria directly from the Task Plan Templates workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/share-a-task-plan-template-from-the-workspace.html
release: brazil
topic_type: task
last_updated: "2026-11-23"
reading_time_minutes: 1
breadcrumb: [Sharing task plan templates, Task Plan Templates, Case management, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Share a task plan template from the workspace

Share a task plan template with specific users, groups, business organizations, or organization criteria directly from the Task Plan Templates workspace.

## Before you begin

Role required: sn\_task\_plan.admin, or sn\_task\_plan.creator for template owners

## About this task

Share a task plan template from the Task Plan Templates workspace to control who can view and use the template. You can share templates in Draft or Published state. By default, a template is non-global, so only the person who created it and task plan admins can access it until it's shared.

The **Share** button is available to users with the sn\_task\_plan.admin role and to template owners who have the sn\_task\_plan.creator role.

## Procedure

1.  Navigate to **All** &gt; **Task Plan Templates** &gt; **All Task Plan Templates**.

2.  Open an existing task plan template, or select a template from the list view.

3.  Select **Share**.

    The share plan modal opens on the Share plan view.

4.  Select the entity type to define access:

    To share with specific users, groups, or organizations, first select **Share with people you choose**.

    -   To share with specific users, select users in the **User** field.
    -   To share with specific groups, select groups in the **Group** field.
    -   To share with a business organization or a combination of business organization and users, select a business organization and add users as required. Optionally, select a **Member type** to restrict access to a role within the organization.
    -   To share with users matching organization criteria, configure the **Organization criteria** and **Member type** fields.
    -   To share with all users in the organization, select **Apply global access**.

        **Note:** Selecting Apply global access hides the other fields.

    **Note:** The available fields change based on what you select. Selecting a group hides the other fields. If you select a user or a business organization, the **Group** and **Organization criteria** fields are hidden. The **Business Organization** and **Organization criteria** fields appear only when the com.snc.service\_organization plugin is active.

5.  Select **Confirm**.

    The success message `You have successfully shared the plan!` appears, and the **Currently shared with** area shows who has access.


