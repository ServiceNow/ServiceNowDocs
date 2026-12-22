---
title: Add a Shopping Hub Navbar link to your service portal
description: You can add a Shopping Hub Navbar link to your service portal header menu so that shoppers can navigate from the service portal to the Shopping Hub portal with a single select.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/sourcing-and-procurement-operations/add-shoppinghub-navbar-link.html
release: brazil
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Service portal configuration for ShoppingHub, Configure, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Add a Shopping Hub Navbar link to your service portal

You can add a Shopping Hub Navbar link to your service portal header menu so that shoppers can navigate from the service portal to the Shopping Hub portal with a single select.

## Before you begin

Role required: sn\_shop.shopping\_hub\_admin and sp\_admin

## Procedure

1.  Navigate to **All** &gt; **Service Portal** &gt; **Portals**.

2.  From the Service Portals list, select the active service portal.

    **Note:** A green dot to the left of the list item indicates that it is active.

3.  On the **Main menu** field, select the **Preview this record** icon.

4.  Select **Open Record**.

5.  Select **New**.

6.  On the Menu Item form, fill in these fields:

    1.  In the **Label** field, enter **ShoppingHub**.
    2.  In the **Type** field, select **URL**.
    3.  In the **Order** field, enter **300**.
    4.  In the **HREF / URL** field, enter **/now/shopnow?ref=sp\_navbar**.
    5.  In the **URL target** field, enter **blank** so that it opens in a new tab.
    **Note:** It is recommended that you use these settings. However, you can configure this otherwise as well.

7.  Select **Submit**.


**Parent Topic:**[Service portal configuration for ShoppingHub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/service-portal-configuration-for-shoppinghub.md)

