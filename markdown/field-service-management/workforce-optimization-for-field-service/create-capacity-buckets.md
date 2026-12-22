---
title: Create capacity buckets
description: Create capacity buckets for the selected capacity definition to distribute the workload capacity at different appointment slots throughout the day.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/field-service-management/workforce-optimization-for-field-service/create-capacity-buckets.html
release: australia
product: Workforce Optimization for Field Service
classification: workforce-optimization-for-field-service
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Create a capacity definition, Capacity and Reservations Management, Set up workforce, Configure, Field Service Management]
---

# Create capacity buckets

Create capacity buckets for the selected capacity definition to distribute the workload capacity at different appointment slots throughout the day.

## Before you begin

Role required: wm\_admin, wm\_manager, and wm\_internal\_contractor\_manager, sn\_fsm\_tp.fsm\_territory\_manager, sn\_fsm\_tp.fsm\_territory\_planner

Create a capacity definition with **Set capacity by buckets** option selected. For more information, see [Create a capacity definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/workforce-optimization-for-field-service/create-capacity-definitions.md).

## Procedure

1.  Navigate to **All** &gt; **Field Service** &gt; **Capacity Management** &gt; **Capacity Definitions**.

2.  Open the capacity definition from the list.

3.  In the **Capacity Buckets** related list, select **New**.

4.  On the form, fill the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the capacity bucket.|
    |Start|Start time from when the bucket is available to assign the work order tasks/book appointments.|
    |End|End time until when the bucket is available to assign the work order tasks/book appointments.|
    |% Capacity|Percentage of workload capacity assigned to the bucket.|
    |Allocation Schedule|Name of the allocation schedule to be linked to the capacity bucket. For more information, see [Create capacity allocation schedule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/workforce-optimization-for-field-service/allocate-schedule-for-capaity-definition.md).|
    |Reservation Name|Name of the reservation rule to be linked to the capacity bucket. For more information, see [Create a reservation rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/workforce-optimization-for-field-service/capacity-reservations.md).|

5.  Select **Submit**.

6.  Repeat steps 3 through 5 until the complete capacity is distributed throughout the day.


## Result

The defined capacity is distributed among the newly created capacity buckets.

## What to do next

[Create a capacity assignment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/workforce-optimization-for-field-service/assign-work-based-on-the-defined-capacity-.md)

