---
title: Contextual side panel
description: The contextual side panel in CSM Configurable Workspace is built in UI Builder. Re-evaluate why you used the contextual side panel in CSM Agent Workspace, and configure it in CSM Configurable Workspace to meet those needs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/migration-contextual-side-panel.html
release: brazil
topic_type: task
last_updated: "2026-11-13"
reading_time_minutes: 1
breadcrumb: [Migrate Agent Workspace features to CSM/FSM Configurable Workspace, Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Contextual side panel

The contextual side panel in CSM Configurable Workspace is built in UI Builder. Re-evaluate why you used the contextual side panel in CSM Agent Workspace, and configure it in CSM Configurable Workspace to meet those needs.

## Before you begin

Role required: admin

-   Review what agents accessed in the CSM Agent Workspace side panel and identify the information they needed most often. Focus on information that would otherwise take agents out of the workspace.
-   Plan which tabs each record type needs.
-   Decide whether the side panel should be enabled or disabled for specific types of case forms.
-   If you're using a predefined record page, create a record page variant first. You can't add tabs directly to a predefined page. For more information, see [Creating pages and page variants](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/config-csm-ws-create-page-variant.md).

## About this task

The contextual side panel gives agents quick access to tools and information without leaving the record page. It can contain search results, recommended actions, attachments, templates, and tabs that you configure for your organization.

**Procedure**

## Procedure

1.  Navigate to **All** &gt; **Now Experience Framework** &gt; **UI Builder**. On the **Experiences** tab, select **CSM/FSM Configurable Workspace**.

2.  Open the record page that you want to configure, such as the **CSM default record page**.

3.  Select the **Tab sidebar** component in the editor, or locate it in the left navigation menu.

4.  In the **Tabs** section of the configuration panel, select **+ Add** and choose how to build the tab content.

    -   Start from an empty container and build the tab from scratch using components from the component library.
    -   Use a repeater to display a list of items from a related table.
    -   Display related information for a record from other tables.
    -   Add a page collection to extend the tab using content that already exists as a page in UI Builder.
5.  Configure the tab name, the content.

6.  Optional: To rearrange tabs, select a tab in the **Tab sidebar** and drag it to the position you want.

7.  Select **Save**.


## What to do next

To hide specific tabs from the side panel for certain tables, create the **inlineTabExclusion** UX page property. For more information, see [Hide tabs in the contextual side panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/config-csm-ws-side-panel-tabs.md).

