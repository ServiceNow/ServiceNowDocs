---
title: Browse punchout and native catalog items from the Categories and Suppliers lists in Shopping Hub \(SH\)
description: In Shopping Hub, you can view both the punchout \(third-party\) and the native catalog items from the Categories or the Suppliers list on the Shopping Hub home page.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/sh-browse-products.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-10-15"
reading_time_minutes: 2
breadcrumb: [Using Shopping Hub, Use, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Browse punchout and native catalog items from the Categories and Suppliers lists in Shopping Hub \(SH\)

In Shopping Hub, you can view both the punchout \(third-party\) and the native catalog items from the Categories or the Suppliers list on the Shopping Hub home page.

## Before you begin

Role required: sn\_shop.shopper

## About this task

Only cXML punchout products are displayed in both the **Categories** and **Suppliers** lists. The punchout products uploaded via API are not listed.

**Important:** Enabling shopping controls may affect the page load time.

For more information about the checkout experiences for shoppers based on whether they have installed Employee Center, Shopping Hub, or both, see [Shopper checkout experiences based on installed applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/ec-sh-checkout-flow.md).

## Procedure

1.  Navigate to **All** &gt; **ShoppingHub** &gt; **ShoppingHub Home**.

2.  Select the **Categories** list, and select a category; for example, Office Equipment.

3.  Select **Browse Office Equipment**.

    \[Omitted image "sh-categories-list.png"\] Alt text: Categories list on the ShoppingHub home page.

    The Office Equipment page displays both the punchout and native catalog items that belong to this category.

    \[Omitted image "sh-browse-categories.png"\] Alt text: Categories list showing both punchout and native catalog items.

4.  Navigate to **All** &gt; **ShoppingHub** &gt; **ShoppingHub Home**.

5.  From the Suppliers list, select the letter corresponding to the first letter of the supplier's name.

    \[Omitted image "sh-suppliers-list.png"\] Alt text: Suppliers list on the ShoppingHub home page.

6.  Select a supplier.

    The supplier page displays both the punchout and native catalog items that are sold by this supplier.

    \[Omitted image "sh-browse-both.png"\] Alt text: Suppliers list showing both punchout and native catalog items.

7.  On the product tile you want to purchase, select one of the following options:

    -   Select **Product** to open the product page and add it to your cart or request to purchase.
    -   Select **Supplier site** to open the supplier's website.
    \[Omitted image "sh-product-tile.png"\] Alt text: Product tile in Shopping Hub.


## What to do next

On the Suppliers list, the **Preferred**, **Onboarded**, and **Punchout** filters are combined. A supplier is listed only if it meets every filter that you select. Suppliers are listed based on the products that match the filters. When Source-to-Pay Integration Framework is installed, the punchout suppliers that are available to you are always listed, and these filters do not narrow them.

Suppliers are grouped under a letter by the first character of the supplier's legal name. The Categories list shows up to three levels of categories.

**Parent Topic:**[Using Shopping Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/use-shoppinghub-portal.md)

