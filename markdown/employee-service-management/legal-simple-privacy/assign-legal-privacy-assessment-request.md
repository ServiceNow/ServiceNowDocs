---
title: Assign a privacy assessment request
description: Assign a legal privacy assessment request to yourself or to someone in your assignment group.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-simple-privacy/assign-legal-privacy-assessment-request.html
release: australia
product: Legal Simple Privacy
classification: legal-simple-privacy
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Requests, Legal Simple Privacy, Legal Service Delivery Practice Applications, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Assign a privacy assessment request

Assign a legal privacy assessment request to yourself or to someone in your assignment group.

## Before you begin

Role required: sn\_lg\_simple\_priva.privacy\_fulfiller

## About this task

When an employee submits a legal request, it is automatically assigned to a group or user in the legal privacy department. The assignment is done based on the assignment rules configured for the intake form of the associated practice area. If the request is assigned to a legal group, any member from the group can triage the request themselves or assign it to another member of the group. For more information, see [Assignment rule to automatically assign legal requests or matters](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/create-assignment-rules-intake-form.md).

## Procedure

1.  Navigate to **All** &gt; **Legal Request** &gt; **Legal Counsel Center**.

2.  Select the List icon \(\[Omitted image "lsd-lcc-list-icon.png"\] Alt text: List icon.\).

3.  In the **Legal Requests** section, select **Unassigned**.

4.  In the list of unassigned requests, open a request by selecting its request number.

5.  Update the **Assignment group permission** to change the permission level of the legal request for the users.

    -   **No Access**: Only the practice area lead, group manager, and user in the **Assigned to** field can access the legal request and assign it to one of the members in the assignment group.
    -   **Read**: All members from the assignment group can only view the legal request. This option is the default permission level.
    -   **Edit**: All members from the assignment group can view and work on the legal request. The **Assigned To** field becomes optional if this option is set.
6.  Based on the permission option, assign the request to yourself or to another member from the assigned group.

    -   To assign the request to yourself, select **Assign to me**.
    -   To assign the request to another member, on the **Details** tab, select a user in the **Assigned to** field and select **Save**.

## Result

The state of the request updates to Assigned.

## What to do next

The assigned user can start working on the legal request. For more information, see [Work on a legal request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/work-on-legal-request.md).

**Parent Topic:**[Privacy assessment requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-simple-privacy/privacy-assessment-requests.md)

**Related topics**  


[Submit a privacy assessment request]()

[Update a privacy assessment request]()

[Cancel a privacy assessment request]()

