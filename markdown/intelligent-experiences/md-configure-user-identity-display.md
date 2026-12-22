---
title: Configure user identity display for usage data
description: Select how the Usage by User tab in Value dashboards displays data. You can choose from hashed user IDs, real user details, or no per-user data. This choice ensures that your usage reporting meets your organization’s privacy requirements.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/md-configure-user-identity-display.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
keywords: [configure, user identity display, user.details.display, value controls, AI Control Tower]
breadcrumb: [Dashboards, Configure, Measure AI systems, Measure AI systems, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Configure user identity display for usage data

Select how the Usage by User tab in Value dashboards displays data. You can choose from hashed user IDs, real user details, or no per-user data. This choice ensures that your usage reporting meets your organization’s privacy requirements.

## Before you begin

Role required: sn\_ai\_governance.workspace\_admin

## About this task

By default, the **By user** tab on the **Usage by user and department** page shows hashed user IDs instead of user names. Change this setting if your organization wants to review usage by named user, or doesn't want per-user data shown at all.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home**.

2.  Navigate to **Settings** &gt; **Rules and templates** &gt; **Templates** &gt; **Value controls**.

3.  Select **user.details.display**.

    \[Omitted image "md-user-identity-display.png"\] Alt text: The user.details.display property panel open over the Value controls list, with the Value list showing three options: Hashed user details, Show user details, and Hide user tab.

4.  From the **Value** list, select a display option.

    -   **Hashed user details**: Shows each user as an anonymous ID. This is the default.
    -   **Show user details**: Shows real user names and user IDs.
    -   **Hide user tab**: Removes the **By user** tab. Usage by department remains available.
5.  Select **Update**.


## Result

After you refresh the **Usage by user and department** page, the **By user** tab reflects the option you selected.

**Related topics**  


[User identity display in usage reporting](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mv-user-identity-display.md)

