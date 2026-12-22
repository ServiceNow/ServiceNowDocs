---
title: New Record menu
description: The New Record menu approach used in CSM Agent Workspace doesn't exist in CSM Configurable Workspace. Rebuild the menu using the chrome\_tab UX page property.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/migration-new-record-menu.html
release: brazil
topic_type: task
last_updated: "2026-11-13"
reading_time_minutes: 2
breadcrumb: [Migrate Agent Workspace features to CSM/FSM Configurable Workspace, Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# New Record menu

The New Record menu approach used in CSM Agent Workspace doesn't exist in CSM Configurable Workspace. Rebuild the menu using the **chrome\_tab** UX page property.

## Before you begin

Role required: admin

## About this task

The New Record menu is the **+** button that agents use to create cases, interactions, or other records. In the base system, the menu includes a button that creates an interaction record. Rebuilding the menu is also an opportunity to simplify it. Consider the following when you decide what to include:

-   Use Interaction as the entry point for case creation. This captures initial triage information separately and allows first-time resolutions that don't need a follow-up record such as a case, incident, or request.
-   Include only the tables that agents use most frequently, typically Case and Interaction.
-   Create accounts and contacts in a single source of truth, typically your CRM system, rather than from the New Record menu.
-   Users must have create access to a table for its button to appear in their New Record menu.

**Procedure**

## Procedure

1.  Review your existing New Record menu and decide which buttons your agents need.

    1.  Navigate to **All**, enter `sys_aw_new_menu_item.LIST`, and press Enter.

    2.  Decide which buttons your agents need.

2.  Navigate to **All** &gt; **Now Experience Framework** &gt; **Experiences**.

3.  Select **CSM/FSM Configurable Workspace**.

4.  In the **UX Page Properties** related list, open the **chrome\_tab** property.

5.  In the **Value** field, locate the **newTabMenu** array.

    You can add, change, or delete buttons in this array.

6.  Add a JSON object to the array for each button that you want to create.

    ```
    {
      "label": {
        "translatable": true,
        "message": "Label shown on the button"
      },
      "routeInfo": {
        "route": "record",
        "fields": {
          "table": "target_table_name",
          "sysId": "-1"
        },
        "multiInstField": "sysId"
      },
      "condition": {
        "tableDescription": {
          "table": "target_table_name",
          "canCreate": true
        }
      }
    }
    ```

    Set **translatable** to a Boolean value, `true` or `false`, without quotation marks. A **sysId** value of `-1` creates a new record on the target table.

    The **condition** object is optional. With **canCreate** set to `true`, the button appears only for users who can create records on the target table. The base system **New Interaction** button uses this condition.

    Separate each object from the next with a comma so that the array stays valid.

7.  Select **Save**.


## Example

The following JSON object adds a **New Case** button.

```
{
  "label": { "translatable": true, "message": "New Case" },
  "routeInfo": {
    "route": "record",
    "fields": {
      "table": "sn_customerservice_case",
      "sysId": "-1"
    },
    "multiInstField": "sysId"
  },
  "condition": {
    "tableDescription": { "table": "sn_customerservice_case", "canCreate": true }
  }
}
```

**Related topics**  


[Configuring New Record Menu in UI Builder / Newer Experiences \(KB1112526\)](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB1112526)

