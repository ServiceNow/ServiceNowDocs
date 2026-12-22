---
title: Cancel a request from the service catalog
description: You can cancel a request from the service catalog if, for example, the item is no longer needed or the request was not approved.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/procurement/t\_CancelReqFromServCatalog.html
release: brazil
product: Procurement
classification: procurement
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Procurement purchase order management for assets, Procurement, Asset Management common applications, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Cancel a request from the service catalog

You can cancel a request from the service catalog if, for example, the item is no longer needed or the request was not approved.

## Before you begin

Role required: catalog\_admin, procurement\_admin, or procurement\_user

## About this task

When a service catalog request is canceled, the following actions occur automatically.

-   Associated purchase orders that have not been received are canceled.
-   All procurement tasks are canceled.
-   Associated transfer orders are canceled, if all transfer order lines related to the transfer order are also associated with the service catalog request and the transfer order lines have all been canceled. If the transfer order contains transfer order lines that are not related to the service catalog request and those lines have not been canceled, the transfer order is not canceled.

Associated transfer order lines that are in the **In Transit** or **Delivered** stages are not canceled.

## Procedure

1.  Navigate to **All** &gt; **Procurement** &gt; **Requests** &gt; **Requests**.

2.  Click a request **Number**.

3.  Click **Cancel Request**.


**Parent Topic:**[Procurement purchase order management for assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/procurement/c_UseProcurement.md)

**Related topics**  


[Track a request from the service catalog]()

[View and edit a catalog task]()

[Create a purchase order]()

[Create an asset and reserve it for the requester]()

