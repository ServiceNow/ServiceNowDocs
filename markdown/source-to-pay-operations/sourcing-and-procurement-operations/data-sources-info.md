---
title: Data source table information
description: The following information can help you with the FTP import and export data.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/data-sources-info.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: concept
last_updated: "2026-12-08"
reading_time_minutes: 2
breadcrumb: [Procurement File Transfer Framework, Integrate, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Data source table information

The following information can help you with the FTP import and export data.

## Data source types

Data sources are used to create an import set so that data can be processed, if necessary, prior to being mapped onto a production table.

|Label|Name|
|-----|----|
|File|Data is in a recognized file format, accessible locally or remotely through several file retrieval methods.|
|JDBC|Data is in a database, accessible using JDBC. ServiceNow Technical Support supports Oracle, MySQL, Sybase, DB2 Universal, and MS SQL Server drivers.|
|LDAP|Data is in an LDAP server, accessible through the LDAP or LDAPS ports, 389 and 636 respectively.|
|OIDC|Data is accessible via OIDC.|
|REST \(IntegrationHub\)|Data is in a REST API, accessible through IntegrationHub.|
|Data Stream IntegrationHub|Data is loaded from a Data Stream Action, accessible through IntegrationHub.|
|Custom \(Load by Script\)|Data is obtained using a custom script.|

## Folder structure

The application has no fixed folder structure for these files. Each file is written to the folder that you enter in the **FTP server path** field on the **FTP Integration Configuration** record, or in the **Mid server path** field when the file goes through a MID Server.

## Associated Table Transform Map

To import data, define a data source and transform map, and schedule or run an import at some regular interval.

Table transform map is associated with the table to transform the `File Based Catalog Import [sn_spend_ftp_intg_catalog_stage]` data into `Catalog Import [sn_spend_intg_imp_catalog]`. See the following table transform labels and associated table information.

|Label|Name|
|-----|----|
|Invoice Import|sn\_spend\_intg\_imp\_invoice|
|Catalog Import|sn\_spend\_intg\_imp\_catalog|
|Availability Import|sn\_spend\_intg\_imp\_availability|
|Shipment Import|sn\_spend\_intg\_imp\_shipment|
|Order Acknowledgment|sn\_spend\_intg\_imp\_purchase\_order\_ack|
|Price Import|sn\_spend\_intg\_imp\_price|

|Transform map|Staging table|Target table|
|-------------|-------------|------------|
|Load Spend Catalog Import Interface|File Based Catalog Import \[sn\_spend\_ftp\_intg\_catalog\_stage\]|Catalog Import \[sn\_spend\_intg\_imp\_catalog\]|
|Load Order Acknowledgement Import Interface|File Based Order Acknowledgement \[sn\_spend\_ftp\_intg\_order\_ack\_stage\]|Order Acknowledgement \[sn\_spend\_intg\_imp\_purchase\_order\_ack\]|
|Load Shipment Import Interface|File Based Shipment Import \[sn\_spend\_ftp\_intg\_shipment\_stage\]|Shipment Import \[sn\_spend\_intg\_imp\_shipment\]|
|Load Invoice Import Interface|File Based Invoice Import \[sn\_spend\_ftp\_intg\_invoice\_stage\]|Invoice import table \[sn\_spend\_intg\_imp\_invoice\]|

The Spend FTP Catalog, Price and Product Availability Import data sources all load into the catalog staging table, so they use the catalog transform map. For price and availability files, the payload processor then creates the matching Price Import and Availability Import records.

-   **[Payloads samples and errors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/payloads-information.md)**  
Use the following sample payloads to enable procurement data import and export.

**Parent Topic:**[Procurement File Transfer Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/procurement-file-transfer-framework.md)

