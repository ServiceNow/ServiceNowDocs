---
title: Create a purchase order
description: You can create a purchase order. Purchase orders specify assets to order from a single vendor.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-service-management/procurement/t\_CreateAPurchaseOrder.html
release: australia
product: Procurement
classification: procurement
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 5
breadcrumb: [Procurement purchase order management for assets, Procurement, Asset Management common applications, IT Service Management]
---

# Create a purchase order

You can create a purchase order. Purchase orders specify assets to order from a single vendor.

## Before you begin

Role required: procurement\_admin or procurement\_user

## About this task

For example, an organization can create a purchase order to buy 20 laptop computers or 10 servers. Information on a purchase order enables physical and financial tracking of the assets that were ordered.

You can also use a transfer order if an asset is already owned by an organization. A transfer order is used to internally transfer assets from one stockroom to another instead of purchasing the assets. For example, a company stockroom in New York has five laptops that are needed in Boston. You create a transfer order to move the laptops from the New York stockroom to the Boston stockroom.

After you create a purchase order, the **Receiving Slip** related list is available on the Purchase Order form. A receiving slip is created manually or automatically when the item is received. The **Receiving Slip** related list shows all receiving slips related to the purchase order.

A receiving slip does not make the purchase order read-only. The fields you can edit depend on the purchase order status.

-   Requested: You can edit all fields except Number, Status, Total cost, Ordered, Received, and Initial request.
-   Ordered or Pending Delivery: Vendor, Ship to, PO date, Shipping, Terms, Ship rate, Requested by, Requested, and Contract fields are also read-only.
-   Received, Canceled, or Suspended: You can't edit any fields.

## Procedure

1.  Navigate to **All** &gt; **Procurement** &gt; **Orders** &gt; **Purchase Orders**.

2.  Select **New**.

3.  On the form, fill in the fields.

<table id="id_tjv_lqc_xwb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

The unique number identifying the purchase order.

</td></tr><tr><td>

Due by

</td><td>

The date by which the purchase order **Total cost** must be paid.

</td></tr><tr><td>

Vendor

</td><td>

The supplier to which the purchase order was issued.

</td></tr><tr><td>

Ship to

</td><td>

The stockroom to which the items on the purchase order should be shipped.**Note:** This field is required and you can't submit the purchase order without it. But it doesn't affect creating requisitions for software on Coupa.

</td></tr><tr><td>

PO date

</td><td>

The date on which the purchase order was created.

</td></tr><tr><td>

Status

</td><td>

The status of the purchase order: **Canceled**, **Ordered**, **Pending Delivery**, **Received**, **Requested**, or **Suspended**.**Note:** This field is read-only. The status changes as you process the purchase order, for example when you select **Order** or **Cancel**, or when you receive items. The system sets the status to **Pending Delivery** when assets are created before delivery.

</td></tr><tr><td>

Assigned to

</td><td>

The user to whom the purchase order is assigned.

</td></tr><tr><td>

Bill to

</td><td>

The location responsible for paying the purchase order **Total cost**.

</td></tr><tr><td>

Short description

</td><td>

A brief description of the purchase order.

</td></tr><tr><td class="sub-head" colspan="2">

General section

</td></tr><tr><td>

Shipping

</td><td>

The delivery method to be used when shipping the items on the purchase order.

</td></tr><tr><td>

Terms

</td><td>

The purchase order payment terms: **Credit**, **Net 30 days**, or **Net 90 days**.

</td></tr><tr><td>

Ship rate

</td><td>

The amount that must be paid for the delivery method specified in the **Shipping** field.

</td></tr><tr><td>

Total cost

</td><td>

The sum of all item costs on the purchase order and the shipping costs.

</td></tr><tr><td>

Description

</td><td>

A full description of the purchase order contents.

</td></tr><tr><td class="sub-head" colspan="2">

Details section

</td></tr><tr><td>

Initial request

</td><td>

The record number of the request that requires the items on the purchase order.

</td></tr><tr><td>

Requested by

</td><td>

The user requesting the items on the purchase order.**Note:**

The email ID or email address of the user requesting the items on the purchase order must be the same on both Coupa and ServiceNow Procurement application.

</td></tr><tr><td>

Requested

</td><td>

The date the user in the **Requested by** field requested the items on the purchase order.

</td></tr><tr><td>

Ordered

</td><td>

The date and time of clicking the **Order** button on the Purchase Order form.

</td></tr><tr><td>

Expected delivery

</td><td>

The date the items associated with the purchase order are expected to arrive in the stockroom identified in the **Ship to** field. This field can’t be edited when the purchase order has a **Status** of **Received**, **Canceled**, or **Suspended**. \(For more information about this field, see[Purchase order expected delivery date](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-asset-management/r_SetExpectDelDateOnPurchOrder.md).\)

</td></tr><tr><td>

Received

</td><td>

The date and time at which the purchase order status changed to **Received**.

</td></tr><tr><td>

Contract

</td><td>

The record number of the contract with the vendor from which the items on the purchase order are ordered.

</td></tr><tr><td>

Department

</td><td>

The department responsible for paying for the purchase order.

</td></tr><tr><td>

Budget number

</td><td>

The budget number related with the purchase order.

</td></tr><tr><td>

Vendor account

</td><td>

The vendor account related with the purchase order.

</td></tr></tbody>
</table>4.  Select **Submit**.


## What to do next

After you submit the purchase order, add the items you want to order, and then place the order.

1.  On the Purchase order line items related list, select **New** and add a line for each item.
2.  Select **Order**.

You can add lines only while the purchase order Status is Requested. The Order button appears after the purchase order has at least one line. When you select**Order**, the Status changes to Ordered, and the Ordered field is set.

-   **[Create a purchase order line item](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/procurement/t_CreateAPurchaseOrderLineItem.md)**  
After you save a new purchase order, you create purchase order line item records to specify the individual items to order.
-   **[Purchase order status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/procurement/r_FollowAPurchaseOrderStatus.md)**  
Purchase orders follow a specific life cycle. The **Status** field on the purchase order record is always read-only.
-   **[Purchase order expected delivery date](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/procurement/r_SetExpectDelDateOnPurchOrder.md)**  
The purchase order record and the purchase order line item record both contain the **Expected delivery** date field.
-   **[Cancel a purchase order](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/procurement/t_CancelAPurchaseOrder.md)**  
You can cancel purchase orders with a status of **Requested**, **Ordered**, or **Pending Delivery**.
-   **[Cancel a purchase order line item](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/procurement/t_CancelAPurchaseOrderLineItem.md)**  
You can cancel a purchase order line items with a status of **Requested**, **Ordered**, or **Pending Delivery**.
-   **[Reorder a purchase order](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/procurement/t_ReorderAPurchaseOrder.md)**  
You can reorder a purchase order that was canceled.
-   **[Reorder a purchase order line item](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/procurement/t_ReorderAPurchaseOrderLineItem.md)**  
You can reorder a purchase order line item that was canceled.

**Parent Topic:**[Procurement purchase order management for assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/procurement/c_UseProcurement.md)

**Related topics**  


[Track a request from the service catalog]()

[Cancel a request from the service catalog]()

[View and edit a catalog task]()

[Create an asset and reserve it for the requester]()

[Manage transfer orders](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/field-service-management/c_TransferOrders.md)

