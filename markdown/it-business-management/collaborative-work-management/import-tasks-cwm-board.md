---
title: Import existing tasks into a CWM Board
description: Bring existing work from a spreadsheet or document into a CWM Board. Column mapping is generated automatically. Review the mapping, preview the result, and confirm the import.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/collaborative-work-management/import-tasks-cwm-board.html
release: brazil
product: Collaborative Work Management
classification: collaborative-work-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Import tasks using ServiceNow Otto, Manage work using Boards, Use, Collaborative Work Management \(CWM\), Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Import existing tasks into a CWM Board

Bring existing work from a spreadsheet or document into a CWM Board. Column mapping is generated automatically. Review the mapping, preview the result, and confirm the import.

## Before you begin

-   Prepare a source file that meets these conditions:
    -   One of these file types: .doc, .docx, .pdf, .xls, .xlsx, .png, .jpg, or .jpeg.
    -   10 MB or less.
    -   A maximum of 100 rows and 50 columns of task data.
    -   Includes a column that contains a task title or name, used as the short description during import.
    -   For Excel files \(.xls or .xlsx\): place the column names in the first row. AI treats the first row as the header row.
    -   If your file contains dates, the dates must match the format set in the `glide.sys.date_format` system property. Dates in other formats are silently left blank after import. For example, if the format set in the property is DD/MM/YYYY, then the dates in the import file must be in this format to be considered.
    -   When you import CWM tasks, the start date of each task must be on or before its end date. If a start date is later than the end date, the end date is left blank after import.
    -   If your file contains reference values, such as names in an **Assigned to** column, each value must match the display name of an existing record. For example, enter a user's full name. Values that don't match are left blank after import.
-   Verify that ServiceNow Otto for Collaborative Work Management \(CWM\), including its prerequisites, is configured on your instance. See [Configure ServiceNow Otto for Collaborative Work Management \(CWM\) \(CWM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/configure-now-assist-for-collaborative-work-management.md).
-   Verify that the CWM file import skill and ServiceNow AI lens skills are active in the instance.

Role required: sn\_cwm\_ai.cwm\_ai\_user and lens\_user

## Procedure

1.  Navigate to **Workspaces** &gt; **Collaborative Work Management**.

2.  From a Space, select a Board to import tasks into.

3.  From the Board header, select **Create with Otto**, and then select **Import tasks**.

    \[Omitted image "cwm-generate-tasks-option.png"\] Alt text: Board header showing the Create with Otto menu with the Import tasks option.

4.  From the **Work item type** list, select the type of record to import tasks as.

    You can choose **CWM Tasks** or **Stories**. The source to CWM column mapping in the next step depends on this choice.

5.  Upload your file by dragging it onto the upload area or by selecting **Select file**.

    The file is processed and the wizard advances to the **Field mapping** step automatically.

    \[Omitted image "cwm-import-upload-file.png"\] Alt text: Upload file step with AI scanning the uploaded file.

6.  On the **Field mapping** step, review the proposed mapping.

    \[Omitted image "cwm-import-ai-column-mapping.png"\] Alt text: Field mapping step showing AI column mapping recommendation.

    For each source column, a target column on your Board is suggested. Adjust the mapping in any of these ways:

    -   To map a source column to a different existing column, select a value from the target list. The suggested column is listed under **AI recommendation**, and the other columns are listed under **Existing columns**.
    -   To add a custom column on your Board, select **Add as custom column**, and then choose the column type: **Short Text**, **Long Text**, **Dropdown**, **Label**, **Date**, **Number**, **People**, **True/False**, or **URL**. When you map to an existing column, its type is shown and can't be changed.
    -   To return a source column to its suggested mapping, select **Reset to default ServiceNow Otto mapping** for that column.
    The Short description column is required. Each source column must map to a different target column, and each custom column that you add needs a name and a type. Until all of these conditions are met, **Preview tasks** isn't available.

    **Note:** If you select **Back** on this step, your uploaded file and any mapping changes are discarded. To continue, upload the file again.

7.  Select **Preview tasks**.

8.  On the **Preview board** step, review the tasks to import.

    Select all tasks at once or select the tasks to import.

    The preview shows only the columns that you mapped. You can't edit values in the preview. To change a task, edit it on the Board after the import.

    To change the mapping, select **Back to mapping**. Your mapping is kept, but your task selection is cleared.

    \[Omitted image "cwm-import-preview-tasks.png"\] Alt text: Preview board step showing tasks to be imported.

9.  Select **Confirm and Import**.

10. If you added any custom columns during the import, enable their display on the Board using the Personalize side panel and save the view.

    For more information on personalizing columns, see [Personalize List, Gantt and Kanban display for CWM Boards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/personalize-cwm-board-views.md).


## Result

The wizard closes and the import runs in the background. A workspace notification confirms the outcome:

-   If all tasks import successfully, the notification shows the count of records added to your Board.
-   If some tasks import, the notification shows the count of records imported and indicates that some items were not processed.

If you imported stories, Story is enabled as a work item type on the Board if it wasn't already, so you can filter the Board by stories.

## What to do next

Open the Board to verify the imported records. Edit individual records from the side panel or by inline editing in the grid.

