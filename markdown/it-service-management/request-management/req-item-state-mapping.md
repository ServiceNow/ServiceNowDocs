---
title: Map requested item states to universal request states
description: Map requested item states to universal request \(UR\) states to track request progress.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/request-management/req-item-state-mapping.html
release: brazil
product: Request Management
classification: request-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Request Management integration with Universal Request, Configure, Request Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Map requested item states to universal request states

Map requested item states to universal request \(UR\) states to track request progress.

## Before you begin

Role required: admin

## About this task

Mapping the states of the requested item to the universal request state reflects the status of the request on the universal request. While the request moves through different stages of the life cycle, the state of the universal request also gets updated to reflect the change.

For example, consider a universal request that has a requested item as a primary ticket. When the state of the request changes from **Open** to **Work in Progress**, the universal request state changes from **New** to **In Progress**.

\[Omitted image "req-mgmt-state-maping.jpg"\] Alt text: Requested item state mapping.

The following table lists the default state mapping of requested item state with UR states.

|Request item state|UR state|
|------------------|--------|
|Open|In Progress|
|Work in Progress|In Progress|
|Pending|In Progress|
|Closed Complete|Closed|
|Closed Skipped|Closed|
|Closed Incomplete|Closed|

If you change the state of the request to Closed Incomplete, Closed Skipped, or Closed Complete without transferring the request back to the Universal Request queue or to another department, then one of the following actions is performed:

-   If the **Needs resolution review** option is selected on the Universal Request, then the state of the request changes to Closed Incomplete, Closed Skipped, or Closed Complete and the UR state reason is changed to Confirm response.
-   If the **Needs resolution review** option is not selected on the Universal Request, then the request is closed based on the state mapping.

**Note:** By default, the **Needs resolution review** on the Universal Request is set to false.

## Procedure

1.  Navigate to **All** &gt; **Universal Request** &gt; **Administration** &gt; **State Mapping**.

2.  Select **New**.

3.  On the form, fill in the fields.

    For more information, see [State mapping form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/ur-state-mapping-form.md).


**Parent Topic:**[Request Management integration with Universal Request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/request-management/request-mgmt-integration-ur.md)

