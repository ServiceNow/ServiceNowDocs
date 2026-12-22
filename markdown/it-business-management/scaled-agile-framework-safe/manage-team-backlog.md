---
title: Manage your team backlog
description: Manage, evaluate, prioritize, and sequence stories in your team backlog.Perform sprint planning by evaluating stories in the backlog, selecting stories for the sprint, and estimating work effort for the stories.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/scaled-agile-framework-safe/manage-team-backlog.html
release: brazil
product: Scaled Agile Framework \(SAFe\)
classification: scaled-agile-framework-safe
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [SAFe Board — Team level, Essential SAFe, Scaled Agile Framework \(SAFe\), Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
solution_area: IT
solution_area_id: SOLU055
---

# Manage your team backlog

Manage, evaluate, prioritize, and sequence stories in your team backlog.

## Before you begin

-   Program, to which the team belongs, must contain an active program increment.
-   The tab displays only the sprints of the current program increment.

Role required: scrum\_product\_owner, scrum\_master, safe\_product\_owner, or safe\_scrum\_master

## Procedure

1.  Navigate to **All** &gt; **Scaled Agile Framework \(SAFe\)** &gt; **SAFe Board**.

2.  From the choice list at the top-left corner, select the level as **Team**.

3.  Select the **Backlog** tab.

4.  To add a story to the backlog.

    1.  Click **Create Story**.

    2.  Specify the required details in the story form.

    3.  Click **Submit**.

        The story appears at the bottom of the backlog.

5.  To add a story to the backlog and simultaneously decide its order of implementation, perform these steps.

    1.  Select a story in the backlog.

    2.  Click **Create Story**.

    3.  Specify the required details in the story form and click **Submit**.

        The story is created beneath the story that was selected in the backlog.

6.  The **Records by SAFe feature** section lists features that the records of the backlog belong to.

    Select a feature. Only records that belong to this feature appear.

7.  To open the triage board of a specific task type \(such as problems or defects\), view the total numbers of records in the triage boards of all task types, edit the filter definition of a triage board, or create another triage definition, click **Triage Board**.

    **Note:** **Triage Board** link is displayed only when the Agile — Scaled Agile Framework — Unified Backlog plugin \(com.snc.sdlc.safe.multi\_task\) is installed.

8.  To view records in a standard platform list, click the icon to view records in a standard list \(\[Omitted image "viewstandardlist.png"\] Alt text: Icon used to view records in a standard list\).

9.  To personalize columns in a list, click the Personalize icon.

10. To move a triaged record from the **Backlog** tab to Triage Board.

    1.  Open the record in a form.
    2.  Click the **Move back to triage board** related link.
11. Use either of the following options to arrange stories that are not assigned to any sprint.

    |Action|Description|
    |------|-----------|
    |**Using the drag feature**|This option can be used to move stories within the backlog, move stories from the backlog to any sprint, or move stories from one sprint to another. Point to a story in the backlog and drag it to the required location.|
    |**Using the keyboard**|This option can be used to move stories only within a backlog or a sprint. See [Arrange stories using the keyboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/agile-development/arrange-stories.md).|

12. To perform an action on a set of stories.

    -   Select the required stories.
    -   Click \[Omitted image "ellipsis.png"\] Alt text: Icon used to perform a single action on multiple stories and select any of the following options:
    |Option|Description|
    |------|-----------|
    |**Move to top**|Stories are placed at the top of the sprint.|
    |**Move to bottom**|Stories are placed at the bottom of the sprint.|
    |**Feature**|From the SAFe Features list, select the feature to which the stories belong.|
    |**Sprint**|From the Sprints list, select the sprint in which the stories are scheduled for completion.|
    |**SAFe Team**|From the Groups list, select the team to which you want to assign the stories.|


**Parent Topic:**[SAFe Board — Team level](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/scaled-agile-framework-safe/team-level-tabs.md)

## Perform sprint planning

Perform sprint planning by evaluating stories in the backlog, selecting stories for the sprint, and estimating work effort for the stories.

### Before you begin

Role required: safe\_scrum\_master, safe\_art\_user, or safe\_admin

The tab displays only the sprints of the current program increment.

### About this task

In SAFe, the main portion of sprint planning occurs during the Big Room Planning process. The team backlog and the sprint planning portion of it is designed for refinement sessions. The overall plan of each sprint of a program increment already exists. However, the team still has sprint planning sessions every two weeks to add any missing stories and adjust the initial plan.

### Procedure

1.  Navigate to **All** &gt; **Scaled Agile Framework \(SAFe\)** &gt; **SAFe Board**.

2.  From the choice list at the top left corner, select the level as **Team**.

3.  Select the **Backlog** tab.

4.  To add a story to the sprint and simultaneously decide its order of implementation, perform these steps:

    1.  Point to a story in the sprint.

    2.  Click **Create Story**.

    3.  Specify the required details in the story form and click **Submit**.

        The story is created beneath the story that was selected in the backlog or a sprint.

5.  To personalize columns in a list, click the Personalize icon.

6.  To start a sprint, click **Start** that appears at right corner of the first or top sprint.

    You can start a sprint only when its program increment is current. A team can have only one current sprint at a time, so complete the current sprint before you start the next one.

7.  To complete a sprint, click **Complete Sprint** that appears at right corner of the first or top sprint.

    A dialog box appears indicating the number of completed and incomplete stories in the sprint. Move incomplete stories, if any, to the backlog or a future sprint. Click **Complete**.


