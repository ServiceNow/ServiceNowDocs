---
title: Create and manage custom work item types in CWM
description: Create custom item types for Boards in Collaborative Work Management, so that you can organize and manage multiple types of tasks from a single location, regardless of the workflow.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/collaborative-work-management/create-custom-work-item-types-in-cwm.html
release: australia
product: Collaborative Work Management
classification: collaborative-work-management
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Manage work using Boards, Use, Collaborative Work Management \(CWM\), Strategic Portfolio Management]
---

# Create and manage custom work item types in CWM

Create custom item types for Boards in Collaborative Work Management, so that you can organize and manage multiple types of tasks from a single location, regardless of the workflow.

## Before you begin

[Create a Board in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/create-boards-in-cwm.md).

Role required: sn\_cwm.cwm\_user

## Procedure

1.  Navigate to **Workspaces** &gt; **Collaborative Work Management**.

2.  Navigate to the Board that you want to add custom tasks to.

3.  From the Board header, select the More actions icon \(\[Omitted image "cwm-icon-more-actions.png"\] Alt text: More actions icon.\) and select **Manage item types**.

4.  From the Default item types section, enable or disable Task or Defect to be available for your Boards.

5.  Enable or disable the agile item types, such as Story and Scrum task, to be available for your Boards.

    Scrum task requires Story. When you enable Scrum task, Story is enabled automatically. When you disable Story, Scrum task is disabled automatically.

    Agile item types are available only when the `sn_cwm.agile_enabled` system property is set to true, which is the default. For more information, see [Properties installed with Collaborative Work Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/properties-installed-with-cwm.md).

6.  From the Custom work item types section, add an item type.

    1.  Select **Add new item type**.

    2.  In the Item type name field, enter a name for the work item type.'

    3.  Select an icon to represent the item type.

    4.  Select the check box to make this item type available for use in the Board.

    5.  Select **+ Add new item type** to repeat adding another item type.

7.  After adding all required work item types, select **Save**.


## What to do next

Add tasks of the new item type to your Board using the More actions menu \(\[Omitted image "cwm-icon-more-actions.png"\] Alt text: More actions icon.\) on the Board header.

**Parent Topic:**[Managing work using Boards in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/cwm-boards.md)

