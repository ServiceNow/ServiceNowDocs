---
title: Send service maps for review
description: After you map a service instance, send it to the service instance owner for review to make sure that the map is accurate.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/service-mapping/send-business-service-for-review.html
release: australia
product: Service Mapping
classification: service-mapping
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 3
breadcrumb: [Review and approval of service maps, Service instance mapping using classic Service Mapping, Using Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Send service maps for review

After you map a service instance, send it to the service instance owner for review to make sure that the map is accurate.

## Before you begin

Perform initial error fixing as described in [Fix service instance errors in bulk](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/fix-bus-serv-errors-by-category.md) and [Fix errors in individual service maps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/fix-or-ignore-errors-business-service-map.md).

Role required: service\_mapping\_admin

## About this task

While you can fix errors in bulk, you send service instances for review individually, one by one.

Sending service maps for review is part of the [review and approval process](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/business-service-approval.md). Typically, you send each service map for review twice: The first time for the initial owner review and the second time after you implemented owner feedback.

After the initial mapping of service instances, you fix errors and send individual service instances for review. The system creates a service process task assigned to the service instance owner and sends an email notification about it.If the owner has no email address, no notification is sent, but the owner can still open the task from the list of tasks assigned to them.

To see documentation for another review phase, select the relevant box in the diagram.

![Approval flow for individual service instances.](../image/ApproveBSFlow.png)

## Procedure

1.  To send an service instance for review from the service instance form:

    1.  Open the service instance map.

    2.  Sort the list of planned service instances by status and scroll to see services in **In progress** status, or use the filter to narrow the list.

    3.  Select the required service instance.

    4.  Select **Actions** &gt; **Send For Review**.

2.  Alternatively, send an service instance for review from its map:

    1.  Navigate to **Service Mapping** &gt; **Home**.

        The Home page displays only information on service instances that Service Mapping can discover or already discovered. The Home page does not display information on service instances that are created manually or using the API.

    2.  Select the **Approve** tile.

    3.  Select **Send For Review**.

    4.  Select the required service instance.

        The map for this service instance opens.

    5.  Select **Send For Review** in the upper corner of the window.


## Result

The service instance is sent to its owner for review. If the owner has no email address, a message indicates that no notification was sent. You can contact the owner directly to share the review.

## What to do next

When you receive an email notification that the owner sent comments for this service instance, [review and implement the owner's requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/review-implement-business-service-maps.md).

**Parent Topic:**[Review and approval of service maps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/business-service-approval.md)

