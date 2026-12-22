---
title: Configure list control settings for the list editor
description: Configure the list control settings that determine how users edit records in the list editor.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/list-administration/t\_ConfigListEditorControlSettings.html
release: brazil
product: List Administration
classification: list-administration
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [List editor, Administer, List administration, Forms, fields, and lists, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Configure list control settings for the list editor

Configure the list control settings that determine how users edit records in the list editor.

## Before you begin

Role required: personalize\_control

## About this task

[List control settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/list-administration/t_ConfigureListControls.md) customize the behavior of list functions for a table.

## Procedure

1.  Navigate to a list view for the desired table.

2.  Select and hold \(or right-click\) any column heading and select **Configure** &gt; **List Control**.

3.  On the List Control form, select the desired settings.

<table id="table_zjz_rll_v4"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

List edit type

</td><td>

Ability for the user to edit values directly in individual cells in a list. The options are: -   **Save immediately \(cell edit mode\):** enables cell editing. The entire row is saved when the user enters a new value.
-   **Save data by rows:** enables cell editing. The row is saved only when the user navigates away from the row or selects the **Save** icon \(\[Omitted image "IconSave.png"\] Alt text: Save icon\). This mode allows the user to modify multiple values before saving a record.
-   **Disable list editing:** prevents users from editing cells in the list.
 This field is available for standard lists only.

</td></tr><tr><td>

List edit insert row

</td><td>

Ability for a user to create records in list view. When it is enabled, an empty row appears at the bottom of the list.\[Omitted image "InsertANewRow.png"\] Alt text: Insert a new row

 This field is available for standard lists only.

</td></tr></tbody>
</table>4.  Select **Update**.


