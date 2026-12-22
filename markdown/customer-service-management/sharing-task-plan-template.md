---
title: Sharing task plan templates
description: Sharing task plan templates ensures that only authorized users can create, edit, and manage templates. It involves setting access controls, defining roles and responsibilities.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/sharing-task-plan-template.html
release: brazil
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 4
breadcrumb: [Task Plan Templates, Case management, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Sharing task plan templates

Sharing task plan templates ensures that only authorized users can create, edit, and manage templates. It involves setting access controls, defining roles and responsibilities.

## Sharing task plan template overview

Effective sharing of task plan templates helps organizations manage ownership, sharing, and access securely and efficiently. It defines the responsibilities of admin and owner, and supports a seamless experience for users interacting with templates.

The sharing task plan template capability provides secure, efficient template management, and role-based controls for all member types involved.

Sharing task plan template features include;

-   Role-based access control
-   Ownership and sharing rules
-   Global template settings
-   Notifications when access is granted
-   API and ACL configurations for automated access provisioning

Templates can be marked as global or non-global, activated, or deactivated, and shared with users, groups, or business organizations.

**Note:** Query rules can be used with the CSM plugin to grant access to tables within Task Plan templates. Alternatively, non-query rules are available for scenarios where the CSM plugin is used independently.

## Template sharing and access management

Sharing task plan templates is designed to ensure that only authorized users can access, edit, or share templates, maintaining operational integrity and avoid misuse. Access is managed at multiple levels—user, group, business organization, and organization criteria—with each entity able to receive read, write permissions. Member Type is a key field when sharing templates with business organizations or based on organization criteria.

Task plan admin role: \(sn\_task\_plan.admin\)

The task plan admin role is responsible for overseeing and managing templates within the system. Admins can set templates as global or non-global, activate, or deactivate templates. Admins can assign access to users, groups, business organizations, or based on organization criteria. Admins have the authority to update template owners and they can apply global sharing rules and validations.

Template owner role: \(sn\_task\_plan.creator\)

Template owners who have the sn\_task\_plan.creator role can share the templates that they own. To remove access from a template that they own, a template owner also needs the sn\_task\_plan.delete role. Only task plan admins and template owners with the sn\_task\_plan.creator role can share a template. Other users can access the templates that are shared with them, but can't share them.

<table id="table_xds_vst_ghc"><thead><tr><th>

Field Names

</th><th>

Descriptions

</th></tr></thead><tbody><tr><td>

Owner field

</td><td>

Task plan template owners are responsible for sharing templates with users, groups, or business organizations, granting read, write access. They can view and manage access permissions and publish, clone, or deactivate shared templates. Owners can change the owner of a template and to switch a template’s status between global and non-global. To change the owner or the global setting, an owner must have the sn\_task\_plan.writer role. To share a template, an owner must have the sn\_task\_plan.creator role.

</td></tr><tr><td>

User, Groups, Business Organization, Organization Criteria, and Member type fields

</td><td>

Users, groups, business organizations, and business organizations filtered by organization criteria are able to view and write to shared templates. They can filter and search for templates and receive notifications whenever access is granted. Member Type is a key field enabled only when sharing templates with business organizations or based on organization criteria. Member type enables owners and admins to specify the exact role or type of members like Location Agent, Listed Member. These member type should have access to a template.

</td></tr></tbody>
</table>## Share plan modal

In the Task Plan Templates workspace, select **Share** on a task plan template to open the share plan modal. The modal has two views.

-   **Share plan view**

    The **Currently shared with** area shows who has access to the template. If the template isn't shared yet, it shows that only you have access to the plan.

    Select one of the following options:

    -   **Share with people you choose**: Share the template with specific business organizations, organization criteria, users, or groups. When you share with business organizations or organization criteria, you can also select a member type.
    -   **Apply global access**: Share the template with all users in the organization.
    Select **Confirm** to share the template, or **Cancel** to close the modal. After the template is published, the users that it's shared with have view-only access.

    For more information, see [Share a task plan template from the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/share-a-task-plan-template-from-the-workspace.md).

-   **Manage access view**

    After a template is shared with specific users, groups, or organizations, the **Manage access** button appears in the **Currently shared with** area. Select it to open the Manage access view, which lists each access entry with its type, such as User or Group.

    The view includes a search field, a **Select All** check box, and the **Remove access**, **Cancel**, and **Back** buttons. To remove access, you need the sn\_task\_plan.admin role, or you must be the template owner and have the sn\_task\_plan.delete role.

    For more information, see [Manage task plan template access from the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/manage-access-to-a-task-plan-template-from-the-workspace.md).


