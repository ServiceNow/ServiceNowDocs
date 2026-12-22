---
title: Prioritize work
description: Review and prioritize the items of your portfolio plan pipeline to add them to the plan's roadmap so that your teams can start working on them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/portfolio-planning/prioritize-work-portfolio-planning-workspace.html
release: brazil
product: Portfolio Planning
classification: portfolio-planning
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [alignment planner workspace, portfolio planning workspace, portfolio planner, strategic planner, strategic planning workspace]
breadcrumb: [Prioritize portfolio plan work, Portfolio Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Prioritize work

Review and prioritize the items of your portfolio plan pipeline to add them to the plan's roadmap so that your teams can start working on them.

## Before you begin

-   [Create a portfolio plan](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/portfolio-planning/create-portfolio-plan-in-portfolio-planning-workspace.md).
-   Ensure that the planning items in the Prioritization page are sorted by the Rank column in ascending order.

Role required: sn\_align\_core.apw\_user

## About this task

Review and prioritize the items in the Prioritization or Hierarchy tab views during your grooming sessions. You can use the MoSCoW values assigned to an item to help you decide the priority of work.

## Procedure

1.  Navigate to **Workspaces** &gt; **Portfolio Planning Workspace** &gt; **Portfolio Planning**.

2.  From the list of portfolio plans, select one and then select **Planning**.

3.  From the Prioritization or Hierarchy tab, mark a planning item as In Review or Prioritized.

<table id="choicetable_knp_gs5_dwb"><thead><tr><th align="left" id="d327205e130">

Tab

</th><th align="left" id="d327205e133">

Action

</th></tr></thead><tbody><tr><td id="d327205e139">

**Prioritization**

</td><td>

Update the **Planning state** field of the item.

 \[Omitted image "backlog-planning-state.png"\] Alt text: Planning state update in Prioritization page.

</td></tr><tr><td id="d327205e161">

**Hierarchy**

</td><td>

Update the **Planning state** field of the item.

 \[Omitted image "prioritize-item-hierarchy.png"\] Alt text: Planning state in Prioritization.

</td></tr></tbody>
</table>    Once you mark a planning item as **Prioritized**, it is automatically added to your portfolio roadmap, based on the values in the **Approved start date** and **Approved end date** fields.

    -   If the dates fall within the portfolio planning period, then the item is displayed on the roadmap.
    -   If either of the date fields is empty, then the item is added to the Unscheduled items list of the roadmap.
    **Note:** Your roadmap shows only those items that have Planning state set to **Prioritized**.

    If you've marked an item as **Done** or **Cancelled**, that item is not displayed on the Prioritization page by default. You can update the filter on the Planning state column to show the items that are completed or cancelled.

4.  From the Prioritization tab, you can update the planning state of multiple items at once.

    1.  Select the **Planning state** cell of one of the rows that you want to update.

    2.  Press and hold the **Ctrl** key \(for Windows OS\) or **command** key \(for Mac OS\), and select the **Planning state** cells of the other rows that you want to update.

    3.  Double-click one of the selected cells and choose a state.

    \[Omitted image "backlog-multi-row-update.gif"\] Alt text: Update planning state of multiple rows at once in Prioritization page.


