---
title: Form headers
description: Learn how CSM Agent Workspace form headers function with CSM Configurable Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/migration-form-headers.html
release: brazil
topic_type: concept
last_updated: "2026-10-25"
reading_time_minutes: 1
breadcrumb: [Migrate Agent Workspace features to CSM/FSM Configurable Workspace, Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Form headers

Learn how CSM Agent Workspace form headers function with CSM Configurable Workspace.

Form headers provide an overview of the record.

Form headers provide a quick glance of case, account, or contact information. Because CSM Agent Workspace and CSM Configurable Workspace share the same form header tables, you don't need to recreate your existing records. Link them to the CSM Configurable Workspace configuration instead.

**Note:** Any change to a form header record affects both CSM Agent Workspace and CSM Configurable Workspace.

|Legacy table name|UIB table name|
|-----------------|--------------|
|sys\_aw\_form\_header|sys\_aw\_form\_header sys\_ux\_header\_config sys\_ux\_m2m\_workspace\_header\_ux\_header\_config|

To migrate your CSM Agent Workspace form header to CSM Configurable Workspace, add an additional step in custom form headers to the CSM Configurable Workspace form header setup.

-   An additional form header configuration is provided out of box, CSM/FSM Configurable Workspace Header Config.

To create a new form header for CSM Configurable Workspace, or for more information, see [Set up a form header in CSM Configurable Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/config-csm-config-ws-form-header.md).

## Before you migrate form headers

To see all existing form headers, navigate to **All** &gt; **Workspace Experience** &gt; **Forms** &gt; **Workspace Form Headers**. Use this list as your migration checklist, and keep only the form headers that agents in each persona need, aligned with your business process and the goals and KPIs in your migration plan.

-   Review the existing headers in the base system first to understand whether they need updating before you migrate them.
-   Don't leave header fields empty. Choose fields that agents can access and that contain critical information to highlight at a glance.
-   Headers and subheaders are optional.
-   If an existing header needs updates, configure that header instead of creating a new one.

## Link form headers to CSM Configurable Workspace

Role required: admin

**Procedure**

1.  Navigate to **All** &gt; **Now Experience Framework** &gt; **Configuration Settings** &gt; **UX Header Configurations**.
2.  Open the **CSM/FSM Configurable Workspace Header Config** record.
3.  In the **UX Form Headers** related list, select **Edit**.

    If the related list doesn't appear, configure the form to display it.

4.  Move the form headers that you want to add from the left column to the right column.
5.  Select **Save**.

