---
title: Update the Tasks Page Configuration record
description: Update the Tasks Page Configuration record for a workspace to control what each workspace shows on its Tasks page.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/view-tasks-page-configurations.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: task
last_updated: "2026-11-27"
reading_time_minutes: 4
breadcrumb: [Tasks Page Configuration module, Landing Page Configurations module, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Update the Tasks Page Configuration record

Update the Tasks Page Configuration record for a workspace to control what each workspace shows on its Tasks page.

## Before you begin

Roles required: sn\_grc.admin, sn\_grc\_workspace.task\_admin

## About this task

The Tasks Page Configuration record displays the configurations that an end user can view in the My Tasks landing page in each workspace. GRC administrators can configure the tasks that the workspace users can view in the workspace. The following tabs are used to configure the tasks and they are provided by default for each workspace:

-   My pending tasks
-   My group's tasks
-   My items
-   Watchlist
-   Confidential records

For detailed description of the tabs that are configured by default, see [Default tabs on the Tasks page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/task-page-config-module.md).

State filters or second-level filters are available for the My pending tasks, My group's tasks, My items, and Watchlist tabs.

## Procedure

1.  Navigate to **All** &gt; **GRC Landing Page Configurations** &gt; **Tasks Page Configuration**.

    The module lists a separate configuration record for each of the following workspaces:

    -   Audit Workspace
    -   Compliance Workspace
    -   Operational Resilience Workspace
    -   Privacy Workspace
    -   Risk Workspace
    -   Risk Portal
    -   Vendor Management Workspace
2.  Select the record for the workspace that you're configuring.

3.  In the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the configuration record.|
    |Description|Description of the configuration record.|
    |Workspace title|Heading of the Tasks page in the workspace. This field is mandatory and end users see this value.|

4.  Select **Update**.

5.  Update a tab.

    1.  From the Tab Configurations related list, open the tab that you want to update.

    2.  In the form, fill in the fields.

<table id="table_on5_gnm_wsb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Tab name

</td><td>

Name of the tab as it appears on the Tasks page.**Note:** Each tab name must be unique within the Tasks Page Configuration record.

</td></tr><tr><td>

Order

</td><td>

Position of the tab on the Tasks page. Tabs that have the same value appear in alphabetical order.

</td></tr><tr><td>

Display tab

</td><td>

Option to display the tab on the Tasks page. When this option is cleared, the tab is hidden from the Tasks page and its configuration is retained.

</td></tr><tr><td>

Enable group selection

</td><td>

Option to let users group the records in the tab. When this option is selected, the **Select group fields** field becomes available on each applicable table of the tab.

</td></tr></tbody>
</table>        **Note:** For each tab, the Tab Configurations related list displays a **Tab constant** column. The column shows a read-only identifier that is set from the tab name when you submit the record.

    3.  Select **Update**.

6.  Define the records that the tab displays.

    A tab displays no records until it has at least one applicable table.

    1.  From the Applicable tables related list, open the applicable table record that you want to update.

    2.  In the form, fill in the fields.

        |Field|Description|
        |-----|-----------|
        |Name|Name of the applicable table configuration.|
        |Table|Table whose records the tab displays.|
        |Table filter|Conditions that a record must match to appear in the tab. This condition always applies, whichever state filter the user selects.|
        |Select columns|Columns that the tab displays for the records from this table.|
        |Select group fields|Fields that users can group the records by. This field appears when the **Enable group selection** option is selected for the tab.|

7.  For each applicable table, define which records appear under each state filter.

    A tab that has several applicable tables needs a state mapping for each table, because the same state can require a different condition on each table.

    1.  From the Map states related list of the applicable table record, open a state mapping.

    2.  In the form, fill in the fields.

        |Field|Description|
        |-----|-----------|
        |Related table|Applicable table that the state mapping belongs to.|
        |Table|Table whose records the condition applies to. The value is set from the applicable table.|
        |Task page state|State filter on the Tasks page that this mapping applies to.|
        |Condition|Conditions that a record must match to appear under this state filter. This condition applies in addition to the **Table filter** of the applicable table, and only when the user selects that state filter.|
        |Overridden label|Label that the state filter has on the Tasks page. Set this label in the **Applicable states** related list of the tab.|

    3.  Select **Update**.

8.  Define the state filters that the tab offers.

    1.  From the Applicable states related list of the tab, open a state.

    2.  In the form, fill in the fields.

        |Field|Description|
        |-----|-----------|
        |State|State filter that the tab offers.|
        |Overridden label|Label that the state filter has on the Tasks page. This field the only place where you set the label of a state filter.|

        **Note:** A state that is mapped on an applicable table but isn't added to the Applicable states related list doesn't appear as a filter on the Tasks page.


## Result

The tab appears on the Tasks page in the workspace when the **Display tab** option is selected for it.

## What to do next

To add more tabs to the Tasks page, select **New** in the Tab Configurations related list and complete the same sequence that you follow to update a tab.

**Parent Topic:**[Tasks Page Configuration module](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/task-page-config-module.md)

**Related topics**  


[Monitor tasks in the Tasks page in the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/configure-my-tasks-in-ws.md)

