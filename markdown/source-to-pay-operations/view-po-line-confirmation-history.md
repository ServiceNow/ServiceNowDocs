---
title: View the confirmation history of a purchase order line
description: As an Operational Buyer, view the confirmation status of a purchase order line and all the confirmation lines that the supplier has submitted for it, including superseded ones.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/view-po-line-confirmation-history.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 1
keywords: [PO confirmation, supersession, confirmation history]
breadcrumb: [Multiple confirmations and supersession for purchase order lines, Use, Purchase Order Management, Source-to-Pay Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# View the confirmation history of a purchase order line

As an Operational Buyer, view the confirmation status of a purchase order line and all the confirmation lines that the supplier has submitted for it, including superseded ones.

## Before you begin

Role required: sn\_poem\_core.operational\_buyer

## Procedure

1.  Navigate to either of the following:

    -   **All** &gt; **Source-to-Pay Workspace**.
    -   **Workspaces** &gt; **Source-to-Pay Workspace**.
2.  Select the **Purchase order management** tab.

3.  In the Purchase Order Management page, select the List icon to open the List page.

4.  From the list page, navigate to either of the following submodules:

    -   **Orders** &gt; **Open orders**
    -   **Orders** &gt; **All purchase orders**
5.  Select a purchase order from the Number column.

6.  Open the purchase order line that you want to review.

    The **Confirmation status** field summarizes the supplier response using only the current confirmation lines.

7.  Select the **Purchase Order Confirmation Lines** related list.

    The list shows every confirmation line received for the PO line, including lines from different confirmations. A confirmation line with **Current** set to `true` is used to calculate the confirmation status. A line with **Current** set to `false` was superseded by a newer confirmation.


**Parent Topic:**[Multiple confirmations and supersession for purchase order lines](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/po-confirmation-supersession.md)

**Related topics**  


[Multiple confirmations and supersession for purchase order lines](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/po-confirmation-supersession.md)

