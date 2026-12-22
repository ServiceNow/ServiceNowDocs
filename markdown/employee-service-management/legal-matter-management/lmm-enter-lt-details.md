---
title: Enter Legal Tracker details and submit for integration
description: As a task fulfiller, enter the details in the Legal Tracker section of the outside counsel engagement request.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-matter-management/lmm-enter-lt-details.html
release: australia
product: Legal Matter Management
classification: legal-matter-management
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Approve or reject outside counsel engagement request, Engage with outside counsel, Work on a legal matter, Use, Legal Matter Management, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Enter Legal Tracker details and submit for integration

As a task fulfiller, enter the details in the Legal Tracker section of the outside counsel engagement request.

## About this task

When you submit an outside counsel request, you can choose to fill in the Legal Tracker details later by selecting **Create a task for entering Legal Tracker field details**. On approval of the outside counsel request, a task is created to fill in the Legal Tracker details. Enter the Legal Tracker details and submit for integration. For more information on submitting an outside counsel request, see [Request Outside Counsel engagement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-matter-management/create-lt-outside-counsel-engagement.md).

## Before you begin

Role required:

-   sn\_lg\_ops.legal\_user and sn\_lg\_cf\_workspace.legal\_workspace\_user
-   sn\_lg\_matter.matter\_fulfiller
-   sn\_lg\_ops.legal\_fulfiller

## Procedure

1.  Open a legal matter task.

<table id="choicetable_vvd_bng_hxb"><thead><tr><th align="left" id="d102987e88">

Method

</th><th align="left" id="d102987e91">

Action

</th></tr></thead><tbody><tr><td id="d102987e97">

**Using Legal Counsel Center homepage**

</td><td>

1.  Navigate to **All** &gt; **Legal Request** &gt; **Legal Counsel Center**
2.  Select the **View All** option on the Matter tasks widget.
3.  From the list, open a legal matter task.
4.  Select the Open Record icon \(\[Omitted image "lmm-lt-open-record.png"\] Alt text: Open Record icon\) in the Outside Counsel Engagement field.
5.  Navigate to the Legal Tracker Details section.


</td></tr><tr><td id="d102987e147">

**Using Legal Counsel Center lists**

</td><td>

1.  Navigate to **All** &gt; **Legal Request** &gt; **Legal Counsel Center**
2.  Select the list icon \(\[Omitted image "lsd-lcc-list-icon.png"\] Alt text: List icon\).
3.  In the Lists tab, navigate to **Matter Tasks** &gt; **My Tasks**.
4.  From the list, open a legal matter task.
5.  Select the Open Record icon \(\[Omitted image "lmm-lt-open-record.png"\] Alt text: Open Record icon\) in the Outside Counsel Engagement field.
6.  Navigate to the Legal Tracker Details section.


</td></tr><tr><td id="d102987e213">

**Using platform view**

</td><td>

1.  Navigate to **All** &gt; **Legal Matter** &gt; **Matter Tasks** &gt; **My Tasks**
2.  From the list, open a legal matter task.
3.  Select the Preview this record icon \(\[Omitted image "lmm-lt-open-record.png"\] Alt text: Preview this record\) in the Outside Counsel Engagement field.
4.  Select **Open Record**.
5.  Navigate to Legal Tracker Details related list.


</td></tr></tbody>
</table>2.  Fill in the Legal Tracker details.

3.  Select **Save**.

4.  Select **Submit for Integration** to create matter in Legal Tracker.

    During the matter creation, errors can be reported for the data related to outside counsel engagement request or Legal Tracker details section or both. For more information, see [Resolve errors during matter creation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-matter-management/lmm-lt-resolve-errors-ocer.md).


## Result

On successful integration, access permission is granted to the following users for the matter created in Legal Tracker.

-   Matter Owner - User selected as owner of the legal matter.
-   Practice Area leads - Users selected as practice area leads for the practice area on the legal matter, to whom the Outside Counsel Engagement request approval is sent.
-   Requested for - User for whom the outside counsel engagement request is submitted.
-   Lead Outside Counsel – User selected as lead counsel of the associated Lead firm.
-   Lead company person - User selected as lead of the organization who should coordinate with the outside counsel.
-   \#2 company person - User selected as alternative contact person in the absence of the Lead company person.

**Parent Topic:**[Approve or reject outside counsel engagement request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-matter-management/lmm-approve-oce.md)

