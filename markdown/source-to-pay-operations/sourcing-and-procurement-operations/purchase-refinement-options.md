---
title: Purchase refinement options
description: You can refine your purchases through filtering, sorting, searching, and perform actions from the My purchases landing page.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/purchase-refinement-options.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Shopping Hub, Explore, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Purchase refinement options

You can refine your purchases through filtering, sorting, searching, and perform actions from the My purchases landing page.

## Filter

You can filter your orders by:

-   **Open**: All purchase lines that are not in the state Closed Rejected, Closed Canceled, Closed Complete, or Closed No Decision, and the parent sourcing request, negotiation, purchase requisition not in any of the respective closed states. This option is default.
-   **Supplier Evaluation**: All active purchase lines associated to an active sourcing request.

    **Note:** Active purchase lines refer to those that are not in the state Closed No Decision, Closed Rejected, or Closed Canceled. Whereas active sourcing requests refer to those not in the state Closed No Decision or Closed Complete.

-   **Processing Purchase**: All active purchase lines associated to a purchase requisition that are in the state Pending Review, Pending Approval, Awaiting Task Completion, or Final Review.
-   **Purchased**: All purchase order lines that are not in the state Closed Complete, Closed Paid, or Closed Canceled.
-   **Pre-approved Purchases**: All lines associated with a purchase requisition or purchase order that has an order type of blanket, and is not in the state Closed Canceled or Closed Rejected. Where a purchase order line exists, the corresponding purchase line is not visible.
-   **Closed**:
    -   All purchase order lines that are in the state Closed Complete, Closed Paid, or Closed Canceled.
    -   All purchase lines that are in the state Closed Rejected, Closed Canceled, Closed Complete, or Closed No Decision.
    -   Where a purchase order line exists, the corresponding purchase line is not visible.
-   **All**: All the orders, irrespective of their state. Where a purchase order line exists, the corresponding purchase line is not visible.

## Sort

You can sort your orders by:

-   **Recently Updated**: Sort by the last updated date of the purchase line or purchase order line, whichever is the primary record. This option is default.
-   **Date Submitted**: Sort by the created date of the purchase line or purchase order line, whichever is the primary record.
-   **Upcoming deliveries**:
    -   When a purchase line is related to a purchase requisition or sourcing request, sort by the earliest to the latest date based on the following criteria:
        -   The expected delivery date of a line with product type as good or the start date of a line with product type as service.
        -   The start date for a blanket line.
    -   For purchase orders, sort by the earliest to the latest date based on the following criteria:
        -   The expected delivery date of a line with product type as good or the start date of a line with product type as service.
        -   The start date for a blanket line.

## Search

To search for a specific purchase, enter relevant keywords or purchase numbers. Keyword search is performed on top of the existing filter criteria that you have selected.

The following fields are searchable:

-   **Number**
-   **Short description**
-   **Supplier**
-   **Supplier product**
-   **Delivery location**
-   **Expected delivery date**
-   **Start date**
-   **End date**
-   **State**

## Tabs

As a shopper, you can organize the purchases info into tabs for better visibility and operational ease. You can track the progress of all your purchases, service requests, purchase orders, supplier info, status, and other associated fields from a unified location at the header or line level information:

-   **View by purchase:**View your purchasing activity at the purchase level — a multi item order from a supplier, an entire requisition, and sourcing requests.
-   **View by item:**View your purchasing activity at the item level — each individual item ordered is displayed separately.

You can select the associated cards, view the details, and perform available actions.

## User actions

You can perform the following actions from my purchase list page. Select the more options icon to see the available actions based on the state of the purchase.

-   **Edit**: Revise the quantity or location for your purchases.

    **Note:** This option is not available for bundled products.

-   **Cancel**: Cancel the purchases.
-   **Add to cart**: Add all the products and line items again to your cart.
-   **View your purchase**: View product summary, delivery date and location, and other details.
-   **View product details**: See the details of the product.
-   **Purchase details**: See the purchase order number. You can cancel the purchase or reorder from the purchase details page.

This list of actions changes based on the state of the order.

**Parent Topic:**[Shopping Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shopping-hub-overview.md)

**Related topics**  


[Shopper to-dos](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/shopper-todos.md)

