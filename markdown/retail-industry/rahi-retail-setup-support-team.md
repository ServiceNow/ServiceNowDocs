---
title: Set up your retail support team
description: Set up your retail support team by creating a group then assigning the sn\_retail.support\_agent role to members of that group. The role gives headquarters support agents the access they need to work retail cases across your stores.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/retail-industry/rahi-retail-setup-support-team.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Retail]
category: translation-type:source
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up your retail support team

Set up your retail support team by creating a group then assigning the sn\_retail.support\_agent role to members of that group. The role gives headquarters support agents the access they need to work retail cases across your stores.

## Before you begin

Role required: user\_admin

The `sn_retail.support_agent` role is for headquarters support agents who help stores resolve their cases. A user with this role can:

-   Work retail cases as an agent. The role includes the Customer Service agent role.
-   View retail organizations and the stores in them.
-   View retail reports and dashboards.
-   Create and update retail tasks. You see only tasks that have no consumer on them.

Store staff who fulfill cases need a different role. For those roles, see [Assign roles to Retail users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/retail-industry/rahi-retail-assign-roles-users.md).

You can assign a role to a group to grant access to applications and modules to group members.

Before assigning the sn\_retail.support\_agent role to a group of users, you must [Create a user group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_CreateAGroup.md) and then [Add a user to a group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AddAUserToAGroup.md).

When you assign roles to groups rather than to individual users, members of the group inherit the role.

When a user switches groups, the new group role is assigned automatically. For information about the Service Mapping roles, see [Control user access to application services](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/control-user-access-to-business-services.md).

## Procedure

1.  Navigate to **All** &gt; **User Administration** &gt; **Groups**.

2.  Select the group to which you want to assign a role.

3.  In the **Roles** related list, select **Edit**.

4.  Add the `sn_retail.support_agent` role to the group.

5.  Select **Save**.


