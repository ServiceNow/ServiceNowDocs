---
title: Scrum tasks for stories in CWM
description: Extend your agile workflow in CWM by breaking user stories into scrum tasks. This gives your team the granularity needed to estimate effort, distribute work, and track daily progress through a sprint.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/collaborative-work-management/managing-scrum-tasks-for-stories-cwm.html
release: australia
product: Collaborative Work Management
classification: collaborative-work-management
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 5
keywords: [scrum tasks, stories, agile, CWM, sprint, Kanban, Now Assist, ServiceNow Otto, AI generation]
breadcrumb: [Agile in CWM, Use, Collaborative Work Management \(CWM\), Strategic Portfolio Management]
---

# Scrum tasks for stories in CWM

Extend your agile workflow in CWM by breaking user stories into scrum tasks. This gives your team the granularity needed to estimate effort, distribute work, and track daily progress through a sprint.

In CWM, scrum tasks represent the individual units of work that make up a user story. While stories capture a feature or requirement from the user's perspective. Scrum tasks break that story into steps that team members can pick up and complete independently during a sprint. Scrum tasks are always associated with a parent story and aren't a standalone work item on the board.

## Creating scrum tasks

You can create scrum tasks manually or use ServiceNow Otto to generate them based on the story content.

-   **Manual creation**

    After a story is saved, a Scrum Tasks tab is available on the story form. From this tab, you can add tasks by entering a title and any relevant details directly on the story. You can also create scrum tasks for stories inline from the List and Sprint planning views. For more information, see [Add scrum tasks to a story in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/add-scrum-tasks-to-a-story-cwm.md).

    \[Omitted image "cwm-scrum-tasks-add.png"\] Alt text: The Scrum tasks tab on a story form showing the option to add a scrum task from the side panel.

-   **AI-generated scrum tasks**

    ServiceNow Otto can analyze the story description and context to suggest a set of scrum tasks. The **Create with ServiceNow Otto** button on the story form and the inline sparkle button on the **Scrum tasks** tab both trigger generation. You can review the suggestions, regenerate if the results don’t fit the story, and then insert the tasks. AI-generated tasks serve as a starting point and can be edited after they're created. For more information, see [Generate scrum tasks for a story with ServiceNow Otto](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/generate-scrum-tasks-for-stories-cwm.md).


## Scrum tasks on the Kanban board

When a story has one or more scrum tasks, a scrum task indicator icon appears on the story's Kanban card. Selecting the icon opens a side panel that shows the scrum tasks for that story, so team members can view task details without leaving the board.\[Omitted image "cwm-scrum-tasks-kanban-indicator.png"\] Alt text: A Kanban board showing a story card with the scrum task indicator, and the side panel open with the associated scrum tasks listed.

Quick filters on the Kanban board let teams focus on specific sprints, states, or other columns. Multiple filters can be active at the same time, and a counter at the top of the board shows how many filters are currently applied. This makes it easier to track sprint-specific work during daily stand-ups and sprint execution.

## Scrum task considerations and limitations

-   Scrum tasks belong to a parent story and can’t exist independently as standalone work items on the board.
    -   When a story is moved from one sprint to another, the child scrum tasks also move to the new sprint.
    -   You can reorder scrum tasks only within its parent story.
    -   Scrum tasks can't be moved \(drag and drop\) or copied outside its parent story.
-   Scrum tasks can only be created under a parent story.
    -   You can't create a standalone scrum task from the **Add item** side panel.
    -   You can't create a scrum task by selecting **Add card** on the Kanban board. This includes in a Scrum task lane or when only Scrum task is selected in the work item type filter. The message `Scrum tasks can only be created under a story` appears.
    -   To create scrum tasks, open the parent story and use the **Scrum Tasks** tab. For more information, see [Add scrum tasks to a story in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/add-scrum-tasks-to-a-story-cwm.md).
-   Percent complete isn’t rolled up from scrum tasks to the parent story. Percent complete is tracked only for CWM tasks.
-   When a story is imported through Connected work, its associated scrum tasks are brought in automatically along with it. Scrum tasks can’t be imported directly through Connected work.
-   Scrum tasks can’t be assigned to a sprint independently. They inherit the sprint of their parent story. When you change the sprint for a story, all associated scrum tasks move to the new sprint automatically.
-   Scrum tasks aren’t displayed in the Backlog section of the Sprint planning view. They’re shown only in the sprint section.
-   Sprint information can't be edited on a scrum task record.
-   Deleting a scrum task in CWM deletes the underlying record as well.

    **Note:** If your instance is below Australia patch 5, the underlying record is not deleted on deleting the scrum task.

-   You can't add scrum tasks if the scrum task work type is disabled in your ServiceNow instance.
-   You can't add scrum tasks if you have just the Viewer access to the CWM Board.
-   The Scrum task work item type depends on the Story work item type. When you enable Scrum task on a Board, Story is enabled automatically. When you disable Story, Scrum task is also disabled.

    When you upgrade, Story is enabled automatically on existing Boards that have Scrum task enabled without Story.

-   If scrum tasks were previously imported through Connected work before upgrading to v9.0.0. If stories are then imported through Connected work after the upgrade, duplicate scrum tasks may appear on the board. To resolve this, remove the existing configuration for scrum tasks in Connected work for your Board.

-   **[Add scrum tasks to a story in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/add-scrum-tasks-to-a-story-cwm.md)**  
Break down a user story into scrum tasks in Collaborative Work Management \(CWM\) to distribute work across team members and track daily progress during a sprint.
-   **[Generate scrum tasks for a story with ServiceNow Otto](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/generate-scrum-tasks-for-stories-cwm.md)**  
Use ServiceNow Otto to automatically generate scrum tasks for a story in Collaborative Work Management \(CWM\) based on the story's description and context, saving time on manual task breakdown.

**Parent Topic:**[Agile work management in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/agile-in-cwm.md)

**Related topics**  


[Agile work management in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/agile-in-cwm.md)

[Task dependencies and relationships in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/managing-task-dependencies-relationships-cwm.md)

