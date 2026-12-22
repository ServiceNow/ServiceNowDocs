---
title: Create purchase requisition from the Asset Management Workspace
description: As an asset manager, use SPO's purchasing flow from the Asset Management Workspace to complete checkout when the requested item has contractual pricing.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/itam-spo-quick-checkout.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-10-15"
reading_time_minutes: 2
breadcrumb: [Create SR or PR from Asset Management Workspace, Sourcing and Procurement Operations and Asset Management integration, Integrate, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Create purchase requisition from the Asset Management Workspace

As an asset manager, use SPO's purchasing flow from the Asset Management Workspace to complete checkout when the requested item has contractual pricing.

## Before you begin

Role required: sn\_spend\_asset.spo\_shopper

## About this task

This task describes the options you need to select and the information you need to provide after you select **Request items and checkout** when the requested item has an associated price.

## Procedure

1.  Complete steps 1 through 10 as described in [Create Sourcing Request or Purchase Requisition in SPO via Asset Management Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/spo-itam-submit-requests.md).

2.  Submit sourcing request for items without price.

3.  On the Delivery location page, select a delivery location from the **Delivery location** list.

    \[Omitted image "itam-spo-qco-delivery-loc.png"\] Alt text: Delivery location page.

4.  Select **Deliver to additional locations** to add additional delivery locations and specify the purchase quantity.

5.  Select **Continue to delivery date**.

6.  On the Delivery date page, select any of the following options:

    -   **Get as soon as** \(an estimated date auto-populates based on the current date\)
    -   **On a specific date**
    \[Omitted image "itam-spo-qco-delivery-date.png"\] Alt text: Delivery date page.

7.  Select **Add another delivery date** to add another delivery date.

8.  Select **Continue to Payment method**.

9.  On the Payment method page, you can retain the selected cost center or select any of the following options:

    -   **Use another cost center**
    -   **Pay with multiple cost centers**
    \[Omitted image "itam-spo-qco-payment.png"\] Alt text: Payment method page.

    **Note:** If the requester has a default payment method, which is the payment method record with the default cost center, that payment method is selected automatically and the payment options are disabled. The options are available only when the requester has no default payment method.

10. Select **Continue to purchase reason**.

11. On the Reason for purchase page, do the following:

    -   In the **Reason for purchase** field, enter a reason for making this purchase.
    -   Select **+Add file** to add any attachments to this purchase.
    -   In the **Watchlist** field, ad individuals who you want notified if any updates are made to this purchase.
    \[Omitted image "itam-spo-qco-purchase-reason.png"\] Alt text: Reason for purchase page.

12. Select **Complete checkout**.

    A purchase requisition is created for the requested items in SPO.


## What to do next

The Procurement Specialist reviews the requisition in the Source-to-Pay Workspace and converts it into a purchase order.

**Note:** The PO created in SPO \(sn\_shop\_purchase\_order table\) references the corresponding PO generated in Asset Management \(procure\_po table\). The Asset Manager can monitor the progress of the SR, PR, and PO by closely tracking the PO within Asset Management.

If the asset manager has the Shopping Hub shopper role \(sn\_shop.shopper\), they can also view the status of their request directly in Shopping Hub.

The end user who submitted the original RITM continues to track and monitor the request status on the RITM record. Statuses between SPO and Asset Management objects are synchronized so that updates appear in real time.

**Parent Topic:**[Create Sourcing Request or Purchase Requisition in SPO via Asset Management Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/spo-itam-submit-requests.md)

