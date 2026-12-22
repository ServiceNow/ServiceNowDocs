---
title: Perform export steps
description: Export a file from a local source, a remote network server, or another instance by providing a path and authentication information.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/validate-errors.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 2
breadcrumb: [Procurement File Transfer Framework, Integrate, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Perform export steps

Export a file from a local source, a remote network server, or another instance by providing a path and authentication information.

## Before you begin

Role required: sn\_spend\_intg.procurement\_integrator or sn\_shop.procurement\_administrator

## About this task

The **FTP Integration Configurations** form contains the following fields. In these names, "FTP" refers to the SFTP transfer.

|Field|Description|
|-----|-----------|
|Active|Selected by default.|
|Supplier|Enter the **Provider name** from the supplier's Third-Party Registration. The configuration applies to records for this supplier.|
|Operation|Required. Select one of the six operations listed in this task.|
|MID server connection|A Connection &amp; Credential alias for the MID Server host.|
|FTP server connection|A Connection &amp; Credential alias for the SFTP server.|
|Mid server path|The folder on the MID Server host that holds the temporary file.|
|FTP server path|The folder on the SFTP server.|

End both paths with a slash, because the file name is added directly to the path.

Create one configuration for each supplier and operation. If no active configuration matches the supplier and operation, nothing is sent.

Each operation posts the following content:

|Operation|Content it posts|
|---------|----------------|
|Post Purchase Order|Outbound purchase order|
|Post Catalog Error|Catalog import errors|
|Post Price Error|Price import errors|
|Post Availability Error|Availability import errors|
|Post Shipment Error|Shipment import errors|
|Post Invoice Error|Invoice import errors|

Order acknowledgement errors are not exported.

Error files are named with the ID of the outbound status record, followed by `.json`.

## Procedure

1.  Navigate to **All** &gt; **Procurement Integrations** &gt; **File Transfer Setup** &gt; **FTP Integration Configurations**.

2.  Select **New**.

3.  Select one of the following operations:

    -   Post Purchase Order
    -   Post Catalog Error
    -   Post Shipment Error
    -   Post Invoice Error
    -   Post Price Error
    -   Post Availability Error
4.  Provide **MID server connection** and path details.

    The MID Server facilitates communication and the movement of data between a ServiceNow instance and external applications, data sources, and services. For more information on the MID server, see the related topics.

5.  Provide **FTP server connection** and path details.

    For more information on connection, path, and HTTP connection, see the related topics.

    Verify the accuracy of the data, identify any discrepancies, and share the errors with the reseller on the same FTP server. You may use flow designer to move the data from your instance to external applications.


-   **[Export data to the FTP server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/export-data-ftp.md)**  
Export a file from a local source, a remote network server, or another instance by providing a path and authentication information.

**Parent Topic:**[Procurement File Transfer Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/procurement-file-transfer-framework.md)

**Related topics**  


[MID Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/mid-server-landing.md)

[Introduction to credentials, connections, and aliases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/credentials-connections-alias.md)

