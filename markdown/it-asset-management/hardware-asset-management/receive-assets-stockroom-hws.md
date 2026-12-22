---
title: Receive a hardware asset at a stockroom in the Hardware Asset Workspace
description: Receive a single hardware asset that has arrived at your stockroom, whether it's part of a workflow or not, in the Hardware Asset Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/receive-assets-stockroom-hws.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 7
breadcrumb: [Manage the receiving of assets at stockrooms, Inventory and stockroom operations, Use, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Receive a hardware asset at a stockroom in the Hardware Asset Workspace

Receive a single hardware asset that has arrived at your stockroom, whether it's part of a workflow or not, in the Hardware Asset Workspace.

## Before you begin

Role required:

-   To search for an asset and receive it, you need the inventory\_user or asset role.
-   To create an asset while receiving from a purchase order, Refresh, or blank source ticket, you need the asset role. This role provides create access on the Asset \[alm\_asset\] table.

## About this task

This task enables you to receive assets in the following scenarios:

-   **Receiving a hardware asset with an existing record**

    When you’re receiving a hardware asset from workflows such as a transfer order or Return Merchandise Authorization \(RMA\), the asset record exists in your ServiceNow instance. For example, a repaired asset arrives at your stockroom. You can search for the existing asset record using the Asset tag or the Serial number and then receive the asset. This action automatically closes the receive task of the source workflow.

-   **Receiving a new hardware asset at your stockroom**

    When you're physically receiving a new hardware asset at your stockroom, it's likely that the asset record isn't present in your ServiceNow instance. You can receive new assets through workflows like a purchase order, hardware asset refresh, or RMA with a replacement asset. Through this task, you can create an asset record and associate it with the source workflow, which automatically closes the receive task linked to the source workflow.

-   **Receiving an independent hardware asset**

    You can receive a hardware asset that isn't part of any workflow and has arrived at your stockroom.

-   **Receiving a returned asset from a reclaim, a Zero Touch Refresh \(ZTR\) request, or a Device as a Service \(DaaS\) RMA response order**

    For a reclaim with the ship method, search for the asset and receive it; the receive task closes. For a reclaim with the drop-off or pick-up method, receiving the asset puts it in stock in the stockroom. The reclaim receive task and line stay open until you close them manually. For the ZTR and DaaS results, see [Receiving by source type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/stockroom-receiving-reference-ham.md).


**Important:** You can also receive an enterprise asset only if the Enterprise Asset Management application is activated.

If the asset is a child of a pallet, receiving it clears its **Parent** field. An asset that is a child of an asset bundle can't be received.

An asset without an open shipment is set to In stock in the selected stockroom even if it is already In stock in another stockroom. The success message is shown and the asset moves to the stockroom that you selected.

## Procedure

1.  Navigate to **Workspaces** &gt; **Hardware Asset Workspace** &gt; **Inventory**.

2.  Select the **All stockrooms** tab.

3.  Select the stockroom where you receive the hardware asset.

4.  Select **Receive assets**.

5.  Find the hardware asset that you need to receive.

    1.  In the Receive assets dialog box, enter the Asset tag or the Serial number of the asset that you need to receive in the search field.

    2.  Select **Search**.

        -   If the asset record is found, it appears in the Assets list.

            **Note:**

            The following asset details are displayed:

            -   **Display name**
            -   **Model category**
            -   **Asset tag**
            -   **Quantity**
            -   **State**
            -   **Stockroom**
            -   **Location**
        -   If the asset record isn't found, a message appears indicating that the asset isn't found, along with an option to create the asset record.
6.  Receive the hardware asset in your stockroom.

    -   If the asset record is found in the Assets list, select the asset record and then select **Receive**.
        -   **Result**
            -   The State of the asset changes from **In transit** to **In stock**. If the asset is in another state, it is also set to In stock.
            -   The **Stockroom** field on the asset form is automatically updated with the stockroom at which you received the asset.
            -   The receive task in the source workflow associated with the asset that you received is automatically closed only when the asset has an open shipment.
    -   If the asset record isn't found, create one to receive.
        1.  Select **Create asset**.
        2.  In the Create asset dialog box, enter the details.

<table id="table_ftz_wcs_pfc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Model

</td><td>

Specific product model of the asset.

</td></tr><tr><td>

Model Category

</td><td>

Model grouping of the asset.

</td></tr><tr><td>

Serial Number

</td><td>

Serial number of the asset.**Note:** Depending on the Model Category that you selected, this field is either required or optional. For instance, Serial number is required for Computer model category.

Unique fields that are required on the asset records are defined by the identification rules on the associated CI classes defined in the Identification and Reconciliation engine \(IRE\). When you create an asset whose model category is linked to a CI class with an identification rule, provide at least one unique identifier. Examples include Asset tag, Serial number, and MAC address.

</td></tr><tr><td>

Asset Tag

</td><td>

Tag to help track the asset.**Note:** The asset tag isn't checked for duplicates, so search before you create an asset.

</td></tr><tr><td>

Mac Address

</td><td>

MAC address of the asset.Required only if the identification rule for the model category includes MAC address.

**Note:** At least one identifier field is needed, not all of them.

</td></tr><tr><td>

Stockroom name

</td><td>

Name of the stockroom that you selected to receive the asset.This field is automatically populated.

</td></tr><tr><td>

Source type

</td><td>

Source workflow to which the asset that you’re receiving belongs.-   To receive the asset from a purchase order, select **PO**.
-   To receive the asset from the RMA flow, select **Asset RMA**.
-   To receive the asset through the hardware asset refresh flow, select **Refresh**.
-   To receive an enterprise asset from an RMA order, select **Enterprise RMA**.
-   To receive an enterprise asset from a recall, select **Recall**.
**Note:** The **Enterprise RMA** and **Recall** options appear only if the Enterprise Asset Management application is activated.

</td></tr><tr><td>

Source ticket

</td><td>

Request number of the source workflow that's associated with the asset that you need to receive.-   To receive an asset from a purchase order or hardware asset refresh order, select the associated purchase order \(PO\) line number.
-   To receive an asset from an RMA order, select the associated RMA line number.
-   To receive an enterprise asset from a recall, select the associated reclaim line number.
**Note:** Source tickets are displayed based on the model and source type that you selected.

An RMA line is accepted only for an off-site line with vendor action Replace and an open receive task. A PO line must be valid and not already received.

</td></tr></tbody>
</table>            **Important:**

            Providing the Source type and Source ticket details is optional when creating an asset record. However, including these details links the hardware asset to the source workflow. This link results in the automatic closure of the Receive task in the source workflow when the asset is created. If you don't include these details, the asset record is still created, but you should close the Receive task manually in the source workflow.

            Note the following points before you consider creating an asset record:

            -   If you're receiving an asset from an RMA workflow, you can create an asset record first. Later, you can manually add the details of this asset in the Asset RMA receive task, and then close the task.
            -   If you're receiving an asset from a purchase order, you can create an asset record for the asset you physically received. However, you can't receive the same asset later through the Receive task on the purchase order.
            -   If you create the asset without a source ticket and a duplicate serial number exists, the asset isn't created.
            -   If you receive a consumable with the same model, model category, stockroom, state, substate and other attributes as an existing record, the quantities merge into that record.
        3.  Select **Create**.
        -   **Result**
            -   The asset State changes to **In stock**, and the Substate depends on how you receive the asset:
                -   If you search for and receive an asset with no shipment, the existing Substate stays unchanged. This includes reclaim, drop-off, and pick-up.
                -   If you search for and receive an asset from a reclaim that uses the ship method, the Substate changes to Pending repair.
                -   If you search for and receive an asset from a DaaS RMA response order, the Substate changes to Pending evaluation.
                -   If you search for and receive a returned ZTR asset, the Substate is empty.
                -   If you create an asset while receiving, the Substate is Available. This applies with or without a source, such as a purchase order, RMA replacement, or recall.
            -   The **Stockroom** field on the asset form is automatically updated with the stockroom at which you received the asset.
            -   The receive task in the source workflow is automatically closed only if you provided the Source type and Source ticket details.

**Parent Topic:**[Manage the receiving of assets at stockrooms in the Hardware Asset Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/manage-stockroom-receive-hws.md)

