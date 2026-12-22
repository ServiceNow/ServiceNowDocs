---
title: Manage transfer orders
description: Use a transfer order to move necessary parts between company stockrooms or to a location where an agent can receive them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/work-order-management/c\_TransferOrders.html
release: brazil
product: Work Order Management
classification: work-order-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Manage inventory in FSM, Manage work order tasks, Prepare work orders, Use, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Manage transfer orders

Use a transfer order to move necessary parts between company stockrooms or to a location where an agent can receive them.

The transfer order defines delivery dates, the stockrooms involved in the transfer, and the general status of the order. A transfer order contains one or more transfer order lines which allow the transfer of multiple parts or assets on one transfer order. A transfer order line describes the part, the quantity required, and the status of the part in the transfer process.

The system creates a transfer order automatically when you create a transfer order line. You can add additional transfer order lines to a transfer order as long as the transfer order is in the **Draft** stage. When any of the transfer order lines advance to the next stage, the transfer order stage also advances, and can no longer accept additional transfer order lines.

## What happens when a transfer order progresses

A transfer order line moves to the next stage when you close its current task. For the tasks at each stage, see [Move an asset through the transfer process](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/work-order-management/create-transfer-order-line-task.md).

-   When the line reaches **Delivered**, the part or asset is in the destination stockroom and the agent has the part.
-   For consumables, the quantity you enter in **Quantity received** is the quantity that moves.
-   If the source and destination are the same non-personal stockroom, the part isn't moved, and the asset state changes to **In stock - Pending transfer**.

