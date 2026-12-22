---
title: Request an internal review
description: Initiate a review of the contract document by internal subject matter experts.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/contract-management-pro/cncore-add-review-task.html
release: australia
product: Contract Management Pro
classification: contract-management-pro
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Manual internal review, Review contract documents, Common contract request tasks, Use, Contract Management Pro, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Request an internal review

Initiate a review of the contract document by internal subject matter experts.

## Before you begin

-   For self-service contract requests, you may want review and feedback from the internal subject matter experts. If needed, the contract requester can submit a change request to the contract fulfiller. The contract fulfiller then submits a review task with the change request details. For more information, see [Review a contract document in your workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-request-changes-ss-cntr.md).
-   For non- self-served contract requests, the contract user cannot create a change request. Instead, the contract fulfiller creates a task for internal review.

Role required: sn\_cm\_core.contract\_fulfiller

## About this task

-   You can raise a review task when the contract request State is Work in progress or Awaiting review.
-   You can create parallel review tasks for the same contract document for different reviewer groups. You cannot create a review task for the same document with the same reviewer group if another active task already exists.

## Procedure

1.  Open the contract request from workspace that you are using.

<table id="choicetable_zst_kcr_5bc"><thead><tr><th align="left" id="d499173e93">

Method

</th><th align="left" id="d499173e96">

Steps

</th></tr></thead><tbody><tr><td id="d499173e102">

**Contract Workspace listing**

</td><td>

1.  Navigate to **All** &gt; **Contract Workspace**.
2.  Click the list icon \(\[Omitted image "lsd-lcc-list-icon.png"\] Alt text: List icon\).
3.  Select **Contract requests** &gt; **All**
4.  Select a contract request.


</td></tr><tr><td id="d499173e149">

**Workspace used by your application**

</td><td>

1.  Navigate to your workspace.
2.  Open the list that displays the contract requests.
3.  Select a contract request.


</td></tr></tbody>
</table>2.  Select the Reviews tab.

3.  Select **New task**.

4.  On the Create New Review Task form, fill in the details.

<table id="table_wjg_xgm_b1b"><thead><tr><th>

Field

</th><th>

Value

</th></tr></thead><tbody><tr><td>

Contract type

</td><td>

Contract for which you want to submit an internal review request.**Note:** The field is auto-populated when there is only one contract type. The latest revision of contract document is sent for review

</td></tr><tr><td>

Due date

</td><td>

Date to complete the task.

</td></tr><tr><td>

Priority

</td><td>

Level of priority to address the review request.

</td></tr><tr><td>

Assignment group

</td><td>

User group with contract reviewer role to which the task is assigned.

</td></tr><tr><td>

Assigned to

</td><td>

User to whom the task is assigned. If an assignment group is selected, the list shows members of the selected group.

</td></tr><tr><td>

Instructions

</td><td>

Description to specify the content to be reviewed.

</td></tr></tbody>
</table>5.  Select **Create**.


## Result

A review task is created, listed in the Reviews tab and the change request details are added to the Activity stream. The Contract status updates to Awaiting review. If the new task doesn't appear in the list, click the refresh list button \(\[Omitted image "refresh-icon.png"\] Alt text: Refresh button\).

\[Omitted image "cmpro-internal-review-task.png"\] Alt text: Submit internal review task to get the contract document reviewed by the internal subject matter experts.

**Parent Topic:**[Manual internal review](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-expert-review.md)

