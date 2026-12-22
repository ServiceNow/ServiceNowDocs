---
title: Create a disposal order in the Enterprise Asset Workspace
description: Create a disposal order to dispose of assets that have reached the end of their life cycles or are no longer functional.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/enterprise-asset-management/create-eamdisposal-order.html
release: australia
product: Enterprise Asset Management
classification: enterprise-asset-management
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 9
breadcrumb: [Create and manage enterprise asset inventory, Managing enterprise asset inventory and contracts, Enterprise Asset Management, Asset Management]
---

# Create a disposal order in the Enterprise Asset Workspace

Create a disposal order to dispose of assets that have reached the end of their life cycles or are no longer functional.

## Before you begin

Role required: sn\_eam.enterprise\_admin or sn\_eam.enterprise\_asset\_manager

## About this task

Only assets that are associated with enterprise or palletmodels can be disposed of using an enterprise disposal order.You can add simple assets; multi-component assets, which include pre-assembled and user-assembled assets; pallet assets with children; and consumables to an enterprise disposal order.

**Note:** If you add a multi-component asset or a pallet asset with children to a disposal order, its child assets are added with it. Any changes that you make to the parent asset are automatically applied to all child assets until the Asset departure task is closed.

To add a consumable to a disposal order, you must first mark it for disposal by opening the consumable record, selecting **Mark for disposal**, and entering the quantity to dispose of. The quantity can’t be more than the total quantity of the consumable. To return a marked consumable to stock, you must select **Cancel from Disposal**.

Use the Flow Designer application to create the disposal flow to take you through the entire asset disposal order process.

The disposal order goes through various stages before it’s completed. Each stage is associated with a disposal task. To move through the various stages, close each task until you reach the last stage. After you complete the last task, the disposal order is complete. For more information about the disposal order stages, see disposal order stages.

**Note:** You can cancel a disposal order only while it’s in the Draft, Scheduling, or Transit stage. You can't cancel disposal orders that are in the Confirmation stage.

You can cancel a task that is in the Draft, Scheduling, or Transit stage by selecting **Closed Incomplete** from the **State** drop-down list and then closing the task. Closing a task as incomplete cancels the disposal order.

## Procedure

1.  Navigate to **Enterprise Asset Workspace** &gt; **Inventory** &gt; **Disposal orders**.

2.  Select **New**.

3.  On the form, fill in the fields.

<table id="table_vcd_y2k_psb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

Reference number of the disposal order.

</td></tr><tr><td>

Stockroom

</td><td>

Stockroom where the asset is disposed from.

</td></tr><tr><td>

Location

</td><td>

Location of the stockroom where the asset gets disposed from. This field populates automatically based on the stockroom that you select in the **Stockroom** field.

</td></tr><tr><td>

Assigned to

</td><td>

Person responsible for disposing of the asset.

</td></tr><tr><td>

Stage

</td><td>

Current stage of the disposal order.

</td></tr><tr><td>

Vendor

</td><td>

Vendor that you want to dispose the asset to.

</td></tr></tbody>
</table>4.  Select **Save**.

    The new disposal order is created and then the disposal order workflow triggers.

5.  On the **Details** tab of the disposal order, fill in the fields in the Pickup Details section.

    |Field|Description|
    |-----|-----------|
    |Scheduled date|Date when you want to dispose of the asset.|
    |Pickup contact name|Name of the person from the vendor who will pick up the asset to dispose of.|
    |Pickup details|Details of the pickup.|
    |Additional info|Any message you want to add.|

6.  Select **Save**.

7.  On the **Disposable Assets** tab, select **Add** to select the assets that you want to dispose of.

    The Add assets dialog box opens.

8.  In the dialog box, select the check box for each asset that you want to dispose of and then select **Add**.

    Only assets that meet the following conditions appear in the list:

    -   The asset is in the In stock state and Pending disposal, Pending resale, Pending repair, or Defective substate.
    -   The asset resides in the stockroom that you specified for the disposal order.
    -   The asset isn’t part of another disposal or resale order.
    -   The asset belongs to an asset class that your user role can access.
    -   The asset has no parent asset, unless the parent is a pallet asset.
    -   If the asset is a consumable, it is marked for disposal.
    The dialog box closes and then selected assets are added to the **Disposable Assets** tab. If you add a pallet asset or a multi-component asset, its child assets are also added.

9.  On the **Enterprise Disposal Tasks** tab, select the Verify Assets task.

10. In the Enterprise Disposal Tasks page, select the assets that you want to dispose of and select **Verify**.

11. Select **Close task**.

    **Note:** You can't add additional assets to the disposal order after you complete and close the Verify Assets task.

    To close this task, you must verify every asset that you want to dispose of. If no assets are verified, the `No Disposable assets have been verified.` error message appears. If only some assets are verified, an error message appears, indicating how many assets were verified. The error message also asks you to verify or cancel the remaining unverified assets before you close the task.

    The state and substate of each asset changes to In stock and Pending disposal. The disposal order moves to the Scheduling stage and then the Schedule pickup task automatically appears in the **Enterprise Disposal Tasks** tab.

12. Select the Schedule pickup task and in the **Vendor** and **Scheduled date** fields, enter the values that you want.

13. Select **Close Task**.

    The disposal order moves to the Transit stage and then the Asset departure task automatically appears in the **Enterprise Disposal Tasks** tab.

14. Select the Asset departure task and in the **Vendor**, **Scheduled date**, **Vendor order ID**, **Pickup contact name** fields, enter the values that you want.

15. Select the assets that you want to dispose of and in the **Actions on selected rows** picker, select **Depart**.

16. Select **Close Task**.

    To close this task, you must depart all verified assets. If any assets are verified but not departed, an error message appears, asking you to depart or cancel those assets. The Enterprise Asset Management application automatically cancels all unverified assets.

    The state and substate of each asset changes to In transit and Pending disposal. The Enterprise Asset Management application removes all parent-child relationships between assets and then creates a shipment for the departed assets. The disposal order moves to the Confirmation stage and then the Vendor confirmation task automatically appears in the **Enterprise Disposal Tasks** tab.

17. Select the Vendor confirmation task and then select **Close Task**.

    The disposal order moves to the Documentation stage and then the Disposal Documentation task automatically appears in the **Enterprise Disposal Tasks** tab.

18. Select the Disposal Documentation task and then specify the disposal method for each asset.

    To close this task, you must dispose of each asset using a supported disposal method.

    You can specify the disposal method for each asset individually or for multiple assets in one go.

    -   To specify the disposal method for each asset individually, use the following steps:
        1.  On the **Disposable Assets** tab of the Disposal Documentation task, select the check box for each asset that you have disposed of.

            **Note:** If your disposal order contains any multi-component assets or pallet assets with children, the Enterprise Asset Management application automatically removed the parent-child relationships within those assets when you closed the Asset departure task. Any changes that you make to a parent asset no longer apply automatically to its child assets. You must select the check box for each asset that you have disposed of, regardless of whether it's a parent or child asset.

        2.  Select one of the following disposal methods for the selected assets:

            -   **Sell**: Ownership of the selected assets has been transferred to a buyer. For example, reselling assets to a third-party.

                **Note:** For more information on reselling assets, see [Create an asset resale flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/enterprise-asset-management/enterprise-asset-resale-flow.md).

            -   **Dispose**: The selected assets have been removed permanently from service. For example, scrapping, recycling, or destroying assets.

                **Note:** This disposal method indicates that the selected assets have reached their end of life \(EOL\).

            If you select **Sell**, the state and substate of each selected asset changes to Retired and Sold. If you select **Dispose**, the state and substate changes to Retired and Disposed.

            The list of disposed assets appears on the **Disposed Asset** tab of the disposal order.

        3.  Return to the disposal order.
        4.  On the **Details** tab of the disposal order, set the **Certificate of disposal** field to **Yes**.
    -   To specify the disposal method for multiple assets in one go, use the following steps:
        1.  On the Disposal Documentation task, select **Download Disposal Assets** to download the template that you can use to specify the disposal method of each asset in the disposal order.

            The Enterprise Asset Management application prepopulates the template with all assets in the disposal order.

        2.  Open the template.
        3.  Set the substate of each asset to one of the following options based on the disposal method of the asset:
            -   Sold: Indicates that ownership of the asset has been transferred to a buyer. For example, the asset was resold to a third-party.

                **Note:** For more information on reselling assets, see [Create an asset resale flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/enterprise-asset-management/enterprise-asset-resale-flow.md).

            -   Disposed: Indicates that the asset has been removed permanently from service. For example, the asset was scrapped, recycled, or destroyed.

                **Note:** This substate indicates that the asset has reached its EOL.

        4.  Enter the resale value of each asset that you resold.
        5.  Save the completed template.
        6.  Return to the Disposal Documentation task and then select **Import**.
        7.  On the Create New Imported Vendor Data form, enter a name for the imported data in the **Name** field.
        8.  In the **File** field, select **Attach file** to search for and select the completed template.
        9.  Select **Save**.

            The data from the template is imported into your ServiceNow instance.

            **Note:** The data for each template row imports successfully only if the row meets the following criteria:

            -   The row contains the order number for the disposal order.
            -   The row matches an asset in the disposal order.
            -   If the row has a substate of Disposed, the corresponding resale value is set to 0. If the row has a substate of Sold, the corresponding resale value is set to 0 or more.
            -   The row for a serialized asset contains both an asset tag and serial number.
            The state of each asset changes to Retired. Depending on the substate that you specified in the template, the substate of each asset changes to either Sold or Disposed.

            The list of disposed assets appears on the **Disposed Asset** tab of the disposal order.

        10. Return to the disposal order.
        11. On the **Details** tab of the disposal order, set the **Certificate of disposal** field to **Yes**.
19. Return to the Disposal Documentation task and then provide disposal documentation for each asset that you disposed of.

    Disposal documentation contains the disposal results for your assets.

    1.  Select the Attachment icon \[Omitted image "attachments-icon.png"\] Alt text: in the contextual side panel of the Disposal Documentation task.

    2.  In the Attachments window, select the disposal documentation that you want to attach.

        **Note:** You can select more than one file at a time.

20. Select **Close Task**.

    All disposal tasks are completed and then the disposal order moves to the Completed stage.


**Parent Topic:**[Create and manage enterprise asset inventory](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/enterprise-asset-management/managing-enterprise-asset-inventory.md)

