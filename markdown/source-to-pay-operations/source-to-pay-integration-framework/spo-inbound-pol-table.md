---
title: Purchase Order Line inbound staging table
description: The Purchase Order Line inbound \[sn\_fcms\_intg\_imp\_order\_line\] staging table temporarily stores important data about purchase order lines before this data is sent to the primary table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/source-to-pay-integration-framework/spo-inbound-pol-table.html
release: brazil
product: Source-to-Pay Integration Framework
classification: source-to-pay-integration-framework
topic_type: reference
last_updated: "2026-10-15"
reading_time_minutes: 6
breadcrumb: [Inbound staging tables, Inbound staging tables, Source-to-Pay integration framework, Integration with third-party applications, Integrations, Source-to-Pay Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Purchase Order Line inbound staging table

The Purchase Order Line inbound \[sn\_fcms\_intg\_imp\_order\_line\] staging table temporarily stores important data about purchase order lines before this data is sent to the primary table.

The following table lists the mandatory fields for the Purchase Order Line inbound \[sn\_fcms\_intg\_imp\_order\_line\] staging table.

|Field|Data type|Description|
|-----|---------|-----------|
|ERP source|String|ERP source from which data is imported. For purchase order, receipt, and invoice integrations, the ERP source is determined through the legal entity associated with these records.|
|ERP PO number|String|Purchase order number from the ERP system.|
|ERP PO line number|String|Purchase order line number from the ERP system.|

## Confirm a purchase order line cancellation from the ERP

When a purchase order line is canceled, the Cancel Purchase Order Line in ERP flow sends the cancellation to the target ERP system. The ERP confirms the cancellation by sending the purchase order line back through the Purchase Order Line inbound \[sn\_fcms\_intg\_imp\_order\_line\] staging table.

The Order Line Stage transform map finds the existing purchase order line by matching the **ERP PO number**, **ERP source**, and **ERP PO line number** values. If no purchase order line matches, the record is rejected and no purchase order line is created. The transform map copies the **PO line status** value from the staging record to the **Status** field of the purchase order line. Set the **PO line status** field to the status that reflects the cancellation, for example Closed Canceled. A record with a status or ERP source value that does not match is rejected.

**Parent Topic:**[Inbound staging tables for Sourcing and Procurement Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/source-to-pay-integration-framework/spo-inbound-staging-tables.md)

**Related topics**  


[CMDB Model Category Stage inbound staging table]()

[CMDB Service Model Stage inbound staging table]()

[CMN Location Stage inbound staging table]()

[Catalog Import staging table]()

[Catalog Error staging table]()

[Cost Center Stage inbound staging table]()

[Department Stage inbound staging table]()

[ERP Plant Address Mapping Stage inbound staging table]()

[FX Currency Stage inbound staging table]()

[FX Rate Stage inbound staging table]()

[Fixed asset details stage inbound table]()

[GL Account Stage inbound staging table]()

[Import Availability Updates inbound staging table]()

[Availability Error staging table]()

[Cost Allocation inbound staging table \(Deprecated\)]()

[Invoice inbound staging table]()

[Purchase Order inbound staging table]()

[Receipt inbound staging table]()

[Legal Entity Stage inbound staging table]()

[Office Location Stage inbound staging table]()

[Order Acknowledgement staging table]()

[Order Acknowledgement Error staging table]()

[Payment Terms Stage inbound staging table]()

[Price Import staging table]()

[Price Error outbound staging table]()

[Product Model Stage inbound staging table]()

[Purchase Entity Stage inbound staging table]()

[Purchase Line Stage inbound staging table]()

[Purchase Requisition staging table]()

[Spend Shipment Import inbound staging table]()

[Shipment Error staging table]()

[Supplier Product Stage inbound staging table]()

[Third Party Sourcing Registration staging table]()

[Third Party Unit Mapping staging table]()

[Third Party Unit staging table]()

[Unit of Measure inbound staging table]()

