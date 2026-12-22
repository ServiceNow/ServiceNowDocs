---
title: Purchase Order Confirmation table
description: Purchase order confirmations are supplier-generated transactions that acknowledge a buyer's order and communicate the supplier's ability to fulfill it as specified.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/po-confirmation-table.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Master data tables for Purchase Order Management, Reference, Purchase Order Management, Source-to-Pay Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Purchase Order Confirmation table

Purchase order confirmations are supplier-generated transactions that acknowledge a buyer's order and communicate the supplier's ability to fulfill it as specified.

## sn\_poem\_po\_confirmation table

The Purchase Order Confirmation \[sn\_poem\_po\_confirmation\] table contains the following fields.

|Field|Data type|Description|
|-----|---------|-----------|
|Created by|String|Supplier contact who created this purchase order confirmation record.|
|Purchase order|Reference|Reference to the purchase order associated with this confirmation.|
|Confirmation source|Choice|Indicates how the confirmation was received, such as an email, manually entered, imported from an ERP, created by an AI agent, or submitted from the Supplier Collaboration Portal.|
|Number|String|Auto-generated unique identifier for this PO confirmation record.|
|Active|True/False|Indicates whether this confirmation record is currently active.|
|Created|Date/Time|Date and time on which this PO Confirmation was created.|
|ERP number|String|Reference purchase order confirmation ID in the external ERP system.|
|Updates|Integer|Number of fields edited every time the record is updated.|
|Additional comments|Journal Input|Free text for the supplier to enter any comments relevant to the entire order confirmation.|
|Updated by|String|User who last modified this record.|
|ERP Source|Reference|Reference to the ERP system from which this confirmation originated.|
|Updated|Date/Time|Date and time when this record was last modified.|
|Responded to PO version|String|Version of the purchase order that was active when this confirmation line was received.|
|Status|Choice|Indicates the current stage of the confirmation record. Possible values are Draft, Draft Retracted, or Submitted.|
|ERP created|Date/Time|Data and time when this purchase order confirmation was created in the ERP system.|

**Parent Topic:**[Master data tables for Purchase Order Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/master-data-tables-for-pom.md)

**Related topics**  


[View a purchase order exception](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/view-purch-order-exception.md)

