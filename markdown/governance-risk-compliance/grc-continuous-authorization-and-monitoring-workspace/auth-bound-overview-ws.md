---
title: View reports on authorization boundary elements
description: Use the authorization boundary overview page to define the parameters of a security measure for an organization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-continuous-authorization-and-monitoring-workspace/auth-bound-overview-ws.html
release: brazil
product: GRC: Continuous Authorization and Monitoring Workspace
classification: grc-continuous-authorization-and-monitoring-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Continuous authorization and monitoring tasks in the CAM Workspace, Use, Continuous Authorization and Monitoring, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# View reports on authorization boundary elements

Use the authorization boundary overview page to define the parameters of a security measure for an organization.

## Before you begin

Role required:

-   sn\_irm\_cont\_auth.authorization\_official
-   sn\_irm\_cont\_auth.information\_owner
-   sn\_irm\_cont\_auth.info\_system\_sec\_manager
-   sn\_irm\_cont\_auth.info\_system\_sec\_officer
-   sn\_irm\_cont\_auth.sec\_control\_assessor
-   sn\_irm\_cont\_auth.system\_owner
-   sn\_irm\_cont\_auth.scheduler
-   sn\_irm\_cont\_auth.system\_user
-   sn\_irm\_cont\_auth.admin
-   sn\_irm\_cont\_auth.executive\_read

## About this task

For example, your organization might have many data centers. You can define a parameter within a boundary, for example `Application servers in San Diego data center`. Setting this boundary and parameter enables you to monitor the objects within the boundary and set the scope.

## Procedure

1.  Navigate to **All** &gt; **CAM Workspace** and then select the \[Omitted image "ws-list-icon.png"\] Alt text: Lists icon. icon.

2.  From the Authorization boundaries in the RMF list on the left pane, select an authorization boundary record on the right pane.

    The boundary overview page displays all the authorization packages that are available within the boundary. However, when you select the sidebar, it displays an active package.

    \[Omitted image "auth-bound-overview.png"\] Alt text: Authorization boundary overview page.

3.  Select the sidebar icon \(\[Omitted image "pc-ws-sidebar-icon.png"\] Alt text: Sidebar icon.\).

    The Highlighted details section displays:

    -   The name of the active package, its state, and impact. If there’s an active package already existing for the boundary, you can’t create another package for the boundary.
    -   The link to the package, if selected, helps you to navigate to the associated, active authorization package.
    -   The users who are directly responsible and have a key role to play in updating the authorization boundary.
4.  To create another package, select the Authorization Packages related list and deactivate the existing package by selecting false in the **Active** column of the package.

    This action deactivates the current package, and you can then create a package by selecting **New**. A boundary having only one active package behavior is guided by NIST 800-53 revision 5.

    Within this authorization boundary, you can set the boundary filters, such as asset tags as computers. With this set filter condition, all the elements that fulfill the filter condition get added as system elements.

5.  To view the relationship between the selected authorization boundary and all its associated objects in a distinct visualization, select **360° view**.

    **360° view** is added in the Overview pages of Authorization Boundary, Authorization Package, Control, Control objective, Control overlays, Control test, Test template, Test plan, Engagements, and in the Details pages of Indicator, Indicator Template, and POA&amp;Ms.

    \[Omitted image "abound-cam-ws-360-view.png"\] Alt text: 360° view of all elements associated with the authorization boundary.


## What to do next

Select the name of the Active package in the side bar to navigate to the Authorization Package overview page.

-   **[Configure boundary hierarchy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-continuous-authorization-and-monitoring-workspace/add-child-boundary.md)**  
Establish parent-child relationships between authorization boundaries to improve boundary management, visibility, and organizational structure within Continuous Authorization and Monitoring. You can assign a parent boundary and associate multiple child boundaries to authorization boundary.
-   **[Create a boundary filter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-continuous-authorization-and-monitoring-workspace/create-boundary-filter.md)**  
Create boundary filters to define system elements within an authorization boundary based on specific table conditions.

**Parent Topic:**[Continuous authorization and monitoring tasks in the CAM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-continuous-authorization-and-monitoring-workspace/cam-ws-continuous-auth-monitor.md)

