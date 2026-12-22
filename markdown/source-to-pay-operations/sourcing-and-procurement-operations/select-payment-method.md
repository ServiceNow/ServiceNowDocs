---
title: Select a payment method
description: You can pay using one of your preferred payment methods or use another cost center to make the payment. You can even pay using multiple cost centers for the various products in your cart.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/select-payment-method.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-10-15"
reading_time_minutes: 2
breadcrumb: [Complete your checkout, Using Shopping Hub, Use, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Select a payment method

You can pay using one of your preferred payment methods or use another cost center to make the payment. You can even pay using multiple cost centers for the various products in your cart.

## Before you begin

To select a payment method for the products in your cart, you should have first selected appropriate delivery dates for them.

Role required: sn\_shop.shopper.

## Procedure

1.  On the Checkout page, select **Continue to payment method**.

    \[Omitted image "spo-continue-to-payment.png"\] Alt text: Reviewing items in the shopping cart before selecting a payment method.

    You can also select **Payment method** from the stepper pages to directly go to the page.

2.  In the Payment method section, select your preferred payment method.

    **Note:**

    -   Your preferred payment methods are displayed. These are stored in the backend in the sn\_shop\_payment\_method table with the preferred tags against these records. You can go with your default payment method, or choose to pay using another cost center, multiple cost centers, available credits, or paychecks, if need be. For more information on these, see [Payment method options](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/payment-method-options.md).
    -   Your default payment method is the payment method record that is marked as default for you. If you do not have one, it is created automatically from the cost center on your user record. If your user record has no cost center, a default payment method cannot be created. If the cost center on your user record changes, the payment method for your previous cost center is no longer your default, and a default payment method is created from your new cost center.
    -   For blanket order purchases, an information banner is displayed stating that payment methods will be determined when individual purchases are made against the blanket order.

## What to do next

When you are done selecting the payment method for the products in your cart, you must provide a reason for making this purchase. For more information, see [Provide a reason for your purchase](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/provide-reason-for-purchase.md).

-   **[Payment method options](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/payment-method-options.md)**  
As a shopper, you have the option to pay using one of your preferred payment methods or use another cost center. You even have the option to pay using multiple cost centers for the various products in your cart.

**Parent Topic:**[Complete your checkout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/complete-your-checkout.md)

