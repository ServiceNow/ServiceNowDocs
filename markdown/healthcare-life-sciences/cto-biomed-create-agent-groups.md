---
title: Create a group for all location support agents in Care Team Operations for Biomed
description: Create a group for location support agents with the sn\_cto\_biomed.loc\_support\_agent role assigned so that users added to this group will inherit the collection of roles for Care Team Operations for Biomed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/healthcare-life-sciences/cto-biomed-create-agent-groups.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Care Team Operations for Biomed, Healthcare Operations, Healthcare and Life Sciences]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a group for all location support agents in Care Team Operations for Biomed

Create a group for location support agents with the sn\_cto\_biomed.loc\_support\_agent role assigned so that users added to this group will inherit the collection of roles for Care Team Operations for Biomed.

## Before you begin

Role required: admin

## About this task

The location support agent role will only give healthcare organization members the ability to view biomed cases associated with their healthcare organization.

## Procedure

1.  Navigate to **All** &gt; **User Administration** &gt; **Groups**.

2.  Select **New**.

3.  In the name field, enter a name for your team member group.

4.  Fill in the other fields as needed.

5.  Navigate to the roles related list.

6.  Select **Edit**.

7.  Add the **sn\_cto\_biomed.loc\_support\_agent** role into the Roles List.

8.  Select **Save**.


## Result

A user group is created for your location support agents to which you can assign your biomed fulfillers when doing automated user imports.

