---
title: Submit a quote
description: As a shopper or requester, when an existing quotation for a product or service that you're looking for doesn’t meet your expectation, you can get your own quote and submit it so that a requisition can be processed by the procurement team accordingly. You can submit a quote from Shopping Hub Home or directly from Employee Center.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/submit-quote.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Using Shopping Hub, Use, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Submit a quote

As a shopper or requester, when an existing quotation for a product or service that you're looking for doesn’t meet your expectation, you can get your own quote and submit it so that a requisition can be processed by the procurement team accordingly. You can submit a quote from Shopping Hub Home or directly from Employee Center.

## Before you begin

Role required: sn\_shop.shopper

## Procedure

1.  Navigate to **All** &gt; **ShoppingHub** &gt; **ShoppingHub Home**.

2.  Select **Don't see what you need?**.

    The Purchase requests page is displayed from the Employee Center catalogs.

    **Note:** To directly access from Employee Center, navigate to **Purchases and expenses** &gt; **Purchase requests**.

3.  Select **I need to submit a quote**.

4.  On the form, fill in the details.

<table id="table_hjz_1fd_flb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

First, search and add the supplier from the existing supplier list

</td><td>

List of all the available suppliers.

</td></tr><tr><td>

Can't find the supplier above? Add them here

</td><td>

Allows you to add a new supplier, who is then verified in the back-end before being added to the list of available suppliers.

</td></tr><tr><td>

Have you contacted this supplier about the products you're requesting?

</td><td>

If you’ve contacted the supplier already, select the appropriate option, and enter details of the supplier contact such as first and last names, job title, and registered email ID.For more information on adding suppliers, see:

-   From Platform: [Add a supplier](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/create-supplier.md).
-   From the supplier catalog: [Add a supplier contact using the supplier catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/enroll-contact-catalog.md).
-   From Source-to-Pay Workspace: [Add a supplier contact from the Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/add-supplier-contact.md).


</td></tr></tbody>
</table>5.  From **What are you buying?** select **Add** to add one or more goods, services, or both, by filling in the Add Row form.

<table id="table_ggp_ylj_vnb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Supplier part number \(ex: SKU, product ID\)

</td><td>

Unique product or service identifier, such as SKU.

</td></tr><tr><td>

Product/Service name

</td><td>

Details of the product or service.

</td></tr><tr><td>

Unit \(ex: box, each, ounces\)/Unit \(ex: fixed fee, per hour\)

</td><td>

Unit of measure of the product or service that you must buy.

</td></tr><tr><td>

Select the currency type for the quoted price

</td><td>

Currency type.

</td></tr><tr><td>

Unit price

</td><td>

Amount per unit of the product or service.

</td></tr><tr><td>

Quantity

</td><td>

Number of units of the product or service.

</td></tr><tr><td>

Tax

</td><td>

Estimated tax amount.

</td></tr><tr><td>

Shipping

</td><td>

Estimated shipping cost.

</td></tr><tr><td>

Total amount

</td><td>

Total amount to be paid, including tax and shipping.

</td></tr><tr><td>

When will this product be delivered?/When is the delivery?

</td><td>

Date when the product or service is needed by. Choose a delivery date or delivery period:-   **Specify a delivery date** if you have a specific date in mind for the delivery of the product.
-   **I am not sure** to select a time frame for the delivery of the product or service.
**Note:** You can select a date or date range that is in the past, present, or future. If you select a date range, you must enter some estimated start and end dates to proceed.

</td></tr><tr><td>

Where do you think you will have this delivered?

</td><td>

Delivery location of the product or service. You can use one of your saved addresses, in which case the primary saved address of the logged-in user is displayed. You can choose to deliver to a work address, in which case you must select who is receiving the item. You can also choose to deliver to somewhere else.

</td></tr><tr><td>

Cost center for payment

</td><td>

Payment method, which is defaulted to your cost center.

</td></tr><tr><td>

Additional comments

</td><td>

Any additional information that you may want to add.

</td></tr></tbody>
</table>6.  Select **Add**.

7.  In the **What project is this request for?** field, select the project for which this request is being raised.

    **Note:** This field is available only when you have the Project Costing for Sourcing and Procurement Operations \(sn\_spend\_ppm\) application installed, and also have the IT Project User role. For more information, see [Sourcing and Procurement Operations integration with Project Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/integration-psm-ppm.md).

8.  Provide the reason behind making the purchase.

9.  In the **Watchlist** field, select one or more users to be added to the watchlist of the purchase request.

    The users on the Watchlist receive email notifications when specific conditions are fulfilled and the purchase request status is updated. By default, you can add up to 20 users in the watchlist. You can modify this value by configuring the system properties. For more information, see [Add users to the watchlist of the purchase](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/add-users-watchlist-purchase.md).

10. Add attachments of your quote for verification.

11. Select **Save as Draft** if you want to save a draft in your requests and plan to complete it later.

12. Select **Submit**.


## What to do next

You can view the newly created purchase requisition details on the My Purchases page in ShoppingHub. Purchase lines are grouped based on whether the order type is standard or blanket. For more information on purchase line grouping, see [Purchase requisition merging](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/purchase-requisition-merging.md).

**Parent Topic:**[Using Shopping Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/use-shoppinghub-portal.md)

