---
title: User identity display in usage reporting
description: Configure how Super Intelligence Control Tower displays user data on the Usage by user tab in Value dashboards to meet your organization's privacy requirements.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/mv-user-identity-display.html
release: brazil
topic_type: concept
last_updated: "2026-12-08"
reading_time_minutes: 2
keywords: [user identity display, hashed user details, usage by user and department, AI Control Tower, value dashboard]
breadcrumb: [Explore, Measure AI systems, Measure AI systems, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# User identity display in usage reporting

Configure how Super Intelligence Control Tower displays user data on the Usage by user tab in Value dashboards to meet your organization's privacy requirements.

## User identity display overview

The **Usage by user and department** widget on the Value dashboard breaks down AI usage and cost by department and by user. Its detail view has a **By department** tab and a **By user** tab. The user identity display setting controls only what appears on the **By user** tab.

Per-user usage data identifies individual employees. Some organizations follow regional privacy requirements or internal guidelines that restrict reporting AI consumption at the level of a named person. The user identity display setting lets these organizations review usage and cost trends without exposing who generated them.

## Key benefits

User identity display provides the following benefits:

-   Protects employee identities in usage reporting by default, without removing per-user usage and cost totals.
-   Lets each organization choose the level of visibility that fits its own privacy requirements.
-   Removes per-user reporting from the dashboard when even anonymous IDs aren't wanted.

## How it works

Control Tower administrator selects one of the following display options. The option applies to everyone who can open the **Usage by user and department** page.

-   **__Hashed user details__ \(default\)**

    The **By user** tab shows an **ID** column instead of user names. Each ID is a 64-character hashed value that maps to one user.

    **Note:** After you upgrade to the release that includes this feature, the **By user** tab shows hashed user details, even if you previously saw user names.

-   **__Show user details__**

    The **By user** tab shows the **User** and **User ID** columns with real user names and IDs. You can search and sort by these columns.

-   **__Hide user tab__**

    The **By user** tab doesn't appear. Usage and cost remain available by department.


User identity fields in the underlying usage records are restricted, so you can't view user identities in the stored data.

**Related topics**  


[Value dashboards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/md-value-dashboards-enterprise.md)

[Configure user identity display for usage data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/md-configure-user-identity-display.md)

