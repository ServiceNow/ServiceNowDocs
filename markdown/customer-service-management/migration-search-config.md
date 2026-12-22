---
title: Global Search
description: Learn about how the CSM Agent Workspace Global Search functions with CSM Configurable Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/migration-search-config.html
release: brazil
topic_type: concept
last_updated: "2026-11-12"
reading_time_minutes: 1
breadcrumb: [Migrate Agent Workspace features to CSM/FSM Configurable Workspace, Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Global Search

Learn about how the CSM Agent Workspace Global Search functions with CSM Configurable Workspace.

Global Search provides users with the ability to search for information within the defined search sources.

Existing search source configurations work in both workspaces with minimal customization. Both workspaces use the same global search settings and search application configuration. What changes is where the workspace links to them: CSM Configurable Workspace uses UX Page Property \[sys\_ux\_page\_property\] records instead of the legacy Workspace \[sys\_aw\_master\_config\] record.

|Legacy table name|UIB table name|
|-----------------|--------------|
|sys\_aw\_master\_config|sys\_ux\_page\_property|

For more information, see [Using AI Search with CSM Configurable Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-config-workspace-ai-search.md).

## Verify global search after migration

Role required: admin

**Procedure**

1.  Navigate to **All** &gt; **Now Experience Framework** &gt; **Experiences** and select **CSM/FSM Configurable Workspace**.
2.  In the **UX Page Properties** related list, open the **globalSearchDataConfigId** property.

    The property value is the sys\_id of the search application configuration that the workspace uses.

3.  Verify that the search sources you had in CSM Agent Workspace are mapped correctly, and add or adjust search sources as needed.

