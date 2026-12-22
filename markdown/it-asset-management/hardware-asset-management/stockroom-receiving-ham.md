---
title: Receiving hardware and consumable assets at stockrooms
description: As a user with the required role, you can receive assets at a stockroom from any workflow using the unified and standardized receiving mechanism.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/stockroom-receiving-ham.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Explore, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Receiving hardware and consumable assets at stockrooms

As a user with the required role, you can receive assets at a stockroom from any workflow using the unified and standardized receiving mechanism.

With the standardized receiving process, you don't need to be familiar with the specific workflow to which the assets belong. You can receive hardware and consumable assets from different shipments originating from sources, like transfer orders, purchase orders, or any other workflows. Reference tables list the source types, quantity rules, and statuses that apply to imports. For details, see [Import and receiving reference for stockroom assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/stockroom-receiving-reference-ham.md).

## Benefits of standardized receiving mechanism

-   A single user interface standardizes the receiving process, eliminating unique receiving methods for different workflows.
-   Inventory users start the receiving process from a single entry point, regardless of the workflow.
-   You can receive assets in bulk using Excel templates.
-   Asset data quality improves because the system requires at least one unique identifier, such as serial number, asset tag, or MAC address, when assets arrive at the stockroom.
-   Validations check the required fields, source details and, for new assets, the quantity. Some checks aren't applied. Limitations are listed in the Requirements and limitations section.

## Roles required

<table id="table_ws2_tf3_jlc"><thead><tr><th>

Action

</th><th>

Role

</th></tr></thead><tbody><tr><td>

-   Search for an asset and receive it
-   Receive from the inbound list

</td><td>

asset or inventory\_user

</td></tr><tr><td>

Receive a purchase order line asset

</td><td>

asset or inventory\_user

</td></tr><tr><td>

Create an asset while receiving

</td><td>

asset

</td></tr><tr><td>

Import assets

</td><td>

ham\_admin

</td></tr></tbody>
</table>## Requirements and limitations

-   You can receive enterprise assets in the Hardware Asset Workspace only if the Enterprise Asset Management application is activated.
-   You can receive hardware assets in the Enterprise Asset Workspace only if the Hardware Asset Management application is activated.
-   From the inbound shipment list, you can receive only the full consumable quantity. For the quantity rules for imports, see [Quantity validation for imports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/stockroom-receiving-reference-ham.md).
-   You can receive assets from a purchase order line starting with the Zurich release, Yokohama Patch 11 and Xanadu Patch 10. For how the import matches purchase order line rows, see [Receiving purchase order lines by import](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/stockroom-receiving-reference-ham.md).
-   Imports skip asset state and duplicate asset tag checks. Imports detect duplicate serial numbers in the file.

    **Note:** Include only the assets in your stockroom. Imports aren't limited to the selected stockroom.

-   You can't receive child assets of a bundle. Receiving a pallet child alone clears its **Parent** field. Imports skip child rows; you can receive the parent asset.
-   A shipment shows Delivered when you receive its first asset. Assets not yet received stay In transit, and you can still receive them.
-   When you search for and receive an asset with no open shipment, it is set to In stock in your selected stockroom. This applies even if the asset is in another state or stockroom.
-   Matching consumables merge into the existing consumable record, and a merge message appears.

## Asset receiving mechanisms

You can receive a single asset or multiple assets in bulk using any of the following options on the enhanced stockroom form:

-   **Receive assets**: You can search for an asset using its asset tag, serial number, or MAC address and receive it. You can also select one or more assets from the list of inbound shipment assets and receive them. The inbound list shows shipment assets that have the stage In transit and a Ship to location that matches the stockroom's location. For more details, see [Receive a hardware asset at a stockroom in the Hardware Asset Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/receive-assets-stockroom-hws.md) and [Receive assets from inbound shipments at your stockroom in the Hardware Asset Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/receive-shipment-assets-ham.md).
-   **Import assets**: You can download the Excel template, add the asset details that you need to receive, and import the Excel template. During the import process, the system performs validations, and you can view the imported asset records, validation status, and comments in the Import asset row \[sn\_itam\_cmn\_import\_asset\_row\] table. Based on the validation status, you can select and receive the assets. Only rows with the status Ready to receive or Asset not found are received. Rows with Receive error or Import error aren't received. For the source types, statuses, and alerts, see [Receiving by source type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/stockroom-receiving-reference-ham.md), [Import statuses and counters](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/stockroom-receiving-reference-ham.md), and [Alerts and ignored columns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/stockroom-receiving-reference-ham.md). If there are any issues with the asset records, you must address those issues before you can receive the assets. For more details, see [Import and receive assets in bulk at your stockroom in the Hardware Asset Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/import-assets-for-receive-ham.md).

When any asset is received at the stockroom, the following changes happen:

-   The State of the asset changes from **In transit** to **In stock**.
-   The **Stockroom** field on the asset form is automatically updated.
-   The receive tasks in the source workflows associated with the asset that you received are automatically closed when the asset has an open shipment.
-   The Substate depends on how and from which source you receive the asset.

**Parent Topic:**[Exploring Hardware Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/exploring-ham.md)

