---
title: Product selection overrides
description: Certain scenarios such as excluded suppliers and shopping control restrictions can override your product selection capability.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/sourcing-and-procurement-operations/product-selection-overrides.html
release: brazil
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Shopping cart, Using Shopping Hub, Use, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Product selection overrides

Certain scenarios such as excluded suppliers and shopping control restrictions can override your product selection capability.

## Excluded suppliers

If a supplier is marked as excluded in the **Relationship status** field under the **Relationship Summary** tab on the Supplier form view, the information is displayed under the respective purchase requisitions and purchase orders.

In your shopping cart, if you have any product from a excluded supplier, a message is displayed stating that the product has been removed and is no longer available for purchase. You can select the link in the message to view similar products from other suppliers, if they exist. An email with this information is also sent to your registered email. The visibility status of the removed product is updated to Supplier Excluded on the cart line.

## Shopping controls

A ShoppingHub administrator can set shopping controls to restrict your access to specific products.

In your shopping cart, if you have any such product that has restricted access, a message is displayed stating that the product has been removed and is no longer available for purchase. You can select the link in the message to view similar products from other suppliers, if they exist. The visibility status of such a product is updated to Product Access Denied on the cart line.

**Parent Topic:**[Shopping cart](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/shopping-cart.md)

