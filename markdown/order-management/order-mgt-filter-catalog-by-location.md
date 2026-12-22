---
title: Filter product catalog by location
description: Agents can filter products in the catalog by using the location function in Order Management. The location filter helps agents be more efficient when creating orders.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/order-mgt-filter-catalog-by-location.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Creating orders, Order Management, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Filter product catalog by location

Agents can filter products in the catalog by using the location function in Order Management. The location filter helps agents be more efficient when creating orders.

## Before you begin

Location-based product transaction capability must be activated to enable location-based filtering in Order Management. For more information, see [Activate location-based transactions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-activate-location-filter.md).

The Product and Pricing Rules plugin \(com.sn\_csm\_price\_mtrx\) and the Context Rule Management plugin \(com.sn\_csm\_ctxrul\_mgt\) must be active.

The order must be of type Add.

Role required: sn\_ind\_tmt\_orm.order\_agent, sn\_ind\_tmt\_orm.service\_agent

## Procedure

1.  Navigate to  **Workspaces** &gt; **CRM Workspace** .

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Customer Orders** &gt; **All**.

4.  Select an order you want to work with.

    The order opens in the **Catalog** tab with the **Select a location** section available.

5.  In the **Select a location** section, select a **Service location**.

    The **Service location** list shows the addresses related to the account. The products in the catalog are filtered according to the selected location.


If the **Service location** list is empty, the account has no addresses. Add an address to the account, then return to the order's **Catalog** tab.

**Related topics**  


[Configuring location-based product transactions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/config-location-transaction.md)

