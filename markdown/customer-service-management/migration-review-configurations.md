---
title: Review existing CSM Agent Workspace configurations
description: Before you start migrating, record your current CSM Agent Workspace configurations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/migration-review-configurations.html
release: brazil
topic_type: task
last_updated: "2026-10-25"
reading_time_minutes: 1
breadcrumb: [Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Review existing CSM Agent Workspace configurations

Before you start migrating, record your current CSM Agent Workspace configurations.

## Before you begin

Role required: admin

## About this task

Review each area of your CSM Agent Workspace configuration. As you review, note the following:

-   Custom scripts attached to configurations.
-   The agent groups that use each configuration.

**Procedure**

## Procedure

1.  To view your highlighted value records, navigate to **All** &gt; **Workspace Experience** &gt; **Administration** &gt; **Highlighted Values**.

2.  To view your landing pages, navigate to **All** &gt; **Workspace Experience** &gt; **Administration** &gt; **All Workspaces**, open the **Agent Workspace** record, and go to the **Landing Pages** related list.

3.  To view your UI actions, navigate to **All** &gt; **System UI** &gt; **UI Actions** and filter by the tables your agents use.

4.  To view your ribbon settings, navigate to **All** &gt; **Workspace Experience** &gt; **Forms** &gt; **Workspace Ribbon Settings**.

5.  To view your form headers, navigate to **All** &gt; **Workspace Experience** &gt; **Forms** &gt; **Workspace Form Headers**.

6.  To note your chrome header settings, navigate to **All** &gt; **Workspace Experience** &gt; **Administration** &gt; **All Workspaces**, open the **Agent Workspace** record, and note whether the **Search enabled**, **Notifications enabled**, and **User Preference Controls enabled** check boxes are selected.

7.  To note your custom client scripts, navigate to **All** &gt; **System Definition** &gt; **Client Scripts** and filter by the tables your agents use.

    Pay particular attention to scripts that manipulate the DOM. These scripts don't work in CSM Configurable Workspace.

8.  To view your New Record menu, navigate to **All**, enter `sys_aw_new_menu_item.LIST`, and press Enter.

9.  To view your lists and list categories, navigate to **All**, enter `sys_aw_list_category.LIST` or `sys_aw_list.LIST`, and press Enter.

10. To view your UI policies, navigate to **All** &gt; **System UI** &gt; **UI Policies** and filter by the tables your agents use.

11. To view your contextual side panel configuration, navigate to **All** &gt; **Workspace Experience** &gt; **Actions &amp; Components** &gt; **Contextual Side Panel**.

12. To view your workspace modules, navigate to **All** &gt; **Workspace Experience** &gt; **Administration** &gt; **All Workspaces**, open the **Agent Workspace** record, and go to the **Workspace Modules** related list.

13. Sort each item that you reviewed into one of three groups: configurations that work in both workspaces, configurations that need to be migrated or customized, and configurations that aren't supported.

    To see the action required for each configuration, see [Plan the migration from CSM Agent Workspace to CSM Configurable Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/migration-plan.md).


