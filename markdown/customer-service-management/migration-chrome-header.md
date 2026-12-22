---
title: Chrome header settings
description: In CSM Agent Workspace, header preferences are check boxes on the workspace record. In CSM Configurable Workspace, you configure the same settings in JSON using the chrome\_header UX page property.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/migration-chrome-header.html
release: brazil
topic_type: task
last_updated: "2026-11-12"
reading_time_minutes: 1
breadcrumb: [Migrate Agent Workspace features to CSM/FSM Configurable Workspace, Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Chrome header settings

In CSM Agent Workspace, header preferences are check boxes on the workspace record. In CSM Configurable Workspace, you configure the same settings in JSON using the **chrome\_header** UX page property.

## Before you begin

Role required: admin

**Procedure**

## Procedure

1.  Note your CSM Agent Workspace header preferences.

    1.  Navigate to **All** &gt; **Workspace Experience** &gt; **Administration** &gt; **All Workspaces**.

    2.  Open the **Agent Workspace** record.

    3.  Note which of the following check boxes are selected: **Search enabled**, **Notifications enabled**, and **User Preference Controls enabled**.

2.  Navigate to **All**, enter `sys_ux_page_property.LIST`, and press Enter.

3.  Group the records by **Page**.

4.  Under the **CSM/FSM Configurable Workspace** group, open the **chrome\_header** page property record.

5.  In the **Value** field, edit the JSON to match the header preferences that you noted in CSM Agent Workspace.

    The header preferences are in the **privatePage** object.

    |CSM Agent Workspace check box|JSON key|
    |-----------------------------|--------|
    |Search enabled|**searchEnabled**|
    |Notifications enabled|**notificationsEnabled**|
    |User Preference Controls enabled|**userPrefsEnabled**|

    For example:

    ```
    {
      "privatePage": {
        "notificationsEnabled": true,
        "searchEnabled": true,
        "userPrefsEnabled": false,
        ...
      }
    }
    ```

6.  Select **Save**.


