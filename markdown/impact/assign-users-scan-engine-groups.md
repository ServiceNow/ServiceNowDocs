---
title: Assign users to Platform Health groups
description: In addition to assigning Impact users to groups, Platform Health users must also be part of a group for the Scan Engine feature.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/impact/assign-users-scan-engine-groups.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Assign roles, Guided Setup \(Legacy\), Configuring Impact, Impact]
---

# Assign users to Platform Health groups

In addition to assigning Impact users to groups, Platform Health users must also be part of a group for the Scan Engine feature.

## Before you begin

**Important:** Navigation to reach this step differs depending on whether you're using the [Impact Setup Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/use-impact-setup-hub.md) or the legacy [Guided Setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/guided-setup-impact-in-app.md). See whichever one applies to you for the exact path.

Feature allocation and availability in the Platform Health Scan Engine is based on role and group assignment. See [Track Platform Health trends](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/scan-engine-diagnostic-dashboards.md) for additional information on role-based feature availability.

Role required: impact app admin or admin

## Procedure

1.  Select the group name from the Groups list.

    See [Roles installed with Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/impact-roles.md) for the roles that each group includes.

2.  Select the **Group Members** tab.

3.  Select **Edit**.

4.  In the **Collection** list, select each user you want to add, then select the right arrow to move them to the **Group Members List**.

5.  Select **Save**.

    Group members inherit the roles assigned to the group.

6.  [Create a development team](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/create-development-team.md).

    Development teams are necessary so each persona can access the relevant Platform Health dashboard.


## What to do next

If a role assignment changed, affected users must log out and log back in to your instance for the permissions to apply.

[Activate Scan Engine and review settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configure-initial-scan-engine-settings.md)

**Parent Topic:**[Assign roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/assign-roles.md)

