---
title: Configure order enrichment flows using Decision Tables
description: Associate enrichment subflows with the product or service specifications by using the Order Enrichment Flow Policy in Decision Tables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-order-enrichment.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Order management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure order enrichment flows using Decision Tables

Associate enrichment subflows with the product or service specifications by using the Order Enrichment Flow Policy in Decision Tables.

## Before you begin

Role required: process admin

## About this task

Add rows to the Order Enrichment Flow Policy decision table to specify which products should go through enrichment. Add the product enrichment subflow to a new row in this table with the appropriate conditions​​. Conditions can be a combination of product specification and offering information.

## Procedure

1.  Navigate to **All** &gt; **Decision Builder**.

2.  Select the **Order Enrichment Flow Policy** decision table.

3.  Select Add new decision row

4.  In the **Specification** column, select the product specification.

5.  In the **Offering** column, select the product offering.

6.  In the **Flow** column, select the product enrichment subflow

    \[Omitted image "order-mgt-enrichment-decision-table.png"\] Alt text: Order Enrichment Flow Policy decision table for configuring the order enrichment process.

7.  Select **Save**.


## Result

The selected subflow is associated with the specified conditions in the decision table.These sub flows create the enrichment tasks for an order line item during the enrichment process. For more information, see [Decision Builder user interface](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/decision-builder-user-interface.md).

**Parent Topic:**[Configuring Order Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-configuring.md)

**Related topics**  


[Order management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/explore-order-management.md)

[Using Order Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-order-management.md)

