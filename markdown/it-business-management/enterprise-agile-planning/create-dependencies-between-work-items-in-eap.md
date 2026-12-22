---
title: Create and manage dependencies between work items in EAP
description: Draw work item dependencies in real-time across teams and iterations and visually analyze them while you collaborate using the Planning board in Enterprise Agile Planning.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/enterprise-agile-planning/create-dependencies-between-work-items-in-eap.html
release: brazil
product: Enterprise Agile Planning
classification: enterprise-agile-planning
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Work item dependencies in EAP, Perform PI planning, Use, Enterprise Agile Planning, Strategic Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create and manage dependencies between work items in EAP

Draw work item dependencies in real-time across teams and iterations and visually analyze them while you collaborate using the Planning board in Enterprise Agile Planning.

## Before you begin

Role required: sn\_apw\_advanced.eap\_user

## About this task

This task is explained using stories in an Agile Release Train \(ART\) as an example, which has Planning Interval \(PI\) as its calendar. The same guidance applies to creating, updating, and deleting dependencies for work items of an Agile Team, Solution Train, or Portfolio.

-   A story that has a dependency on it by another story is called a prerequisite story.
-   A story that is dependent on another story is called the dependent story.

## Procedure

1.  Navigate to **Workspaces** &gt; **Strategic Planning Workspace** &gt; **Enterprise Agile Planning**.

2.  From the Agile structure section of the left navigation panel, choose your EAP team.

3.  Identify stories that have dependencies, and use the interactive functionality of the Planning board to draw dependency lines between them.

    1.  On the dependent story card, click the Add dependency line icon \(\[Omitted image "eap-dependency-add-icon.png"\] Alt text: Add dependency line icon.\).

        A dotted dependency line appears.

    2.  Select the prerequisite story card to finish drawing the dependency line.

    \[Omitted image "eap-create-dependency.gif"\] Alt text: Draw dependency lines between stories on the Planning Board in EAP.

    The dependencies are added to the work items on the board.

4.  If the dependency line color is Yellow or Red, review it and reschedule stories as required.

5.  Delete a dependency, to account for any change in the requirements.

    You can delete a dependency directly from the Planning board, or from the work item's full details page.

    1.  On the Planning board, select the dependency line for the dependency that you want to delete.

        A side panel opens showing the dependency record. Select **Delete**, then confirm the deletion. The dependency line is removed from the board immediately.

    2.  Navigate to the full details page of a work item card that has a dependency to it.

    3.  From the Prerequisite Stories or the Dependent Stories related lists, locate the dependency that you want to remove.

        **Note:** The names of these related lists are different for Epic and Solution Train.

    4.  From the Sys class name column, select **Story Dependencies**.

        \[Omitted image "eap-delete-dependency-1.png"\] Alt text: Dependencies related lists for a work item.

    5.  From the dependency item header, select the More Actions icon \(\[Omitted image "eap-more-actions-icon.png"\] Alt text: More Actions icon.\) and select **Delete**.

    6.  Select **OK** to confirm deleting the dependency.


**Parent Topic:**[Work item dependencies in EAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/enterprise-agile-planning/work-item-dependencies-in-eap.md)

