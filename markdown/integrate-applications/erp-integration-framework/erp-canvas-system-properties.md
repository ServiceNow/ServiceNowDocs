---
title: Zero Copy Connector for ERP system properties
description: System properties that control Zero Copy Connector for ERP behavior, including debug logging, OData connections, and ETL extraction settings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/erp-integration-framework/erp-canvas-system-properties.html
release: brazil
product: ERP Integration Framework
classification: erp-integration-framework
topic_type: reference
last_updated: "2026-11-10"
reading_time_minutes: 4
keywords: [erp, canvas, erp canvas, integration, data hub, zero, copy, connector, sap, system, property, properties]
breadcrumb: [Reference, Zero Copy Connector for ERP, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Zero Copy Connector for ERP system properties

System properties that control Zero Copy Connector for ERP behavior, including debug logging, OData connections, and ETL extraction settings.

Configure the following properties in the System Properties \[sys\_properties\] table to control Zero Copy Connector for ERP behavior.

**Note:** To open the System Properties \[sys\_properties\] table, enter `sys_properties.list` in the navigation filter.

<table id="table_orv_d3b_2fc"><thead><tr><th>

Property

</th><th>

Type

</th><th>

Description

</th></tr></thead><tbody><tr><td>

com.snc.uib.sn\_erp\_integration.debug.level

</td><td>

integer

</td><td>

Debug log level.

 -   0 is inactive
-   1 is the least level of detail
-   9 is the highest level of detail

 Logging occurs in the ERPIntegrationLog class.

</td></tr><tr><td>

glide.ui.sn\_erp\_integration\_etl\_extraction\_source\_activity.fields

</td><td>

string

</td><td>

Extraction tables activity fields.

</td></tr><tr><td>

glide.ui.sn\_erp\_integration\_model\_activity.fields

</td><td>

string

</td><td>

ERP Model activity formatter fields.

</td></tr><tr><td>

glide.ui.sn\_erp\_integration\_remote\_table\_activity.fields

</td><td>

string

</td><td>

Remote table activity formatter fields.

</td></tr><tr><td>

glide.ui.sn\_erp\_integration\_scheduled\_extraction\_activity.fields

</td><td>

string

</td><td>

ETL Scheduled Extraction formatter fields.

</td></tr><tr><td>

sn\_erp\_integration.catalog\_service\_path \(this property must be created manually\)

</td><td>

string

</td><td>

After the hostname and port, this path is used to connect with the SAP catalog service on every ERP system in the instance. The default is `/sap/opu/odata/iwfnd/CATALOGSERVICE;v=2/ServiceCollection`.

 The value must be the address of the OData Service Catalog. This property applies to all ERP systems in the instance. You can't set a different catalog service path for each system. If an ERP system exposes its catalog service at a different path, its services aren't retrieved. To use those services, add them manually. For more information, see [Add an OData service manually in Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erp-add-a-service-manually.md).

 After creating the property and setting its value to the catalog service path, a list of all services is retrieved from SAP. The information is stored in an XML file and attached to the system record. The XML can be used later. For example, parse the XML while offline with no connection to SAP.

 **Note:** To update the table catalog information after the catalog service changes, first remove the attachment displayed on the ERP Systems page. Then, run the retrieval process again to refresh the list.

</td></tr><tr><td>

sn\_erp\_integration.db\_memory\_limit\_mb

</td><td>

integer

</td><td>

Database memory limit in megabytes per request. When the limit is reached, data is written to disk.

</td></tr><tr><td>

sn\_erp\_integration.debug.sapresponse.size

</td><td>

integer

</td><td>

Number of bytes of the reply from SAP probe to output from step that calls SAP.

</td></tr><tr><td>

sn\_erp\_integration.enableModelModification

</td><td>

true \| false

</td><td>

Enables cloning and modification of models in the Zero Copy Connector for ERP application.

</td></tr><tr><td>

sn\_erp\_integration.etl.rfc\_response\_timeout\_minutes

</td><td>

integer

</td><td>

Number of minutes to wait for the MID Server response to an RFC extraction before the extraction queue, and the extraction task if it's still extracting, are set to Error. The wait time includes flow queueing, MID Server pickup, and the SAP page generation call. The default is 30.

 Increase the value if healthy RFC extractions on your instance take longer than the timeout. A MID Server response that arrives after the queue is set to Error is ignored. Set the value to 0 or less to turn off the check.

 Applies to RFC extractions only. For more information, see [Zero Copy Connector for ERP troubleshooting](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erp-canvas-troubleshooting.md).

</td></tr><tr><td>

sn\_erp\_integration.heartbeat\_enabled

</td><td>

true \| false

</td><td>

Turns the heartbeat feature on or off.

</td></tr><tr><td>

sn\_erp\_integration.keep\_pages\_on\_mid\_on\_error

</td><td>

true \| false

</td><td>

Retains data on the MID Server when errors occur.

</td></tr><tr><td>

sn\_erp\_integration.max\_in\_loaded\_state

</td><td>

integer

</td><td>

Maximum number of pages in loaded state per process. When more pages are in loaded state, the ETL process waits until fewer pages are in loaded state before sending the next batch.

</td></tr><tr><td>

sn\_erp\_integration.odata\_max\_record\_fetch\_limit

</td><td>

integer

</td><td>

Limits the number of records fetched for GET calls by adding the $top parameter to the OData calls. This reduces the number of records read from the OData endpoint.

</td></tr><tr><td>

sn\_erp\_integration.probe.paging.tech

</td><td>

choice list

</td><td>

Paging technology.

</td></tr><tr><td>

sn\_erp\_integration.response\_timeout

</td><td>

integer

</td><td>

Specifies the timeout value for the OData response. If OData calls time out frequently, increase the timeout value. Specify the value in seconds. The default is 100 seconds. This value is used for responses both from external web and from a MID Server.

</td></tr><tr><td>

sn\_erp\_integration.result\_page\_size

</td><td>

integer

</td><td>

Number of records to retrieve from the external system. The default global property for all extractions is set to 50. To override the global property, specify an extraction-source-specific page size with the sn\_erp\_integration\_result\_page\_size system property.

</td></tr><tr><td>

sn\_erp\_integration.sap\_output\_pagesize

</td><td>

integer

</td><td>

Page size of output from MID Server.

</td></tr><tr><td>

sn\_erp\_integration.sap\_pagesize

</td><td>

integer

</td><td>

Page size for database requests from MID Server to SAP.

</td></tr><tr><td>

sn\_erp\_integration.save\_erp\_attachment

</td><td>

true \| false

</td><td>

Set this property to true to save the latest response from your ERP system as an attachment on the ERP remote table.

 Updating the attachment setting on the ERP remote table to **use attachment** skips the request to the ERP system and shows the data stored in the attachment.

 Requires the sn\_erp\_integration.erp\_admin role to change.

</td></tr><tr><td>

sn\_erp\_integration.storage\_pagesize

</td><td>

integer

</td><td>

Size of each batch insert to storage after response from SAP.

</td></tr><tr><td>

sn\_erp\_integration.use\_cookies

</td><td>

true \| false

</td><td>

Specifies whether cookies must be used for the OData connection.

</td></tr><tr><td>

sn\_erp\_integration.use\_csrf\_token

</td><td>

true \| false

</td><td>

Indicates whether a CSRF token is sent for OData calls in Zero Copy Connector for ERP operations.

</td></tr></tbody>
</table>**Parent Topic:**[Zero Copy Connector for ERP reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erp-integration-reference.md)

