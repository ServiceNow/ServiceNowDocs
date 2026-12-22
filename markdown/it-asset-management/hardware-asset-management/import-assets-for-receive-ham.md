---
title: Import and receive assets in bulk at your stockroom in the Hardware Asset Workspace
description: Receive multiple hardware and consumable assets at your stockroom by importing the asset records using an Excel template in the Hardware Asset Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/hardware-asset-management/import-assets-for-receive-ham.html
release: australia
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 7
breadcrumb: [Manage the receiving of assets at stockrooms, Manage stockrooms, Use, Hardware Asset Management, IT Asset Management, Asset Management]
---

# Import and receive assets in bulk at your stockroom in the Hardware Asset Workspace

Receive multiple hardware and consumable assets at your stockroom by importing the asset records using an Excel template in the Hardware Asset Workspace.

## Before you begin

Role required: ham\_admin

## About this task

This task enables you to receive assets with existing records, and also new assets, only if you have provided valid asset details in the template.

When you import a template with asset details, extensive validation is performed on each row. The records from the template and the validation results are stored in the Import asset row \[sn\_itam\_cmn\_import\_asset\_row\] table.

**Note:** The **sn\_itam\_common.receive\_assets\_batch\_size** system property determines how many asset records are processed at once when logging imports and receiving jobs. By default, the system handles 1,000 asset records per batch. With the admin role, you can adjust this number to optimize the system performance and handle large volume of assets. This system property supports domain separation by using the application property.

The asset data validation takes care of the following points:

-   A row that has a value in Parent asset gets the status Import error. Import the parent asset; the child asset is updated with the tag and serial number from its row after the parent is received.
-   Enterprise assets can only be received if the Enterprise Asset Management application is activated.
-   Operational Technology \(OT\) assets can only be received if the OT Asset Management application is activated.
-   You can receive assets only if the required fields are provided, the asset quantity is valid, and the Source type and Source ticket details are valid. For the quantity rules, see [Quantity validation for imports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/stockroom-receiving-reference-ham.md).
-   You can receive assets from purchase order lines only starting with the Zurich release.
-   Asset whose model doesn't match the model in the purchase order line can't be received.
-   Asset bundles can't be received.
-   If the file repeats a serial number, the import accepts the first row. Later rows with that serial number show Import error.
-   The import doesn't check the state of an existing asset. Assets that are In stock are Ready to receive. Retired, Installed, or Disposed assets show no alert.
-   The import is not limited to the stockroom you selected. Receive moves assets \(other than purchase order line rows\) to the stockroom of the import record. Include only your stockroom's assets in the file.

## Procedure

1.  Navigate to **Workspaces** &gt; **Hardware Asset Workspace** &gt; **Inventory**.

2.  Select the **All stockrooms** tab.

3.  Select the stockroom for which you want to receive hardware or consumable assets.

4.  Select **Import receiving log**.

5.  Prepare the asset data for import, and then proceed with the import.

    1.  Download, update, and save the asset import template.

        1.  Select **Download Template**.
        2.  Fill in the template with the details of the assets that you want to import and receive.

            The template has the following columns:

            -   **Asset tag** and **Serial number**: These fields are used to determine whether the asset record exists in your ServiceNow instance or not. The required identifiers depend on the model category. A row must have at least one of them. If none is filled, the row shows Receive error.
            -   **Model category**, **Model name**, and **Model number**: The fields required to validate an asset record depend on the model category. For example, the Computer model category requires a serial number, and you can receive assets of that category only if you provide it. If the system doesn't find the asset record, it requires the model fields to create one from the Asset tag and Serial number values in the template.
            -   **Quantity**: Enter 1 for hardware assets. For consumables, enter the full quantity of the source line. You can't receive a partial quantity of consumables. For the checks, see Quantity validation for imports.
            -   **Manufacturer**: Asset manufacturer.
            -   **Source type**: The source type is the workflow through which you’re receiving the asset. You should enter values that correspond to the workflows, such as the following:

                -   `TOL` for transfer order line
                -   `POL` for purchase order line
                -   `RMAL` for Return Merchandise Authorization \(RMA\)
                -   `RECL` for reclaim line
                -   `ZTR` for Zero Touch Refresh request
                -   `DAAS` for Device as a Service \(DaaS\) RMA response order line
                For the result and limitations of each source type, see [Receiving by source type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/stockroom-receiving-reference-ham.md).

                **Note:** This field is required for a consumable asset so that the correct asset is identified and received.

            -   **Source ticket**: The request number of the source workflow that's associated with the asset that you want to receive.Examples include the TO line number, PO line number, RMA line number, reclaim line number, ZTR request number, and DaaS RMA response order line number.

                **Note:** Source type and Source ticket are both required for a consumable asset. If either is missing, the row shows Receive error. The alert is shown alone, even when the quantity is also wrong.

            -   **Reserved for**: Applies only to purchase order lines. For existing assets, the import ignores this column.
            -   **Parent asset**
            -   **MAC address** and **OT entity**: These fields are required to identify and receive OT assets.
            **Note:** Don't remove or rename columns. The system matches columns by header name, and the match isn't case-sensitive. A column with an unknown header is ignored without an error. A removed column is treated as blank. The system validates each row on its own, so valid and invalid rows can be in the same file. A file with no data rows isn't rejected and shows 0 rows.

        3.  Save the template.
    2.  On the Create New Import asset data form, fill in the details.

        1.  In the **Name** field, provide a name for the asset import record.
        2.  Select **Attach file** and then select the asset import template that you created in step a.
    3.  Select **Import**.

        -   The **Import asset data rows** tab is displayed, showing all the asset record rows that were imported through the Excel template.

            **Note:** Depending on the number of records being processed, it might take some time for the asset records to appear in the Import Asset Data Rows tab.

        -   The **Status** column indicates whether the asset is ready to be received. For the row statuses, the import record statuses, and the counters, see [Import statuses and counters](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/stockroom-receiving-reference-ham.md).
        -   The **Alert** column provides details about any errors and the steps that you should take to resolve them and successfully receive the asset. For the alerts and their causes, see [Alerts and ignored columns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/stockroom-receiving-reference-ham.md).
        **Note:** You can proceed to receive assets with a status of Ready to receive or Asset not found.

        Rows with Receive error or Import error can still be selected, but the receive action does not process them and no assets are received. Correct the data in your template and create an import record to import the corrected template.

6.  Receive assets at your stockroom.

    1.  Select the import data rows corresponding to the assets that you want to receive.

    2.  Select **Receive**.

        **Note:** The message indicating that the receiving assets is in progress is shown when the job is queued and isn't removed when the receiving finishes. Check the row status and the import counters instead. Rows stay Ready to receive until the job updates them.

    If you received the assets with Status Ready to receive, the following changes happen:

    -   The State of the assets changes from **In transit** to **In stock**, and the Substate of the assets changes from **Reserved** to **Available**.
    -   The **Stockroom** field on the asset form is automatically updated with the stockroom at which you received the assets.
    -   The receive tasks in the source workflows associated with the assets that you received are automatically closed.
    If you received the assets with Status Asset not found, the following changes happen:

    -   Asset records are created with State as **In stock** and Substate as **Available**.
    -   The **Stockroom** field on the asset form is automatically updated with the stockroom at which you received the assets.
    -   The receive task in the source workflow is automatically closed only if you provided the Source type and Source ticket details.
    For how the import matches purchase order line rows, see [Receiving purchase order lines by import](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/stockroom-receiving-reference-ham.md).


**Parent Topic:**[Manage the receiving of assets at stockrooms in the Hardware Asset Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/manage-stockroom-receive-hws.md)

