---
title: Import data using FTP server
description: Import a file from a local source, a remote network server, or another instance by providing a path and authentication information. Transfer and manage procurement data in a principled structure that administrators can use for various data management operations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/ftp-data-import.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-11-26"
reading_time_minutes: 3
breadcrumb: [Procurement File Transfer Framework, Integrate, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Import data using FTP server

Import a file from a local source, a remote network server, or another instance by providing a path and authentication information. Transfer and manage procurement data in a principled structure that administrators can use for various data management operations.

## Before you begin

-   Understand the data import workflows and FTP functionality.
-   Ensure that you have an SFTP server that holds the files, with its address, user name, and password.
-   Ensure you have permissions to access and pull data from FTP.

Role required: import\_admin or admin

## Procedure

1.  Navigate to **All**.

2.  On the left navigation pane, enter `sys_data_source_list.do`.

    The entire list of available data sources is displayed.

3.  In the **Name** search field, enter **spend** to find and select the spend data sources you want to configure.

    The shipped data sources are preset to **File**, **JSON**, **SFTP**, and port 22. You only enter **Server**, **Username**, **Password**, and **File path**, which ship blank. The application includes the following data sources:

    |Data source|Staging table it loads|
    |-----------|----------------------|
    |Spend FTP Catalog Import|sn\_spend\_ftp\_intg\_catalog\_stage \(Inbound Catalog Stage\)|
    |Spend FTP Price Import|sn\_spend\_ftp\_intg\_catalog\_stage \(Inbound Catalog Stage\)|
    |Spend FTP Product Availability Import|sn\_spend\_ftp\_intg\_catalog\_stage \(Inbound Catalog Stage\)|
    |Spend FTP Order Acknowledgement Import|sn\_spend\_ftp\_intg\_order\_ack\_stage \(Inbound Order Acknowledgement Stage\)|
    |Spend FTP Shipment Import|sn\_spend\_ftp\_intg\_shipment\_stage \(Inbound Shipment Stage\)|
    |Spend FTP Invoice Import|sn\_spend\_ftp\_intg\_invoice\_stage \(Inbound Invoice Stage\)|

    After a file is loaded, the data source removes it from the SFTP server, so keep your own copy of the file.

4.  On the form, fill in the fields:

    |Field|Description|
    |-----|-----------|
    |Name|Enter a unique name for this data source.|
    |Import set table label|Specify a label for the import set staging table to use.|
    |Import set table name|ServiceNow uses the label to construct a unique table name to prevent namespace collision with an existing table. This table stores the data from any third-party sources.|
    |Type|Select **File** as the type of data that you are importing from.|
    |Format|Select **JSON** as format.|
    |File retrieval method|Select **SFTP** as format for data transfer.|
    |File path|Specify the file path for querying.|

5.  Set additional fields based on the selected **Type**.

    See the documentation for each data source type for additional field information. The Table transform map is associated with the table to transform the `File Based Catalog Import [sn_spend_ftp_intg_catalog_stage]` data into `Catalog Import [sn_spend_intg_imp_catalog]`. For more information on the table transform map, see the [Data source table information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/data-sources-info.md).


## What to do next

-   Manage the data integration by scheduled import and export jobs on a daily, weekly, or monthly basis. Perform the **Scheduled Imports** based on your business needs. See [Schedule a data import](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/integrate-applications/t_ScheduleADataImport.md).
-   Verify the accuracy of the data import and share the errors on the FTP server. The reseller can fix the posted errors using [Perform export steps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/validate-errors.md).

-   **[Run scheduled imports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/run-scheduled-imports.md)**  
A scheduled import allows administrators to import data on a regular schedule. Run import operations on a daily, weekly, or monthly basis based on your business requirements. Scheduled import runs a datasource similar to how a scheduler job runs the script.

**Parent Topic:**[Procurement File Transfer Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/procurement-file-transfer-framework.md)

