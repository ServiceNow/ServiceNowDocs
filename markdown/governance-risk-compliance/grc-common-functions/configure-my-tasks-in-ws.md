---
title: Monitor tasks in the Tasks page in the workspace
description: Monitor the tasks that are assigned to you and to your groups on the Tasks page in a workspace. The Tasks page groups your work into tabs so that you can track your pending tasks, the items that you created, and the records that you're watching.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/configure-my-tasks-in-ws.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: task
last_updated: "2026-11-27"
reading_time_minutes: 2
breadcrumb: [Tasks Page Configuration module, Landing Page Configurations module, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Monitor tasks in the Tasks page in the workspace

Monitor the tasks that are assigned to you and to your groups on the Tasks page in a workspace. The Tasks page groups your work into tabs so that you can track your pending tasks, the items that you created, and the records that you're watching.

## Before you begin

Role required: sn\_grc.admin, sn\_grc\_workspace.task\_admin, sn\_grc\_workspace.task\_reader

For roles requirements, see [Roles required to configure and view Tasks page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/task-page-config-module.md).

## Procedure

1.  Navigate to the required workspace in one of the following ways:

    -   **All** &gt; **Audit** &gt; **Audit Workspace**.
    -   **All** &gt; **Operational Resilience** &gt; **Operational Resilience Workspace**.
    -   **All** &gt; **Policy and Compliance** &gt; **Compliance Workspace**.
    -   **All** &gt; **Privacy Management** &gt; **Privacy Workspace**.
    -   **All** &gt; **Regulatory Change Management** &gt; **Compliance Workspace**.
    -   **All** &gt; **Risk** &gt; **Risk Workspace**.
    -   **All** &gt; **Risk** &gt; **Risk Portal**.
    -   **All** &gt; **Third-party Risk Management** &gt; **Vendor Management Workspace**.
2.  To open the Tasks page, select the tasks icon \(\[Omitted image "tasks-icon-new.png"\] Alt text: tasks icon in workspace.\).

3.  To monitor your tasks, select the tab that you want to view.

    The Tasks page displays a timestamp showing when the task data was last refreshed, and a notification appears when the page is refreshing data in the background. The Tasks page displays the following tabs based on the workspace configuration:

    -   **My pending tasks**: Monitor the pending tasks assigned to you.

        If there is no data pertaining to you or if you do not have any assigned tasks, no data is displayed under the **My pending tasks** tab. Only open and active tasks assigned to you are listed under the **My pending tasks** tab.

    -   **My group's tasks**: Monitor the tasks assigned to the user groups that you belong to. To filter the tasks by group, select a group from the list.
    -   **My items**: Monitor the tasks assigned to you and the issues reported by you. The My items tab displays the list of items that are either created by you or opened by you.
    -   **Watchlist**: Monitor the tasks for which you're in the watchlist.
    -   **Confidential Records**: Monitor the confidential records that you have access to.
    For steps to update a tab, see [Update the Tasks Page Configuration record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/view-tasks-page-configurations.md).

    **Note:** When a user or user group does not have any pending or associated tasks, a message displays under the respective tab that `All your tasks are done.`.


**Parent Topic:**[Tasks Page Configuration module](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/task-page-config-module.md)

**Related topics**  


[Tasks Page Configuration module](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/task-page-config-module.md)

