---
title: Zero Copy Connector for ERP ERP model table field descriptions
description: The Entity fields tab for an enterprise resource planning \(ERP\) model in Zero Copy Connector for ERP displays the table fields that are included in the ERP model.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/erp-integration-framework/erp-canvas-erp-data-model-table-fields.html
release: brazil
product: ERP Integration Framework
classification: erp-integration-framework
topic_type: reference
last_updated: "2026-08-06"
reading_time_minutes: 1
keywords: [erp, canvas, erp canvas, integration, data hub, zero, copy, connector, sap, model, entity]
breadcrumb: [Field descriptions, Reference, Zero Copy Connector for ERP, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Zero Copy Connector for ERP ERP model table field descriptions

The **Entity fields** tab for an enterprise resource planning \(ERP\) model in Zero Copy Connector for ERP displays the table fields that are included in the ERP model.

For process details, see [Adding an entity to a Zero Copy Connector for ERP model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/add-an-entity-to-model.md).

Zero Copy Connector for ERP automatically scans the linked ERP system to retrieve the latest entity data. However, you can select the refresh icon to update the data on demand.

<table id="table_m1n_l3v_2yb"><thead><tr><th>

Column

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Field name

</td><td>

Name of the field on the ERP system.

</td></tr><tr><td>

Name

</td><td>

Name of the table on the ERP system that contains the field.

</td></tr><tr><td>

Field label

</td><td>

Natural language field name for the automatically mapped field on the ServiceNow AI Platform.

</td></tr><tr><td>

Is custom

</td><td>

Option to indicate whether the field on the ERP system is standard or customized.

</td></tr><tr><td>

ERP data type

</td><td>

Type of data the field contains. The options are:-   char \(character\)
-   date
-   decimal
-   numc \(number\)
-   time

</td></tr><tr><td>

Is queryable

</td><td>

Option to indicate whether you can retrieve data from the field without querying the source table.

 Smaller tables, such as a currency table, can have data stored locally and thus don't require a query to retrieve fields.

</td></tr><tr><td>

Updated

</td><td>

Date and time the field was most recently saved.

</td></tr></tbody>
</table>**Parent Topic:**[Zero Copy Connector for ERP field descriptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erp-canvas-field-descriptions.md)

