---
title: Filter catalogs by location in a quote
description: Use the location filter on the Catalog tab to filter products by location in Quote Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/quote-using-product-location.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Quote Management, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Filter catalogs by location in a quote

Use the location filter on the Catalog tab to filter products by location in Quote Management.

## Before you begin

Location-based transactions must be activated. For more information, see [Activate location-based transactions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-activate-location-filter.md).

The Product and Pricing Rules plugin \(com.sn\_csm\_price\_mtrx\) and the Context Rule Management plugin \(com.sn\_csm\_ctxrul\_mgt\) must be active.

The quote must be of type Add, and the **Enable sales agreement quote** option must not be selected.

Role required: sales\_agent

## Procedure

1.  In the CRM Workspace, select the **List** \[Omitted image "list-outline-24.svg"\] Alt text: view.

2.  Navigate to **Quotes** &gt; **All**.

3.  Select the quote that you’re working with.

4.  Select the **Catalog** tab.

5.  In the **Select a location** section, select a **Service location**.

    The **Service location** list shows the addresses related to the account.


If the **Service location** list is empty, the account has no addresses. Add an address to the account, then return to the quote's **Catalog** tab.

**Parent Topic:**[Using Quote Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-mgmt-using.md)

