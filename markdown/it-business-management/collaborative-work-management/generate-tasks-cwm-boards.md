---
title: Create CWM tasks or stories from files or open prompts
description: Generate tasks or stories for a Board by describing the work in a natural language prompt or by uploading a document. AI analyzes the input to propose a list of actionable tasks or stories for you to review and select, saving time and manual effort.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/collaborative-work-management/generate-tasks-cwm-boards.html
release: brazil
product: Collaborative Work Management
classification: collaborative-work-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [generate tasks, Collaborative Work Management, ServiceNow Otto, document intelligence]
breadcrumb: [Add tasks to a CWM Board, Manage work using Boards, Use, Collaborative Work Management \(CWM\), Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create CWM tasks or stories from files or open prompts

Generate tasks or stories for a Board by describing the work in a natural language prompt or by uploading a document. AI analyzes the input to propose a list of actionable tasks or stories for you to review and select, saving time and manual effort.

## Before you begin

-   Verify that ServiceNow Otto for Collaborative Work Management \(CWM\), including its prerequisites, is configured on your instance. See [Configure ServiceNow Otto for Collaborative Work Management \(CWM\) \(CWM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/configure-now-assist-for-collaborative-work-management.md).
-   If you attach reference files, each file must be in one of these formats: .doc, .docx, .pdf, .xls, .xlsx, .png, .jpg, or .jpeg. Maximum file size: 10 MB.

Role required: sn\_cwm\_ai.cwm\_ai\_user

## About this task

Turn narrative or semi-structured content, such as meeting notes, brainstorming planning docs, or epic PRDs documents, into a list of actionable tasks or stories on a Board. The actionable work items are identified by AI and mapped to the appropriate CWM fields. The tasks are created with a short description, description, and predefined columns. Unless your content specifies otherwise, generated stories are set to the Draft state and generated CWM tasks to the Open state. Both are set to 4 - Low priority. Generated tasks can include values for standard fields such as priority, state, and start and end dates, even if your Board doesn't show those columns. These values are shown when you review the tasks and saved with each task. If your source content assigns values to tasks using the name of an existing custom column on your Board, such as `Category: UX`, those values are added to that column. New custom columns aren't created.

**Note:** AI-generated tasks are proposals based on the context you provide. Review each task for accuracy and completeness before adding it to the Board.

## Procedure

1.  Navigate to **Workspaces** &gt; **Collaborative Work Management**.

2.  From a Space, select a Board to generate tasks for.

3.  From the Board header, select **Create with Otto**.

4.  Select **Generate tasks**.

    \[Omitted image "cwm-generate-tasks-option.png"\] Alt text: Board header showing the Create with Otto menu with the Generate tasks option.

    The **Generate tasks** dialog opens with two steps: **Provide Context** and **Review Tasks**.

    \[Omitted image "cwm-generate-contextual-tasks.png"\] Alt text: Generate tasks using context or uploaded reference files.

5.  From the **Work item type** list, select the type of record to generate tasks as.

    You can choose **CWM Tasks** or **Stories**. The default is **CWM Tasks** each time you open the dialog. The context to CWM column mapping in the next step depends on this choice.

6.  In the **Context** field, describe the tasks you want to generate.

    Context is required if you don't attach a reference file. You can also provide both.

    **Note:** Only the first 2,000 characters of context are used. For longer content, attach it as a reference file instead.

    For example: `6-month digital transformation to modernize legacy systems, migrate data to the cloud, and redesign the customer portal. Include tasks for change management and stakeholder communication.`

7.  Select **Add file** to attach up to five reference files for AI to analyze.

    **Note:** If a document can't be processed, an error message indicates the issue. Corrupted or password-protected files show a specific error rather than a generic failure message. Other common causes include files that are too large or too complex.

8.  Select **Proceed**.

    To stop processing, select **Cancel** in the progress panel. You return to the **Provide Context** step, and your attached files are kept.

    AI analyzes your context and any attached documents, and the dialog advances to the **Review Tasks** step. If no tasks can be identified from your context or files, a message is displayed and you stay on the **Provide Context** step.

9.  On the **Review Tasks** step, review the tasks to add.

    A banner displays the number of tasks generated. No tasks are selected by default. Custom columns appear in the preview only if at least one generated task has a value for them. You can't edit values in the preview. To change a task, add it to the Board, and then edit it there.

10. Select the tasks to add.

    \[Omitted image "cwm-generate-contextual-tasks-review.png"\] Alt text: Review the generated tasks and select the ones you want to add to your board.

11. Select **Back** to return to the **Provide Context** step.

    Your context text, attached files, and selected documents are retained. You can add or remove files, modify your prompt, or select another work item type and proceed to generate them.

12. Select **Confirm and add**.

    The dialog closes. A banner confirms that task creation is underway in the background and that you will be notified when it's complete.


## Result

A workspace notification confirms the outcome:

-   If all tasks are added successfully, the notification shows the count of records added to your Board.
-   If some tasks are added, the notification shows the count of records imported and indicates that some items were not processed.
-   If task creation fails completely, the notification states that tasks could not be added to the Board.

## What to do next

Open the Board to review the added tasks. Edit individual tasks from the side panel or by inline editing in the grid.

**Parent Topic:**[Add tasks to a CWM Board](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/add-tasks-to-board-in-cwm.md)

