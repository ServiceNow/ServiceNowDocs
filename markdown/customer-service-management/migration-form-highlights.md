---
title: Highlights
description: Learn how CSM Agent Workspace highlights function with CSM Configurable Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/migration-form-highlights.html
release: brazil
topic_type: concept
last_updated: "2026-10-25"
reading_time_minutes: 1
breadcrumb: [Migrate Agent Workspace features to CSM/FSM Configurable Workspace, Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Highlights

Learn how CSM Agent Workspace highlights function with CSM Configurable Workspace.

Highlights provide background color that visually expresses the status of a highlighted value. The status you choose determines the color highlight.

|Legacy table name|UIB table name|
|-----------------|--------------|
|sys\_highlighted\_value|sys\_highlighted\_value sys\_ux\_highlighted\_value\_config sys\_ux\_m2m\_highlighted\_value\_config|

To migrate your highlights, add an extra step in the custom highlighted values to CSM Configurable Workspace.

An additional highlighted value configuration is provided out of box, CSM/FSM Configurable Workspace Highlighted Values Config.

This configuration record doesn't include your existing CSM Agent Workspace highlighted value records. You must link them manually.

-   Highlighted values must be added to a highlighted value configuration to appear in CSM Configurable Workspace.

For more information, see [Set up a highlighted value](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/config-csm-config-ws-highlight-value.md).

## Link highlighted values to CSM Configurable Workspace

Role required: admin

**Procedure**

1.  Navigate to **All** &gt; **Workspace Experience** &gt; **Administration** &gt; **Highlighted Values** to view your existing highlighted value records, and identify the table that each one applies to, such as Case \[sn\_customerservice\_case\].
2.  In the application picker, switch to the **CRM Workspace Foundation** application scope.
3.  Navigate to **All** &gt; **Now Experience Framework** &gt; **Configuration Settings** &gt; **UX Highlighted Value Configurations**.
4.  Open the **CSM/FSM Configurable Workspace Highlighted Values Config** record.
5.  In the **Highlighted Values** related list, select **Edit**.
6.  Add a filter condition for the table, such as **Table** **starts with** `sn_customerservice_case`, and select **Run filter**.
7.  Select the highlighted values that you want to include and move them to the **Highlighted Values List**.
8.  Select **Save**.
9.  Repeat these steps for each additional table whose highlighted values you need to migrate.

