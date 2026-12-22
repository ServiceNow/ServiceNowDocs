---
title: Delivery address filtering at checkout
description: Removed delivery addresses are automatically filtered from the checkout address picker, ensuring shoppers see only active addresses when selecting delivery locations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/sourcing-and-procurement-operations/delivery-address-filtering-checkout.html
release: brazil
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 1
keywords: [address suppression, checkout, deleted addresses]
breadcrumb: [Saved delivery addresses, Shopping Hub, Explore, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Delivery address filtering at checkout

Removed delivery addresses are automatically filtered from the checkout address picker, ensuring shoppers see only active addresses when selecting delivery locations.

## How address filtering works

When a shopper removes a delivery address from their saved addresses, Shopping Hub marks the address record as deleted in the delivery locations table. The checkout address picker automatically filters out all addresses marked as deleted.

The checkout address picker displays only active delivery addresses:

-   Removed addresses do not appear in the picker
-   Active addresses appear without disruption
-   Filtering occurs automatically without shopper action

## Address visibility and restoration

Address visibility depends on the deletion status and context:

-   Removed addresses do not appear in the checkout address picker
-   Active addresses appear in the delivery location picker
-   Removed addresses remain visible in the organization address directory and can be re-added to the saved address list
-   Re-adding a removed address restores it as an active delivery option

## Cart line address reassignment

When a shopper removes a delivery address that is assigned to cart lines, Shopping Hub automatically reassigns those cart lines to a fallback address:

-   Primary fallback: The shopper's session deliver-to location \(if active\)
-   Secondary fallback: The shopper's account default delivery location

Reassignment applies only under these conditions:

-   The cart line is owned by the shopper
-   The cart line has a status of **Visible in cart** or **Purchasing later**
-   The cart has no cart header, or the cart header is in **Draft** or **Active** state

Carts in other states remain unchanged. Cart delivery records in the **sn\_shop\_cart\_delivery** table are not modified by the reassignment.

This ensures that no cart line references an invalid or deleted address when the shopper proceeds to checkout.

**Parent Topic:**[Managing saved delivery addresses](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/address-deletion-overview.md)

