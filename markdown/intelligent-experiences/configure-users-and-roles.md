---
title: Configure users and roles
description: Add users to or remove users from a persona user group to change the access that they have in Super Intelligence Control Tower.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/configure-users-and-roles.html
release: brazil
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configuring users and roles, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Configure users and roles

Add users to or remove users from a persona user group to change the access that they have in Super Intelligence Control Tower.

## Before you begin

The **com.glide.role\_management.provision.enabled** system property must be set to true so that membership changes are allowed. The property is false by default, and only a user with the security\_admin role can change it.

Role required: user\_admin or admin

## About this task

Each persona in Control Tower has its own user group, so a person gets a persona's access by belonging to its group. Control Tower admins change membership. For descriptions of the personas and their user groups, see [Configuring users and roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-users-and-roles.md).

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Settings** &gt; **Users and roles**.

    The Users and roles page displays a card for each user group, with its current user and role counts.

2.  Change the membership of a user group.

    To add a person, choose the group that matches the work they do. A person can belong to more than one group, and their access combines.

    |If the person needs to|Add them to this group|
    |----------------------|----------------------|
    |Set up Control Tower, connect AI platforms, and manage users|Control Tower Admin|
    |Author policies, approve AI assets, and work security findings|AI Stewards|
    |Follow governance posture and the value of AI, with read-only access|AI Executive|
    |Keep the records for the AI systems that they own up to date|AI product owners|
    |Manage AI risk assessments and compliance|AI Risk and Compliance Managers, plus one of the other groups so that they can open Control Tower|

<table id="choicetable_change_membership"><thead><tr><th align="left" id="d383949e216">

Scenario

</th><th align="left" id="d383949e219">

Steps

</th></tr></thead><tbody><tr><td id="d383949e225">

**Adding users**

</td><td>

1.  On the card for the user group, select **Add users**.
2.  Select the check box next to each user that you want to add.
3.  Select **Add**.


</td></tr><tr><td id="d383949e252">

**Removing users**

</td><td>

1.  On the card for the user group, select **View group details**.
2.  Select the check box next to each user that you want to remove. Another user must remove your own membership.
3.  Select **Remove from group**.
4.  In the confirmation dialog box, select **Remove**.


</td></tr></tbody>
</table>
## Result

A message confirms that the change started. The group's membership updates when processing finishes.

**Parent Topic:**[Configuring users and roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-users-and-roles.md)

