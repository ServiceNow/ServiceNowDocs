---
title: Agent assist
description: Learn about how the CSM Agent Workspace Agent assist functions with CSM Configurable Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/migration-agent-assist.html
release: brazil
topic_type: concept
last_updated: "2026-11-13"
reading_time_minutes: 1
breadcrumb: [Migrate Agent Workspace features to CSM/FSM Configurable Workspace, Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Agent assist

Learn about how the CSM Agent Workspace Agent assist functions with CSM Configurable Workspace.

Agent assist provides agents with automatic search results that show possible solutions for records they open. Configure Agent assist in CSM Configurable Workspace by configuring a record page with a Glide form data source and a Contextual Sidebar. For more information, see [Agent assist Overview](https://developer.servicenow.com/dev.do#!/reference/next-experience/zurich/now-components/sn-agent-assist-uib/overview) on the ServiceNow Developer Site.

For more information about using contextual search for Agent Assist, see [Contextual search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/c_ContextualSearch.md).

Agent assist configuration works in both workspaces and requires minimal customization. However, CSM Configurable Workspace requires you to configure Agent assist through the record page setup.

## Before you verify Agent assist

-   Confirm that Agent assist was configured and active in your CSM Agent Workspace deployment.
-   Agent assist results surface through the Contextual Sidebar component.

## Verify Agent assist after migration

Role required: admin

**Procedure**

1.  Navigate to **All** &gt; **Now Experience Framework** &gt; **UI Builder**. On the **Experiences** tab, select **CSM/FSM Configurable Workspace**.
2.  Open the **CSM default record page** and confirm that it has a Glide form data source configured.
3.  Confirm that the page includes a Contextual Sidebar component.
4.  Open a case record as an agent and verify that search results appear.

To move from Agent assist contextual search to AI Search in Recommended Actions, see [Enable AI search in Recommended Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/migrate-ra-agent-assist.md).

