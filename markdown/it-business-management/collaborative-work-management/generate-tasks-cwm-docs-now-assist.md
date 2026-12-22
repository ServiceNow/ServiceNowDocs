---
title: Generate tasks from Docs in Collaborative Work Management \(CWM\)
description: Use the generative AI capabilities of ServiceNow Otto to create tasks from the content of your Docs and help you add them to the required Board in CWM workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/collaborative-work-management/generate-tasks-cwm-docs-now-assist.html
release: brazil
product: Collaborative Work Management
classification: collaborative-work-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Add tasks to a CWM Board, Manage work using Boards, Use, Collaborative Work Management \(CWM\), Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Generate tasks from Docs in Collaborative Work Management \(CWM\)

Use the generative AI capabilities of ServiceNow Otto to create tasks from the content of your Docs and help you add them to the required Board in CWM workspace.

## Before you begin

[Create a Doc in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/create-a-doc-in-cwm.md)

A Doc page with at least 150 characters of text. Only text counts toward this minimum, so images and other non-text content aren't included.

Permission to create tasks, and write access to the Board that you add the tasks to.

Role required: sn\_cwm\_ai.cwm\_ai\_user and now\_assist\_panel\_user

## About this task

## Procedure

1.  Navigate to **Workspaces** &gt; **Collaborative Work Management**.

2.  From the Spaces menu, navigate to the Space where your Doc is located and open it.

    \[Omitted image "cwm-spaces-navigation-doc.png"\] Alt text: Spaces menu in CWM.

3.  From the header of the Doc, select **Create Tasks**.

    The ServiceNow Otto panel opens up. ServiceNow Otto generates recommendations for tasks based on the information on your Doc page. So, to experience an easier interaction within the panel, you can pin it.

4.  Review the task recommendations, and select one of these options:

    -   **Regenerate**: Generate a new set of task recommendations.
    -   **Copy**: Copy the task recommendations.
    -   **Modify**: Change specific tasks. Select **Combine**, **Split**, **Rephrase**, or **Remove**, and then enter the tasks to change, for example, `Task2 and Task3`.
5.  When you’re satisfied with the recommendations, select **Add to board**.

    You can modify the tasks up to five times. After that, ServiceNow Otto asks whether you want to create the tasks instead.

6.  Select the Space of the CWM Board to which you want to add these tasks to.

    Only Spaces that you have write access to are listed. Your personal Space is listed as **My Space**.

7.  Select the Board to add these tasks to.

    ServiceNow Otto adds all the generated task recommendations to the selected Board. You can navigate to the Board through the link provided in the ServiceNow Otto message to review them.

    **Note:** If the Space you selected in Step 6 has just one Board, then you won't be asked to select a Board. The tasks are added to the Board directly. If the Space has no Board, a Board named after the title of your Doc page is created in the Space, and the tasks are added to it.

    \[Omitted image "cwm-task-generation-now-assist.png"\] Alt text: Automatic task generation from CWM Docs using ServiceNow Otto for CWM.


**Parent Topic:**[Add tasks to a CWM Board](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/add-tasks-to-board-in-cwm.md)

