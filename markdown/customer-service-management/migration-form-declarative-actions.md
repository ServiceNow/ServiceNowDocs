---
title: Declarative actions
description: Learn how the CSM Agent Workspace declarative actions function with CSM Configurable Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/migration-form-declarative-actions.html
release: brazil
topic_type: concept
last_updated: "2026-11-12"
reading_time_minutes: 1
breadcrumb: [Migrate Agent Workspace features to CSM/FSM Configurable Workspace, Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Declarative actions

Learn how the CSM Agent Workspace declarative actions function with CSM Configurable Workspace.

Declarative actions add custom functionality to your CSM Agent Workspace forms, fields, lists, and related lists without writing custom scripts or learning APIs. Declarative actions include: form and list actions, related list actions, and field decorators.

<table id="table_lby_n12_jqb"><thead><tr><th>

Legacy table name

</th><th>

UIB table name

</th></tr></thead><tbody><tr><td>

Action Assignment\[sys\_declarative\_action\_assignment\]

</td><td>

Action Assignment \[sys\_declarative\_action\_assignment\]

 UX Add-on Event Mapping \[sys\_ux\_addon\_event\_mapping\]

</td></tr></tbody>
</table>To migrate a declarative action, convert your custom declarative actions to the UXF Client Action type, and then define the corresponding add-on event mapping. For more information, see the following topics:

-   [Customizing your workspace with declarative actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/declarative-actions-landing.md)
-   [Declarative actions glossary](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/declarative-actions-glossary.md)

## Before you migrate declarative actions

-   Review all custom declarative actions in CSM Agent Workspace.

## Convert and map declarative actions

Role required: admin

**Procedure**

1.  Navigate to **All** &gt; **Now Experience Framework** &gt; **Declarative Actions**, select the module for the action type, such as **Form Actions**, **List Actions**, or **Related List Actions**, and open the custom declarative action that you want to migrate.
2.  In the **Implemented as** field, select **UXF Client Action**.
3.  Navigate to **All**, enter `sys_ux_addon_event_mapping.LIST`, and press Enter.
4.  Select **New**, and create an add-on event mapping record. Enter an **Event Mapping Name**. In the **Source Declarative Action** field, select the declarative action, and in the **Target Event** field, select the event that the action triggers.
5.  Select **Submit**.
6.  Repeat these steps for each custom declarative action that you need to migrate.

**Related topics**  


[Manage actions in UI Builder pages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/work-events.md)

[Bind an event to a declarative action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/bind-event-declarative-action.md)

