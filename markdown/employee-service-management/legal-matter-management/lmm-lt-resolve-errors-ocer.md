---
title: Resolve errors during matter creation
description: In the Legal Tracker, a matter is created after outside counsel engagement requests have been approved and an integration initiated.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-matter-management/lmm-lt-resolve-errors-ocer.html
release: australia
product: Legal Matter Management
classification: legal-matter-management
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Engage with outside counsel, Work on a legal matter, Use, Legal Matter Management, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Resolve errors during matter creation

In the Legal Tracker, a matter is created after outside counsel engagement requests have been approved and an integration initiated.

During the matter creation, errors can be reported for the data related to outside counsel engagement request or Legal Tracker details section or both. You can see the errors in the activity stream of the outside counsel engagement request.

<table id="id_wpt_5tq_nzb"><thead><tr><th>

Legal Tracker details

</th><th>

Workflow

</th></tr></thead><tbody><tr><td>

When matter fulfiller fills in the Legal Tracker details

</td><td>

-   The outside counsel engagement request is moved to Draft state and the activity stream is updated with the error details.
-   A notification is sent to the matter fulfiller.
-   The matter fulfiller corrects the values and submits the request for approval again.
-   The practice area lead approves outside counsel engagement request.
-   An integration with Legal Tracker will be automatically initiated.

</td></tr><tr><td>

When a task was created for filling Legal Tracker details

</td><td>

-   The outside counsel engagement request is moved to Draft state and the activity stream is updated with the error details.
-   A notification is sent to the matter fulfiller.
-   The matter fulfiller corrects the values and submits the request for approval again.
-   The practice area lead approves outside counsel engagement request.
-   The matter fulfiller submits the request for integration.

</td></tr></tbody>
</table><table id="table_w2s_n5q_nzb"><thead><tr><th>

Legal Tracker details

</th><th>

Workflow

</th></tr></thead><tbody><tr><td>

When matter fulfiller fills in the Legal Tracker details

</td><td>

-   The outside counsel engagement request is moved to Integration Failed state and the activity stream is updated with the error details.
-   A notification is sent to the matter fulfiller.
-   The matter fulfiller corrects the values in Legal Tracker section.
-   The matter fulfiller submits the request for integration.

</td></tr><tr><td>

When a task was created for filling Legal Tracker details

</td><td>

-   The outside counsel engagement request is moved to Integration Failed state and the activity stream is updated with the error details.
-   A notification is sent to the matter and the task fulfiller.
-   The task fulfiller corrects the values in the Legal Tracker section.
-   The task fulfiller submits the request for integration.

</td></tr></tbody>
</table><table id="table_ox2_v5q_nzb"><thead><tr><th>

Legal Tracker details

</th><th>

Workflow

</th></tr></thead><tbody><tr><td>

When matter fulfiller fills in the Legal Tracker details

</td><td>

-   The outside counsel engagement request is moved to Draft state and activity stream is updated with the error details.
-   A notification is sent to the matter fulfiller.
-   The matter fulfiller corrects the values and submits the request for approval again.
-   The practice area lead approves outside counsel engagement request.
-   An integration with Legal Tracker will be automatically initiated.

</td></tr><tr><td>

When a task was created for filling Legal Tracker details

</td><td>

-   The outside counsel engagement request is moved to Draft state and the activity stream is updated with the error details.
-   A notification is sent to the matter fulfiller.
-   The legal fulfiller corrects the values and submits the request for approval again.
-   The practice area lead approves outside counsel engagement request.
-   The task fulfiller fills in the details for Legal Tracker.
-   The task fulfiller submits the request for integration.

</td></tr></tbody>
</table>**Parent Topic:**[Engage with outside counsel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-matter-management/lmm-eng-outcounsel.md)

