---
title: Identify mitigation strategies for purchase order exceptions
description: The Define PO exception mitigation strategy workflow assesses the material delivery gap caused by an exception. It then identifies alternative suppliers with open lines for the affected product model and proposes order adjustments to mitigate the shortfall.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/identify-mitigation-strategies-for-exceptions.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Identify and execute mitigation strategies for PO exceptions, Use agentic workflows in ServiceNow Otto for POM, ServiceNow Otto for POM, Purchase Order Management, Source-to-Pay Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Identify mitigation strategies for purchase order exceptions

The Define PO exception mitigation strategy workflow assesses the material delivery gap caused by an exception. It then identifies alternative suppliers with open lines for the affected product model and proposes order adjustments to mitigate the shortfall.

## Before you begin

Role required: Fulfiller for ServiceNow Otto for POM \[sn\_poem\_gen\_ai\_now\_assist\_fulfiller\]

Users must be assigned this role alongside the Operational Buyer role to use this agentic workflow.

## Procedure

1.  Navigate to **Workspaces** &gt; **Source-to-Pay Workspace**.

2.  Select the **Purchase order management** tab.

3.  Use any of the following steps:

    -   Select the **Otto** button on any of the purchase order exception cards.
    -   [View a purchase order exception](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/view-purch-order-exception.md). Select the **Otto** button on the exception record.
    The ServiceNow Otto panel opens and the agentic workflow begins analyzing the exception and building a mitigation strategy by:

    -   Outlining the material delivery gap caused by the exception.
    -   Locating open purchase order lines with alternative suppliers for the same product model.
    -   Recommending order adjustments that can help offset the shortfall.
4.  Review the proposed solution and either accept it or request specific changes to the alternative supplier orders.


## Result

The agentic workflow then creates the appropriate order revision \(a purchase requisition of type Order Revision\) reflecting the approved changes.

**Parent Topic:**[Identify and execute mitigation strategies for PO exceptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/mitigation-strategies-for-po-exceptions.md)

