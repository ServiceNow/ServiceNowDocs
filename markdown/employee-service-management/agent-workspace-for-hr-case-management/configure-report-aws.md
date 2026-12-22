---
title: Create a landing page variant
description: Create a variant of your landing page to build a custom portal experience for your users.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/agent-workspace-for-hr-case-management/configure-report-aws.html
release: brazil
product: Agent Workspace for HR Case Management
classification: agent-workspace-for-hr-case-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [UI Builder for Agent Workspace for HR Case Management, Setting up Agent Workspace for HR Case Management, Agent Workspace, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Create a landing page variant

Create a variant of your landing page to build a custom portal experience for your users.

## Before you begin

Role required: sn\_hr\_agent\_ws.admin and sn\_hr\_core.basic

## Procedure

1.  Navigate to **All** &gt; **HR Case Management** &gt; **UI Builder for Agent Workspace for HR Case Management**.

2.  Select **Landing page default**.

3.  Select the **Settings** tab.

    \[Omitted image "settings\_tab\_uibuilder.png"\] Alt text: Settings tab in UI Builder showing landing page configuration options and duplicate action

4.  Select **Duplicate**.

    If the **Duplicate** action in the **Actions** column is not selectable and a message about a different application scope is displayed, select the **Edit in original scope** button.

5.  Enter the name of your variant.

6.  Define who can view your page by selecting **Add an audience** and selecting or defining the audience.

    For more information, see [Learn about audiences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/add-audiences.md).

7.  Select **Create**.

8.  In the **Order** field, set the order of the variant to a lower value than the Landing page default.

    The order of the variant defines the copy to be used.


-   **[Landing page configuration example](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/agent-workspace-for-hr-case-management/landing-page-example.md)**  
Learn how to configure a landing page through an example configuration process.

**Parent Topic:**[UI Builder for Agent Workspace for HR Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/agent-workspace-for-hr-case-management/uib-aws.md)

**Related topics**  


[Enable a detailed data display within a report]()

[Configure quick links in Agent Workspace for HR Case Management]()

[Reorder the navigation pane modules in HR Agent Workspace]()

