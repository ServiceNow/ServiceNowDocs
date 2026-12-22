---
title: Inbound staging tables for Source-to-Pay Operations
description: The inbound staging tables for Source-to-Pay Operations temporarily store source-to-pay data before it is sent to the Source-to-Pay primary data tables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/source-to-pay-integration-framework/s2p-inbound-staging-tables.html
release: australia
product: Source-to-Pay Integration Framework
classification: source-to-pay-integration-framework
topic_type: concept
last_updated: "2026-11-26"
reading_time_minutes: 1
breadcrumb: [Source-to-Pay integration framework, Integration with third-party applications, Integrations, Source-to-Pay Operations, Finance and Supply Chain]
---

# Inbound staging tables for Source-to-Pay Operations

The inbound staging tables for Source-to-Pay Operations temporarily store source-to-pay data before it is sent to the Source-to-Pay primary data tables.

Inbound data reaches the staging tables in two ways. For REST, a third party posts data to the SpendInt API endpoints. For file transfer, scheduled imports load JSON files from an SFTP server into the Procurement File Transfer Framework staging tables \(`sn_spend_ftp_intg_catalog_stage`, `sn_spend_ftp_intg_order_ack_stage`, `sn_spend_ftp_intg_shipment_stage`, and `sn_spend_ftp_intg_invoice_stage`\). Each staging table holds the file content in the **Payload content** field. A transform map passes the content to the Procurement Integration Framework payload processor, which loads the `sn_spend_intg_imp_*` import tables. Records that fail validation are written to the matching error tables.

-   **[Inbound staging tables for Sourcing and Procurement Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/source-to-pay-integration-framework/spo-inbound-staging-tables.md)**  
The inbound staging tables for Sourcing and Procurement Operations temporarily store sourcing and procurement data before it is sent to the SPO primary data tables.
-   **[Inbound staging tables for Supplier Lifecycle Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/source-to-pay-integration-framework/slo-inbound-staging-tables.md)**  
The inbound staging tables for Supplier Lifecycle Operations temporarily store supplier data before it is sent to the SLO primary data tables.
-   **[Inbound staging tables for Accounts Payable Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/source-to-pay-integration-framework/inbound-staging-tables-for-apo.md)**  
Inbound staging tables for Accounts Payable Operations temporarily store invoice data from ERP sources before transferring it to primary data tables.

**Parent Topic:**[Source-to-Pay integration framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/source-to-pay-integration-framework/source-to-pay-integration-framework.md)

