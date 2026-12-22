---
title: Using drop off lists
description: Agents use drop off lists to return items that are in their personal stockroom.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/work-order-management/c\_UseDropOffLists.html
release: brazil
product: Work Order Management
classification: work-order-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Updating task status, Completing work orders on the web interface, Use, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Using drop off lists

Agents use drop off lists to return items that are in their personal stockroom.

An item may need to be returned because it is defective or not needed to complete a work order task. Agents can create a drop off list of items to send the items to a different stockroom using a transfer order. Agents also have the option to physically drop items off at a stockroom and note the drop off in the Field Service Management application.

An asset must meet the following criteria to be added to an agent's drop off list:

-   Located in the agent's personal stockroom
-   **Drop Off** check box selected on the transfer order record
-   One of the following:
    -   Substate is **Defective**
    -   Asset was not used and the work order task is in **Closed Complete** state

