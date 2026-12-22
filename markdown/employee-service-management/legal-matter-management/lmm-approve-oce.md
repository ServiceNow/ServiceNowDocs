---
title: Approve or reject outside counsel engagement request
description: As a practice area lead, approve the outside counsel engagement request.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-matter-management/lmm-approve-oce.html
release: australia
product: Legal Matter Management
classification: legal-matter-management
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Engage with outside counsel, Work on a legal matter, Use, Legal Matter Management, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Approve or reject outside counsel engagement request

As a practice area lead, approve the outside counsel engagement request.

## Before you begin

Role required: sn\_lg\_matter.matter\_fulfiller, sn\_lg\_ops.legal\_fulfiller

## Procedure

1.  Open the outside counsel engagement approval request.

<table id="choicetable_vvd_bng_hxb"><thead><tr><th align="left" id="d650400e55">

Method

</th><th align="left" id="d650400e58">

Action

</th></tr></thead><tbody><tr><td id="d650400e64">

**Using Legal Counsel Center homepage**

</td><td>

1.  Navigate to **All** &gt; **Legal Request** &gt; **Legal Counsel Center**
2.  Select the **View All** option on the Pending approvals widget.
3.  From the list, open the record for approval.


</td></tr><tr><td id="d650400e102">

**Using Legal Counsel Center lists**

</td><td>

1.  Navigate to **All** &gt; **Legal Request** &gt; **Legal Counsel Center**
2.  Select the list icon \(\[Omitted image "lsd-lcc-list-icon.png"\] Alt text: List icon\).
3.  In the Lists tab, navigate to **My Work** &gt; **Items Pending Approval**.
4.  From the list, open the record for approval.


</td></tr><tr><td id="d650400e155">

**Using platform view**

</td><td>

1.  Navigate to **All** &gt; **Self Service** &gt; **My approvals**
2.  From the list, open the record for approval.


</td></tr></tbody>
</table>2.  Review the record and either approve or reject:

    -   To approve the outside counsel engagement approval request, in the State field, select **Approved**.

        **Note:** When the outside counsel engagement request is approved and the details for Legal Tracker is filled and no task created for it, the outside counsel engagement request is automatically submitted for integration.

    -   To reject the outside counsel engagement approval request, in the State field, select **Rejected**.

        **Note:** When the Practice Area lead rejects the request with the details, the record is sent back to the fulfiller. The state of the record is changed to Rejected. The fulfiller must update the record according to the comment provided and again send the request for approval.

3.  Select **Save**.

    If you are using the platform view, select **Update**.


## Result

<table id="table_xst_hbd_hlb"><thead><tr><th>

Option to create a task for entering Legal Tracker field details was selected

</th><th>

Legal Tracker details is already filled

</th></tr></thead><tbody><tr><td>

On approval of the outside counsel engagement request, a task is created for filling in the Legal Tracker details.

</td><td>

-   On approval of the outside counsel engagement request, an integration with Legal Tracker is automatically initiated.
-   On successful integration, the matter created in Legal Tracker will be accessible to the following users with Matter Admin role
    -   Matter Owner - User selected as owner of the legal matter.
    -   Requested for - User for whom the outside counsel engagement request is submitted.
    -   Lead Outside Counsel – User selected as lead outside counsel of the associated Lead firm.
    -   Lead company person - User selected as lead of the organization who should coordinate with the outside counsel.
    -   \#2 company person - User selected as alternative contact person in the absence of the Lead company person.
    -   Practice Area leads - One or more users who can approve the Outside Counsel Engagement request.

</td></tr></tbody>
</table>## What to do next

If a task was created to fill in the Legal Tracker details, you need to fill in the details and submit the outside counsel engagement request for integration with Legal Tracker. For more information, see [Assign task created for filling Legal Tracker details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-matter-management/lmm-lt-assign-task-ocer.md) and [Enter Legal Tracker details and submit for integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-matter-management/lmm-enter-lt-details.md).

-   **[Assign task created for filling Legal Tracker details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-matter-management/lmm-lt-assign-task-ocer.md)**  
As a legal fulfiller, assign the task created for filling Legal Tracker details to the task fulfiller.
-   **[Enter Legal Tracker details and submit for integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-matter-management/lmm-enter-lt-details.md)**  
As a task fulfiller, enter the details in the Legal Tracker section of the outside counsel engagement request.

**Parent Topic:**[Engage with outside counsel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-matter-management/lmm-eng-outcounsel.md)

