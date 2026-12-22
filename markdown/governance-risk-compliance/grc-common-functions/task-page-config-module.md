---
title: Tasks Page Configuration module
description: The Tasks Page Configuration module controls what each workspace shows on its Tasks page. In the configuration record for each workspace, you can define the tabs, records in each tab, and state filters that each tab offers.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/task-page-config-module.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: concept
last_updated: "2026-11-27"
reading_time_minutes: 4
breadcrumb: [Landing Page Configurations module, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Tasks Page Configuration module

The Tasks Page Configuration module controls what each workspace shows on its Tasks page. In the configuration record for each workspace, you can define the tabs, records in each tab, and state filters that each tab offers.

Administrators open the module from **All** &gt; **GRC Landing Page Configurations** &gt; **Tasks Page Configuration**. The module lists one Tasks Page Configuration record for each workspace that has a Tasks page.

The filter conditions that are applied at the table level or the state level determine the records that end users see on the Tasks page. In the home page view of a workspace, the task widgets such as My tasks and My group's work are configured in UI Builder. When an end user selects one of these widgets, the Tasks page opens.

For steps to configure the Tasks page, see [Update the Tasks Page Configuration record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/view-tasks-page-configurations.md).

The following role requirements apply to the Tasks Page Configuration module:

|Role|Description|
|----|-----------|
|sn\_grc.admin role|Required to open the GRC Landing Page Configurations application and the Tasks Page Configuration module. Users who have only the sn\_grc\_workspace.task\_admin role can't see these navigation options.|
|sn\_grc\_workspace.task\_admin|Required to create, update, and delete the task page configuration records.|
|sn\_grc\_workspace.task\_reader|Required for read access to the task page configuration records. It is added automatically when you add the sn\_grc\_workspace.task\_admin role to a user.|
|sn\_grc.business\_user|Required to view the Tasks page in the Risk Portal.|
|sn\_audit\_ws.supervisor, sn\_audit\_ws.auditor|Required to view the Tasks page in the Audit Workspace.|
|sn\_compliance.admin|Required to configure and view the Tasks page in the Compliance Workspace.|
|sn\_oper\_res.admin|Required to configure and view the Tasks page in theOperational Resilience Workspace.|
|sn\_privacy.admin|Required to configure and view the Tasks page in the Privacy Workspace.|
|sn\_grc\_reg\_change.it\_admin|Required to view the Tasks page in the Compliance Workspace.|
|sn\_risk\_workspace.IT\_risk\_manager, sn\_risk\_workspace.operational\_risk\_manager|Required to view the Tasks page in the Risk Workspace.|
|sn\_vdr\_risk\_asmt.vendor\_risk\_manager|Required to view the Tasks page in the Vendor Management Workspace.|

## Structure of a Tasks Page Configuration record

Each Tasks Page Configuration record contains a hierarchy of child records:

-   **Tab Configurations**

    Contains one Tab Configuration record for each tab on the Tasks page. For each tab, the following related lists can be configured:

    -   Applicable tables: Contains one applicable table record for each table whose records the tab displays. A tab displays no records until it has at least one applicable table.

        It further contains the Map states related list which defines the state filters that end users can apply to the records from that table.

    -   Applicable states: Determines which state filters a tab offers on the Tasks page and the label that each filter shows.

\[Omitted image "task-page-config-module-new-button.png"\] Alt text: Tasks Page Configuration record showing the Name, Workspace title, and Description fields and five tabs in the Tab Configurations related list.

## Default tabs on the Tasks page

For most workspaces, the following tabs are shipped by default:

<table id="table_tabs_tpcm"><thead><tr><th>

Tab

</th><th>

Description

</th></tr></thead><tbody><tr><td>

My pending tasks

</td><td>

Open and active tasks that are assigned to end users. The tab displays the records from the tables in the **Applicable tables** related list of the Tasks Page Configuration record. A record appears only if it matches the filter conditions that are configured for that table.

</td></tr><tr><td>

My group's tasks

</td><td>

Open and active tasks that are assigned to the groups that end users belong to.

</td></tr><tr><td>

My items

</td><td>

Items that end users created or opened.

</td></tr><tr><td>

Watchlist

</td><td>

Tasks for which end users are in the watchlist.

</td></tr><tr><td>

Confidential Records

</td><td>

Confidential records that end users have access to.**Note:** This tab appears only when the `sn_grc.enable_record_confidentiality` property is set to `true`. The property is set to `false` by default.

</td></tr></tbody>
</table>Starting with GRC: Common Workspace Elements application version 14.x, admins can add and remove tabs from the **Tab Configurations** related list. They can also prioritize or order the tabs in a sequence. If the same order is configured for two tabs, the tabs are displayed in an alphabetical order.

GRC administrators can configure the following:

-   Update the name and description of the record. Only administrators can view this data in the classic user interface. End users cannot view this data in the workspace view.
-   Update the title of the workspace that is displayed in the Tasks landing page in the workspace. End users can view this data in the workspace view.
-   Update the title of the applicable table, filter condition, and column names.
-   Update the filter conditions for the tabs.
-   Filter the records based on the group selection for the applicable table.
-   Add, update, remove, or override the state labels of the tables.
-   Update the type of the tab such as group tab or regular tab.

-   **[Update the Tasks Page Configuration record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/view-tasks-page-configurations.md)**  
Update the Tasks Page Configuration record for a workspace to control what each workspace shows on its Tasks page.
-   **[Monitor tasks in the Tasks page in the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/configure-my-tasks-in-ws.md)**  
Monitor the tasks that are assigned to you and to your groups on the Tasks page in a workspace. The Tasks page groups your work into tabs so that you can track your pending tasks, the items that you created, and the records that you're watching.

**Parent Topic:**[Landing Page Configurations module](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/admin-config-using-grc-common.md)

