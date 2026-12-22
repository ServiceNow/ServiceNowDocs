---
title: Edit a purchase line from a purchase requisition or order
description: You can edit and revise the quantity of a product or delivery location of a purchase line directly from a purchase requisition or order. You can also view the existing or current quantity or delivery date of the purchase requisition or order.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/edit-pur-req-line.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-11-19"
reading_time_minutes: 4
breadcrumb: [Purchase revision flows, Using Shopping Hub, Use, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Edit a purchase line from a purchase requisition or order

You can edit and revise the quantity of a product or delivery location of a purchase line directly from a purchase requisition or order. You can also view the existing or current quantity or delivery date of the purchase requisition or order.

## Before you begin

Role required: sn\_spend\_psd.requestor or shopper

## Procedure

1.  Navigate to **ShoppingHub Home** &gt; **My purchases**.

    Alternatively, you can edit a purchase from **Employee Center** &gt; **Purchase and Expense** &gt; **Purchase Requests** &gt; **Edit a purchase**. For more information, see [Edit a purchase line from a purchase requisition or order from Employee Center \(EC\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/edit-pur-req-emp-central.md).

2.  Select a purchase requisition or order and select **Edit**.

    \[Omitted image "spo-sh-select-po-and-edit.png"\] Alt text: Selecting a purchase order and editing it.

    You can also select the **More options** icon on the line and select **Edit** to modify the details of the purchase requisition or order.

    \[Omitted image "spo-edit-purchase-order.png"\] Alt text: Editing a purchase order fromMore options on a purchase line.

    **Note:** Remember that the **Edit** option isn’t available for purchases in the Closed state.

    The Edit a purchase page is displayed with the available purchase lines.

    \[Omitted image "spo-sh-edit-a-purchase-form.png"\] Alt text: Available purchase lines when you edit the details of the purchase requisition or order.

3.  Select the Open Preview icon to edit the quantity or delivery location of the purchase line.

    \[Omitted image "spo-sh-open-preview-po.png"\] Alt text: Open preview.

    The delivery location available for selection is filtered based on the countries supplier can deliver to.

4.  You can update the following details.

    \[Omitted image "spo-preview-purchase-line.png"\] Alt text: Editing and revising the quantity of a product or delivery location of a purchase line directly from a purchase order.

    **Note:** If it's a product, you will see Current delivery date and New delivery date fields, and if it's a service, you will see Current start date, New start date, Current end date, and New end date.

    For goods, we will show the fields related to delivery dates, for service lines, we show the fields related to service dates.

<table id="choicetable_xc4_3x3_fdc"><thead><tr><th align="left" id="d68827e200">

Field

</th><th align="left" id="d68827e203">

Description

</th></tr></thead><tbody><tr><td id="d68827e209">

**Current Quantity**

</td><td>

Displays the existing or current numerical quantity of the product to purchase.The current quantity can be viewed but not edited.

</td></tr><tr><td id="d68827e221">

**New Quantity**

</td><td>

Update the new numerical quantity of the product to purchase.You can view existing quantity by referring to the Current Quantity field.

</td></tr><tr><td id="d68827e232">

**Current delivery date**

</td><td>

**Important:** This field is applicable only for products.

Displays the existing or current delivery date of the product.The current delivery date can be viewed but not edited.

</td></tr><tr><td id="d68827e249">

**New delivery date**

</td><td>

**Important:** This field is applicable only for products.

Update the delivery date of the product according to your preference.

</td></tr><tr><td id="d68827e264">

**Current start date**

</td><td>

**Important:** This field is applicable only for services.

Displays the current start date of the service.The current start date can be viewed but not edited.

</td></tr><tr><td id="d68827e280">

**New start date**

</td><td>

**Important:** This field is applicable only for services.

Update the new start date of the service.

</td></tr><tr><td id="d68827e294">

**Current end date**

</td><td>

**Important:** This field is applicable only for services.

Displays the current end date of the service.The current end date can be viewed but not edited.

</td></tr><tr><td id="d68827e310">

**New end date**

</td><td>

**Important:** This field is applicable only for services.

Update the new end date of the service.

</td></tr><tr><td id="d68827e324">

**Would you like to edit something else?**

</td><td>

-   Select **Yes** if you want to edit something on the purchase order.
-   Select **No** if you don't have anything to update on the purchase order.


</td></tr><tr><td id="d68827e348">

**Why are you editing this purchase?**

</td><td>

Enter the reason for editing the purchase requisition or order.

</td></tr><tr><td id="d68827e358">

**Add attachments**

</td><td>

Browse and select the related attachments for updating the purchase requisition or order.

</td></tr></tbody>
</table>5.  Select **Submit**.

    The purchase line is updated with the changes.


## What to do next

**Note:** If the **Edit** option isn't available on a purchase, check the following:

-   The Edit user actions are active in the ShoppingHub Configuration records.
-   The user has the `sn_shop.shopper` or `sn_shop.shopping_hub_admin` role. Only users with one of these roles can read the configured user actions.
-   If the user is shopping on behalf of another user, the `sn_spend_uib.purchased_behalf.enable.card_actions` property is set to true, or the purchase belongs to the user they are shopping as.

For more information, see [Enable user actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/config-shoppinghub-request-revisions.md).

**Parent Topic:**[Purchase revision flows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/purchase-revision-flows.md)

