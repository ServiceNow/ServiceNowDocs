---
title: Share a Space in CWM and manage sharing permissions
description: Invite cross-team members to Collaborative Work Management Spaces to collaborate on tasks or projects. You can also manage permissions for users with existing access to your Space.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/it-business-management/collaborative-work-management/share-space-in-cwm.html
release: zurich
product: Collaborative Work Management
classification: collaborative-work-management
topic_type: task
last_updated: "2025-07-31"
reading_time_minutes: 2
breadcrumb: [Collaborate with Spaces, Use, Collaborative Work Management, Strategic Portfolio Management]
---

# Share a Space in CWM and manage sharing permissions

Invite cross-team members to Collaborative Work Management Spaces to collaborate on tasks or projects. You can also manage permissions for users with existing access to your Space.

## Before you begin

[Create a Space in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-business-management/collaborative-work-management/create-spaces-in-cwm.md).

Role required: sn\_cwm.cwm\_user

For more information about the two kinds of Spaces and organization-wide sharing, see [Collaborating with Spaces in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-business-management/collaborative-work-management/cwm-spaces.md).

## About this task

Sharing a Space with a user results in them gaining access to all Boards, Docs, and folders within that Space. Use the Share permissions modal from the Space or Board header to manage sharing permissions and access levels to your Space for your team.

**Note:** You can share a Space only with users within your organization. CWM Spaces don't have a separate watch list; the access levels in the following table are the complete sharing model.

## Procedure

1.  Navigate to **Workspaces** &gt; **Collaborative Work Management**.

2.  From the left side panel, select a Space.

    \[Omitted image "cwm-spaces-navigation.png"\] Alt text: Spaces menu in CWM.

3.  From the header of the Space, select **Share**.

    **My Space** is personal to you cannot be shared.

4.  Add new users to the Space.

    1.  In the **Members or Groups** field, enter the names of individual users or groups.

        You can search for users and groups by email along with their name so that you choose the right collaborator.

        \[Omitted image "cwm-space-share-add-users.png"\] Alt text: Share permissions modal in CWM.

    2.  From the **Access level** field, set the access required for these users.

<table id="table_zlw_4vv_c2c"><thead><tr><th>

Access level

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Owner

</td><td>

This role is typically assigned to the creator of the space.

 They have the create, read, update, and delete access to Boards, Tasks, Columns, and Docs in the Space.

</td></tr><tr><td>

Editor

</td><td>

They have the create, read, update, and delete access to tasks in the Board and Docs in the Space. They can share the Board but can’t delete it.

</td></tr><tr><td>

Viewer

</td><td>

They can view the data in the Space but can’t update or delete it.

</td></tr></tbody>
</table>        **Important:** If the Space contains a Board that is connected to an EAP team, users with Owner or Editor access can manage that team's sprints from the Board, even if they aren't members of the EAP team.

    3.  Select **Share**.

5.  From the **People with Access** tab, manage permissions for existing users by changing their access level or removing a user from the Space.

    As the Owner or Editor of a Space, you can remove access for existing users of the Space or yourself at anytime. As a viewer, you can only remove access for yourself.

    \[Omitted image "cwm-remove-from-space.png"\] Alt text: Remove a user from a Space.

6.  From the **Pending Access** tab, you can review the list of users who have requested access to your Space and choose to grant or deny them the access.

    Before granting access to a user, you can modify their access level to Editor or View as necessary.

    \[Omitted image "cwm-space-share-pending-access.png"\] Alt text: Pending Access and People with Access tabs.


## Result

An email invite is sent to the users that you shared this Space with.

## What to do next

Start working on tasks for your team using Boards. See [Managing work using Boards in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-business-management/collaborative-work-management/cwm-boards.md).

**Parent Topic:**[Collaborating with Spaces in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-business-management/collaborative-work-management/cwm-spaces.md)

