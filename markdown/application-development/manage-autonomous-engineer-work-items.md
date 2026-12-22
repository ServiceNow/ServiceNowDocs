---
title: Manage work items during execution
description: Monitor Autonomous Engineer work items as they build. You can review generated artifacts and test results, resolve work items that require attention, and export the update set when all work items are complete.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/manage-autonomous-engineer-work-items.html
release: australia
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 4
keywords: [Autonomous Engineer, work items, manage, review, retry, roll back, update set, plan dashboard, ATF tests, deploy]
audience: programmer
breadcrumb: [Use, Autonomous Engineer, Agentic development on the ServiceNow AI Platform, Building applications]
category: AI-assisted application development
---

# Manage work items during execution

Monitor Autonomous Engineer work items as they build. You can review generated artifacts and test results, resolve work items that require attention, and export the update set when all work items are complete.

## Before you begin

An Autonomous Engineer plan must be in execution. To start a plan, see [Use Autonomous Engineer to implement an application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/use-autonomous-engineer.md).

Role required: admin

## About this task

During execution, background agents build work items in parallel. You can review work items as they reach a ready-for-review state without waiting for all work items to complete. Work items that require your attention, for example, if a background agent displays a question, are highlighted in the plan dashboard and the chat panel.When a work item stops because of an error, the chat panel displays a card that summarizes what went wrong and suggests a next action.

To enable dependent work items to advance without waiting for a parent work item to reach the completed state, see [Enable auto-advance for work item execution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/enable-auto-advance.md).

## Procedure

1.  From the plan dashboard, open the **Work items** tab to monitor execution progress.

    The Work items tab lists every work item in the plan. Each row shows the work item name and its current state. The list updates as background agents progress. For a description of each state, see [Autonomous Engineer plan and work item states](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown).

2.  When a work item reaches a ready-for-review state, select it to open the work item record.

3.  Review the generated artifacts and Automated Test Framework \(ATF\) test results for the work item.

    Each work item record shows the artifacts that the background agent generated and the ATF test results. Verify that the artifacts meet the acceptance criteria listed in the work item before marking it complete.

    \[Omitted image "ae-work-items-dash-dec-26.png"\] Alt text: Dashboard showing work item execution progress and status counts. For details, refer to the surrounding description.

4.  Take one of the following actions based on your review.

<table id="table_zy4_hn4_dlc"><thead><tr><th>

Action

</th><th>

Steps

</th></tr></thead><tbody><tr><td>

Mark complete

</td><td>

If the work item meets your requirements, mark it complete. The dashboard updates the work item state.**Note:** You can't mark a work item as complete while one of its tests has failed.

To complete all work items that are in review in a group, select the **Mark complete** button in the group header. The button shows the number of work items in review in that group and appears whenever the group has at least one work item in review. If a work item can’t be completed, for example because its prerequisite isn’t complete, an error message reports how many work items weren’t completed. The remaining work items are completed.

\[Omitted image "ae-work-item-mark-complete-multiple.png"\] Alt text: Work item list with two items in Pending review status, with the Mark complete \(2\) button highlighted.

</td></tr><tr><td>

Retry

</td><td>

If your requirements changed or the output does not match what you intended, edit the work item content directly in the work item record. Then select the retry option in Autonomous Engineer. A new background agent runs for the work item.To edit a work item before the plan runs, see [Edit a work item](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/edit-autonomous-engineer-work-item.md).

</td></tr><tr><td>

Roll back

</td><td>

If you must undo the changes for a work item, roll back that work item. The rollback applies only to the selected work item and does not affect other work items in the plan.

</td></tr><tr><td>

Cancel

</td><td>

If you no longer need a work item, select **Cancel** on the work item and confirm the action. The confirmation lists the dependent work items that are also cancelled. Cancelled work items aren't included in the plan update set. You can't undo a cancellation, and you can't cancel a work item that is already cancelled or complete.\[Omitted image "ae-work-item-cancel.png"\] Alt text: Cancel button highlighted for a work item.

</td></tr><tr><td>

Submit for execution

</td><td>

If a work item is in the Draft state, find it in the **Needs Attention** section and select **Submit for Execution**.

</td></tr></tbody>
</table>5.  Repeat the previous steps for each work item as it is ready for review.

6.  When all work items are complete, export the batch update set that Autonomous Engineer generated for the plan.

    Autonomous Engineer generates a single batch update set for the plan when all work items reach a complete state. Export the batch update set from the plan dashboard and deploy it to a test environment for user acceptance testing, or promote it to production.


## Result

Your implementation is captured in an update set that is ready for deployment.

## What to do next

For information about work item states and their definitions, see [Autonomous Engineer plan and work item states](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown). For information about how Autonomous Engineer handles stuck or unresponsive agents automatically during execution, see [Resilience in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-resiliency.md).

**Parent Topic:**[Using Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-using-autonomous-engineer.md)

