---
title: UI Action Bar
description: Learn how the CSM Agent Workspace UI Actions component functions with CSM Configurable Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/migration-form-ui-actions.html
release: brazil
topic_type: concept
last_updated: "2026-10-25"
reading_time_minutes: 1
breadcrumb: [Migrate Agent Workspace features to CSM/FSM Configurable Workspace, Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# UI Action Bar

Learn how the CSM Agent Workspace UI Actions component functions with CSM Configurable Workspace.

UI actions include custom buttons, menu items, and limiting access to forms based on user role. The UI Action Bar component replaces the UI Actions component in CSM Agent Workspace.

UI actions are the buttons that agents use to act on a record, such as **Assign to me**, **Propose solution**, and any custom buttons that your organization built. UI actions don't appear in CSM Configurable Workspace automatically.

|Legacy table name|UIB table name|
|-----------------|--------------|
|sys\_ui\_action|sys\_ux\_form\_action|

To show an existing UI action in CSM Configurable Workspace, select the **Format for Configurable Workspace** check box on the UI action record, as described in [Make UI actions available in CSM Configurable Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/migration-form-ui-actions.md). To add a custom action that's specific to the workspace, such as one that updates record fields or navigates to a related record, create a form action in **All** &gt; **Now Experience Framework** &gt; **Declarative Actions** &gt; **Form Actions**.

For more information, see [Set up a form action in CSM Configurable Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/config-csm-config-ws-form-action.md).

## Before you migrate UI actions

-   Focus on the UI actions that agents use, not system administrator actions.
-   Use the base system UI actions before you create custom ones, and question the value of each custom UI action.
-   For custom UI actions, check that scripts use workspace-compatible code.

## Make UI actions available in CSM Configurable Workspace

Role required: admin

**Procedure**

1.  Navigate to **All** &gt; **System UI** &gt; **UI Actions**.
2.  Filter by the table that you want to review, such as Case \[sn\_customerservice\_case\].
3.  Check which UI actions each agent group needs, based on the goals and KPIs that you defined in your migration plan.
4.  Open a UI action record that agents need.
5.  Select the **Format for Configurable Workspace** check box.
6.  Select **Save**.
7.  Repeat these steps for each UI action and each table that your agents use.

