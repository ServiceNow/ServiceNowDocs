---
title: Multiple confirmations and supersession for purchase order lines
description: Through selected confirmation channels, a supplier can submit more than one confirmation for the same purchase order line. When a newer confirmation arrives, its confirmation lines supersede the earlier ones, so the purchase order line confirmation status reflects the latest supplier response.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/po-confirmation-supersession.html
release: brazil
topic_type: concept
last_updated: "2026-12-07"
reading_time_minutes: 4
keywords: [PO confirmation, supersession, confirmation status, superseded confirmation line]
breadcrumb: [Use, Purchase Order Management, Source-to-Pay Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Multiple confirmations and supersession for purchase order lines

Through selected confirmation channels, a supplier can submit more than one confirmation for the same purchase order line. When a newer confirmation arrives, its confirmation lines supersede the earlier ones, so the purchase order line confirmation status reflects the latest supplier response.

Suppliers sometimes need to update a confirmation that they already submitted. Purchase Order Management accepts multiple purchase order confirmations and confirmation lines for the same purchase order \(PO\) or PO line, and records each one with an accurate timestamp and sequence. Supersession ensures that only the most recent confirmation lines for a PO line are used to calculate its confirmation status.

Confirmations can arrive through an integration channel, such as an external supplier network, or from a supplier action in the Supplier Collaboration Portal. The confirmation channel controls whether a supplier is allowed to submit more than one confirmation for the same PO or PO line. ServiceNow handles every confirmation that it receives as valid.

## How supersession works

Each PO line has a **Confirmation status** field that summarizes the supplier response so that buyers can see at a glance whether the line is confirmed, rejected, or still pending. The status is calculated from the PO confirmation lines for the PO line.

When a new confirmation contains one or more confirmation lines for a PO line, the following occurs:

-   The confirmation lines in the new confirmation take precedence over all confirmation lines from earlier confirmations for the same PO line.
-   The earlier confirmation lines for that PO line are marked as superseded. Their **Current** field is set to `false`.
-   The confirmation status of the PO line and the confirmability checks for the PO line use only the current confirmation lines.

Supersession applies per PO line. Confirmation lines for other PO lines that the new confirmation does not mention remain current.

Superseded confirmation lines are not deleted. The full history remains available on the PO line.

## Example

Purchase order PO1003 has two PO lines, each with a requested quantity of 50.

1.  The supplier sends a first confirmation that confirms line 1 for the full quantity of 50. The confirmation status of line 1 is **Confirmed**.
2.  The supplier then sends a second confirmation that rejects line 1 and also includes line 2. Because the second confirmation contains a confirmation line for line 1, the confirmation line from the first confirmation is marked as superseded.
3.  The confirmation status of line 1 is calculated from the current confirmation line only, so it changes to **Rejected**.

Without supersession, both confirmation lines would count toward the status. The earlier confirmed quantity of 50 would keep the line marked as confirmed, even though the supplier intended to reject it.

## Confirmation history for a PO line

The system keeps a log of the confirmation lines received for each PO line. For each confirmation line, the log shows the following information:

-   The confirmation and confirmation line that the record belongs to.
-   The date and time that the record was received.
-   The version of the purchase order that was active when the record was received.
-   Whether the confirmation line is current, and therefore used to calculate the confirmation status and confirmability, or has been superseded.

For steps to view the history, see [View the confirmation history of a purchase order line](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/view-po-line-confirmation-history.md).

## Automatic completion of confirmation data

Some confirmation sources omit data that is implied by the purchase order. For confirmations created through certain integrated channels, the unit of measure is omitted. The unit of measure is the same as on the PO line, and the quantity is omitted on rejected confirmation lines because a rejection applies to the entire PO line quantity. ServiceNow automatically populates this data from the referenced PO line.

**Note:** This behavior is governed by the Populate POCL unit and quantity from POL business rule.

-   **[View the confirmation history of a purchase order line](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/view-po-line-confirmation-history.md)**  
As an Operational Buyer, view the confirmation status of a purchase order line and all the confirmation lines that the supplier has submitted for it, including superseded ones.

**Parent Topic:**[Use Purchase Order Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/use-purch-order-mgmt.md)

**Related topics**  


[Reporting delivery plan issues]()

[Resolving purchase order exceptions]()

[Create purchase order exception from Universal Request]()

[Managing purchase order confirmations]()

[Purchase Order Confirmation table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/po-confirmation-table.md)

