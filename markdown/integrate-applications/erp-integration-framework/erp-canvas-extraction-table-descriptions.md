---
title: Zero Copy Connector for ERP extraction table field descriptions
description: The Extraction table form in Zero Copy Connector for ERP enables you to create and edit extraction tables in the enterprise resource planning \(ERP\) model.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/erp-integration-framework/erp-canvas-extraction-table-descriptions.html
release: brazil
product: ERP Integration Framework
classification: erp-integration-framework
topic_type: reference
last_updated: "2026-08-06"
reading_time_minutes: 1
keywords: [erp, canvas, erp canvas, integration, data hub, zero, copy, connector, sap, extraction, table]
breadcrumb: [Field descriptions, Reference, Zero Copy Connector for ERP, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Zero Copy Connector for ERP extraction table field descriptions

The Extraction table form in Zero Copy Connector for ERP enables you to create and edit extraction tables in the enterprise resource planning \(ERP\) model.

For process details, see [Add an ERP extraction table in Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erp-canvas-add-new-extraction-table.md).

<table id="table_cv1_h3z_wxb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the ERP extraction table.

</td></tr><tr><td>

Table transform map

</td><td>

Map specifying the data relationships between the import set and the target table.

</td></tr><tr><td>

Target table link

</td><td>

Link to the table in which you want the transformed data to be added.

</td></tr><tr><td>

Application

</td><td>

Application scope: global or per application.

</td></tr><tr><td>

ERP model

</td><td>

ERP model for the extraction table source, which must be configured for you to select.

</td></tr><tr><td>

ERP module

</td><td>

ERP module in the ERP system, for example, sales orders or inventory. Select a module from the list. If the module you need isn't listed, contact [ServiceNow Technical Support](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB0547260).

 Each ERP module represents a distinct set of features and functions tailored to address business processes or activities.

</td></tr><tr><td>

Page size

</td><td>

Amount of data to read from the ERP system at a time. The default is 1000. Increasing the size might impact MID Server memory space.

</td></tr><tr><td>

Table transform map link

</td><td>

Link to the Glide table that caches and stores the extracted ERP data.After you save the extraction table, when you select the link, the ServiceNow AI Platform table opens in a new browser tab.

</td></tr><tr><td>

Short description

</td><td>

Brief description of the extraction table.

</td></tr><tr><td>

Long text

</td><td>

Longer description or more information about the extraction table.

</td></tr></tbody>
</table>**Parent Topic:**[Zero Copy Connector for ERP field descriptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erp-canvas-field-descriptions.md)

