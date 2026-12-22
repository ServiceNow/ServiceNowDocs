---
title: Receive assets from inbound shipments at your stockroom in the Hardware Asset Workspace
description: Receive hardware and consumable assets from one or more shipments that are in transit to your stockroom in the Hardware Asset Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/receive-shipment-assets-ham.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Manage the receiving of assets at stockrooms, Inventory and stockroom operations, Use, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Receive assets from inbound shipments at your stockroom in the Hardware Asset Workspace

Receive hardware and consumable assets from one or more shipments that are in transit to your stockroom in the Hardware Asset Workspace.

## Before you begin

Role required:

-   To receive assets from all sources, including purchase order lines, you need the asset role.
-   To receive assets from non-purchase-order sources, you need the inventory\_user role.

## About this task

If you don't have the details of the assets you need to receive at your stockroom, you can view the list of assets that are on their way. You can then receive them. You can receive the complete quantity of consumables in the shipments, not a partial quantity.

Assets from an inbound shipment can be received under the following conditions:

-   The assets must have a value in at least one of the identifier fields required for the model category. For example, a Computer with a serial number and no asset tag can be received. If none of the required fields is filled, assets aren't received.
-   The assets must be in the In transit state and linked to a shipment record.
-   Enterprise assets can be received only if the Enterprise Asset Management application is activated.

The inbound shipment list shows shipment assets that have the stage In transit and a Ship to location that matches the location of the selected stockroom. The shipment stage isn't used. Shipments to other stockrooms and to user locations aren't listed.

When you receive a pallet child asset from the inbound shipment list, the asset keeps its **Parent** field value.

## Procedure

1.  Navigate to **Workspaces** &gt; **Hardware Asset Workspace** &gt; **Inventory**.

2.  Select the **All stockrooms** tab.

3.  Select the stockroom where you receive hardware or consumable assets.

4.  Select **Receive assets**.

5.  In the Receive assets dialog box, select **View all inbound assets**.

    A list of all shipment assets currently on their way to the stockroom is displayed.

    The following details of a shipment are displayed:

    -   **Asset**: Display name of the asset.
    -   **Stage**: Stage of the shipment.

        **Note:** Only shipments that are In transit are displayed.

    -   **Model categories**: Model grouping of the asset.
    -   **Quantity**: Number of assets to be received.
    -   **Asset tag**: Tag to track the asset.
    -   **Serial number**: Serial number of the asset.
    -   **Tracking number**: Identifier to track the shipment.
    -   **Source**: Details of the source workflow including the request number through which you’re receiving the asset. The source could be a transfer order line, a purchase order line, or a Return Merchandise Authorization \(RMA\) order line. Other sources include a reclaim line, a Zero Touch Refresh \(ZTR\) request, a Device as a Service \(DaaS\) RMA response order line, or any other workflow. For the result for each source, see [Receiving by source type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/stockroom-receiving-reference-ham.md).
6.  Select the shipment asset that you need to receive and then select **Receive**.


## Result

If the asset details are valid, the following changes occur:

-   The assets are received successfully.
-   The State of the assets changes from **In transit** to **In stock**, and the Substate of the assets changes from **Reserved** to **Available**.
-   The **Stockroom** field on the asset form is automatically updated with the stockroom at which you received the assets.
-   The Status of the shipment tasks associated with the assets changes to **Delivered**.

    The shipment shows Delivered when its first asset is received, even if other assets aren't received yet or one is invalid.

-   The receive tasks in the source workflows are automatically closed.

**Note:** If any of the asset details are invalid, an error message is shown in the **Alert** column for the corresponding asset record. You should resolve the error before receiving the assets.

**Parent Topic:**[Manage the receiving of assets at stockrooms in the Hardware Asset Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/manage-stockroom-receive-hws.md)

