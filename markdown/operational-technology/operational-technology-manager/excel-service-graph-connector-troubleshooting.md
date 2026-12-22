---
title: Testing the Service Graph Connector for Microsoft Excel
description: These troubleshooting actions can help resolve common issues when importing your Operational Technology devices or data. Access the System Log to troubleshoot for these errors.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/operational-technology-manager/excel-service-graph-connector-troubleshooting.html
release: brazil
product: Operational Technology Manager
classification: operational-technology-manager
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Configuring the Service Graph Connector for Microsoft Excel, Service Graph Connector for Microsoft Excel, Use, Operational Technology Manager, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Testing the Service Graph Connector for Microsoft Excel

These troubleshooting actions can help resolve common issues when importing your Operational Technology devices or data. Access the System Log to troubleshoot for these errors.

These logs can be used to debug any issues or to find the Service Graph Connector steps are executed properly.

<table><thead><tr><th>

Issue

</th><th>

Solution

</th></tr></thead><tbody><tr><td>

If there are entries in the Partial payload tab after test running the Service Graph Connector from ETL Guided Setup

</td><td>

Due to the following conditions: -   Missing values for the required fields of an device.
-   Control Modules without a parent device associated with it - Check that the type of the device and control module parent id field is filled properly in the staging table.

</td></tr><tr><td>

If there are entries in the Incomplete payload tab after test running the Service Graph Connector from the ETL Guided Setup

</td><td>

Due to the missing values for fields that are used uniquely to identify an device.

</td></tr><tr><td>

If the System Log shows the error `IRE Payload is empty. There are no records to insert or update.`

</td><td>

Verify that the **Data in single column** option is selected on the SG-OT Excel CMDB Import data source. This option is selected by default.

 If the data source has been customized, revert it to the base system version.

</td></tr><tr><td>

If the timestamp column appears empty on the staging table

</td><td>

The user must use the UTC format \(YYYY-MM-DD hh:mm:ss\) to enter the date and time.

</td></tr><tr><td>

If the validation state update on records isn't visible after the validation process

</td><td>

The user must manually refresh the page.

</td></tr><tr><td>

When the user changes the existing data of the records in the staging table, the validation state is not set to Pending Validation.

</td><td>

The validation state is set to Pending validation, when the following attributes are changed:-   Identifier fields \(Mac-address \(1-9\)\)
-   Serial Number
-   Name
-   Correlation ID
-   Type
-   Control module parent correlation ID
-   Fields used in transformed name computation
-   Rack Number
-   Slot Number

 For more information about the system properties, see [Review the system properties used by the Service Graph Connector for Microsoft Excel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/operational-technology-manager/access-system-properties-used-by-service-graph-connector.md).

</td></tr><tr><td>

After records are imported into the staging table, the updates done in the system properties related to transformed name computation are not reflected in the staging table records.

</td><td>

Change the system properties before importing the data into the staging table.

</td></tr><tr><td>

If the duplicate records exist in CMDB, the staging table does not detect it as duplicate.

</td><td>

The validations are executed only for the data available in the staging table.

 The validations are not executed for the data available in the CMDB.

</td></tr><tr><td>

The site name is provided in the spreadsheet or staging table but isn't shown on the OT devices after the import of the spreadsheet.

</td><td>

Only the existing site records in the CMDB are considered.

 The entity\_name for the site \(ISA Equipment model entity\) must match the value provided in the site column in the excel or staging table.

 If the entity\_name for the site does not match, the value is set to empty.

</td></tr><tr><td>

Updates from OT ingestion can fail or be skipped for a CI that was converted by using **Add OT Device Details**. This issue occurs with the Service Graph Connector for Microsoft Excel, which generates a new correlation ID and stores it in ot\_correlation\_id each time it imports a record without one. The related entry in the Identification and Reconciliation Engine \(IRE\) identification rule for the OT Entity table uses ot\_correlation\_id to match records. Because the connector generates a different ID on every import, IRE can't match the existing OT Entity record and tries to create one. The uniqueness constraint on the CI blocks the new record, so the update fails or is skipped.

</td><td>

Verify that your instance has the November 2024 CMDB CI Class Models update \(sn\_cmdb\_ci\_class\) installed. This update adds the read-only ire\_criterion\_attribute field to the OT Entity table, with a default value of true, so every OT Entity record gets the same value automatically. After you install the update, IRE uses this field as the criterion attribute for OT Entity related entries instead of ot\_correlation\_id. This applies to updates from all Service Graph Connectors, not only Excel. Matching no longer depends on ot\_correlation\_id, which can remain empty or hold a generated value.

</td></tr></tbody>
</table>**Parent Topic:**[Configuring the Service Graph Connector for Microsoft Excel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/operational-technology-manager/configuring-service-graph-connector-for-excel.md)

