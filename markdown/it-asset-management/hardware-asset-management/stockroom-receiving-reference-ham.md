---
title: Import and receiving reference for stockroom assets
description: Source types, quantity rules, statuses, counters, and alerts that apply when you receive assets at a stockroom by import.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/stockroom-receiving-reference-ham.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: reference
last_updated: "2026-12-09"
reading_time_minutes: 8
keywords: [receive assets, import assets, source type, import status, stockroom]
breadcrumb: [Reference, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Import and receiving reference for stockroom assets

Source types, quantity rules, statuses, counters, and alerts that apply when you receive assets at a stockroom by import.

## Receiving by source type

The result after you receive an asset depends on the source type. For imports, you enter the source type and source ticket in the import template. The following table describes each source type. For the quantity rules, see the Quantity validation for imports section.

|Source type|Ticket type to enter|Result after Receive|Limitation|
|-----------|--------------------|--------------------|----------|
|TOL|Transfer order line number|The receive task closes with the received quantity.|If the system doesn't find the asset by asset tag or serial number, the ticket must have an open shipment \(not Delivered or Canceled\) with a matching quantity. If it doesn't, the system shows Asset not found and creates an asset. If the transfer order line number doesn't exist, the system shows a Receive error. If the system creates an asset, it doesn't close the receive task. You must close the task manually.|
|POL|Purchase order line number|Purchase order receiving sets the assets to the state In stock and the substate Available.|If the system doesn't find the asset by asset tag or serial number, the purchase order line number must be valid. The purchase order must be in the Pending delivery or Ordered status. The quantity must be valid. If any condition isn't met, the system shows a Receive error.|
|RMAL|Return Merchandise Authorization \(RMA\) line number|The receive task is closed and the asset is received.|If the system doesn't find the asset by asset tag or serial number, the ticket must have an open shipment \(not Delivered or Canceled\) with a matching quantity. If it doesn't, the system shows Asset not found and creates an asset. If the RMA line number doesn't exist, the system shows a Receive error. If the system creates an asset, it still closes the receive task and records the new asset as the replacement asset.|
|RECL \(ship\)|Reclaim line number|The asset is in the return stockroom with the state In stock and the substate Pending repair. The evaluate task then sets the substate to Available, Pending repair, or Pending disposal.|If the system doesn't find the asset by asset tag or serial number, it checks the reclaim line. The line must have an open shipment, not Delivered or Canceled, with a matching quantity. If the reclaim line number doesn't exist, the system shows a Receive error. If the shipment is Delivered or Canceled, or the quantity doesn't match, the system shows Asset not found and creates an asset. In that case, the system doesn't close the receive task. You must close the task manually.|
|RECL \(drop off, pick up\)|Reclaim line number|No shipment exists for this source, so the row has no matching record. If the asset already exists, its state is set to In stock. If the asset tag is new, the system creates an asset.|If the system doesn't find the asset by asset tag or serial number, it shows Asset not found and creates an asset. If the asset already exists, the system sets its state to In stock. The system doesn't close the reclaim receive task or line, and it doesn't change the substate. You must close the task manually.|
|ZTR|Zero Touch Refresh \(ZTR\) request number|A returned asset found by tag or serial number is set to In stock with no substate.|If the asset tag is new, the system shows Asset not found, creates an asset, and leaves the ZTR receive task open. You must close the task manually. The system merges consumables into stock. The system doesn't create a receiving slip line.|
|DAAS|Device as a Service \(DaaS\) RMA response order line number|The receive task closes, and the system records the stockroom on the task.|The system receives the asset from the shipment and doesn't apply the asset tag in the file. Consumables merge into stock. If the system creates an asset, it doesn't close the receive task. You must close the task manually.|

The system doesn't block tickets that are closed or completed. If the shipment for a ticket is Delivered or Canceled, the system shows Asset not found and creates an asset. If the ticket number doesn't exist, the system shows a Receive error. For how the import matches purchase order line rows, see the Receiving purchase order lines by import section.

## Receiving purchase order lines by import

When you import rows with the source type POL, the import receives the purchase order line. The import matches each row in the order shown in the following table.

|Match order|Condition|Result|
|-----------|---------|------|
|1|An asset with the same asset tag and serial number exists.|The import receives that asset.|
|2|No such asset exists, and the purchase order line has a pre-created asset that isn't received.|The import uses the next pre-created asset. The tag and serial number from the file overwrite its values.|
|3|No pre-created asset is left.|The import creates a new asset.|

**Note:**

The import marks the row Received when the job finishes, even if it couldn't receive the purchase order line. Verify the asset state and the purchase order line after the import.

## Quantity validation for imports

The import checks the Quantity column in two ways, depending on whether it finds a matching asset record, as described in the following table.

|Case|Rule|Result|
|----|----|------|
|Row has a matching asset|The import doesn't validate the quantity.|The row is Ready to receive, even for 0 or 2.|
|Row has no matching asset, hardware|Quantity must be exactly 1. The import doesn't accept blank, 2, -1, 1.5, or text. It doesn't change a blank value to 1.|The row shows Receive error with the alert "Invalid quantity found in your import file. To continue, correct the quantity and upload the file again."|
|Row has no matching asset, consumable|The import doesn't accept a blank value or a value of 0 or less. It reads decimals as whole numbers.|The row shows Receive error with the same alert. For sources other than POL, the TOL, RMAL, RECL, ZTR, and DAAS row also applies.|
|Source is TOL, RMAL, RECL, ZTR, or DAAS|Quantity must equal the quantity on the shipment of the source line. A different value, including 0 or a partial consumable quantity, finds no match.|The row shows Asset not found, and Receive creates a new asset.|
|Source is POL, consumable|The import checks only that Quantity is greater than 0.|The row shows Receive error if Quantity is blank or 0 or less.|

## Import statuses and counters

Each imported row has one of the statuses in the following table.

|Status|Meaning|Receive processes the row|
|------|-------|-------------------------|
|Ready to receive|The asset record exists, or the source line has a matching shipment asset.|Yes.|
|Receive error \(Asset not found\)|The import found no matching asset or shipment. The alert reads "Asset not found: The asset will be created automatically if you continue to receive it".|Yes. Receive creates a new asset.|
|Receive error|The row can't be received. Examples include a missing identifier or model column, an invalid source type or ticket, an invalid quantity, or a model that doesn't match the purchase order line. The Alert column gives the reason.|No. Receive sets the row to Ignored.|
|Import error|The template has invalid data, such as a duplicate serial number in the file, a child asset, or no access to the asset.|No. Receive sets the row to Ignored.|
|Received|Receive processed the row. For purchase order line rows, see the Receiving purchase order lines by import section.|No. The row isn't received again.|

Each import record has one of the statuses in the following table.

|Status|When it shows|
|------|-------------|
|Pending|The file is imported, at least one row is ready to receive, and at least one row has an error.|
|Partially Completed|Some rows were received, rows are still ready to receive, and there are no errors.|
|Completed|No rows are ready to receive, and there are no errors.|
|Completed with errors|No rows are ready to receive, and at least one row has an error.|

The import record shows the following counters: rows processed, rows ready to be received, rows successful, and rows with errors. Import error and Receive error rows end as Ignored.

The status and counters update only when Receive processes at least one row. A job where every row fails leaves the status and counters unchanged.

## Alerts and ignored columns

The alerts that the import can show, and their causes, are described in the following table.

<table id="table_alert_details"><thead><tr><th>

Alert \(Status\)

</th><th>

Cause

</th></tr></thead><tbody><tr><td>

Shipment of the Source type is not present \(Receive error\)

</td><td>

If the system doesn't find the asset by asset tag or serial number, it checks the Source ticket number. If that number doesn't exist for the Source type \(TOL, RMAL, RECL, ZTR, or DAAS\), the system shows a Receive error. For POL, the system shows `PO line number is not valid` instead.

</td></tr><tr><td>

Source type and Source ticket should be mandatory for Consumable asset \(Receive error\)

</td><td>

A consumable row is missing Source type, Source ticket, or both. The system shows only this error, even when the quantity is also wrong.

</td></tr><tr><td>

Source type is Invalid \(Receive error\)

</td><td>

The Source type isn't POL, TOL, RMAL, RECL, ZTR, or DAAS. Values are case-sensitive, so `pol` isn't accepted.

</td></tr><tr><td>

Asset not found \(Receive error\)

</td><td>

-   No asset matches the asset tag or serial number.
-   The ticket exists but has no open shipment with a quantity that matches the row quantity. This occurs when the ticket has no shipment, the shipment is Delivered or Canceled, or the shipment quantity differs from the row quantity.

</td></tr></tbody>
</table>For existing assets, the import ignores the Model and Reserved for columns in the row. The Reserved for column applies only to purchase order lines.

**Parent Topic:**[Hardware Asset Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/reference-hardware-asset-management.md)

