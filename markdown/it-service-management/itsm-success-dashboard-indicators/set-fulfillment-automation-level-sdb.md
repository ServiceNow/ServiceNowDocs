---
title: Set fulfillment automation level of catalog item for the Success Dashboard indicators
description: Set the fulfillment automation level of a catalog item to Fully automated to record that the item is fulfilled without manual input. The ITSM Success Dashboard then uses this value for reporting.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/itsm-success-dashboard-indicators/set-fulfillment-automation-level-sdb.html
release: brazil
product: ITSM Success Dashboard Indicators
classification: itsm-success-dashboard-indicators
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [ITSM Success Dashboard Admin console, Configure, ITSM Success Dashboard indicators, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Set fulfillment automation level of catalog item for the Success Dashboard indicators

Set the fulfillment automation level of a catalog item to **Fully automated** to record that the item is fulfilled without manual input. The ITSM Success Dashboard then uses this value for reporting.

## Before you begin

Role required: admin or catalog\_admin

The Fulfillment automation level field does not change based on how ServiceNow processes or routes the catalog item. The value you select is used by the ITSM Success Dashboard to categorize the item in the Catalog item fulfillment automation level distribution indicator.

## Procedure

1.  Navigate to **All** &gt; **Success Dashboard** &gt; **Getting Started**.

2.  Select **Success Dashboard** tab.

3.  In the **Catalog item fulfillment level** card, select **Configure**

4.  In the Catalog Item form, set the **Fulfillment automation level.**

    The available options are:

    -   Unspecified: No automation level is recorded for the catalog item.
    -   Manual:People complete every fulfillment task for the catalog item.
    -   Semi-automated: The fulfillment combines automated tasks with tasks that people complete.
    -   Fully automated: The fulfillment completes without manual input. The item is counted in the **% Fully automated catalog items** value.
5.  Select **Update**.

    For any catalog item, if the **Fulfillment automation level** field is set to **Fully automated**, then on the **Success Dashboard,**in the **Catalog item fulfillment level** card, the **% Fully automated catalog items** value increments.

6.  To view the fulfillment automation level distribution for all catalog items:

    1.  Go to **All** &gt; **Success Dashboard** &gt; **Getting Started** &gt; ******Catalog item fulfillment level** card **Configure**
    2.  In the **Catalog Item fulfillment level** page, you can view the **Fulfillment automation level distribution** as a pie chart.
    \[Omitted image "fulfillment-automation-level-distribution.png"\] Alt text: Fulfillment automation level distribution pie chart

7.  To see how the field affects the dashboard, compare the **%Fully automated catalog items** value before and after you set a catalog item to **Fully automated**.


**Parent Topic:**[ITSM Success Dashboard Admin console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/itsm-success-dashboard-indicators/admin-console-sd.md)

