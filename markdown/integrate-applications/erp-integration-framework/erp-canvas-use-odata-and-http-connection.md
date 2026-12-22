---
title: Connecting Zero Copy Connector for ERP to ERP using OData
description: Extract data securely from ERP OData v2 APIs for use in remote tables and extraction tables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/integrate-applications/erp-integration-framework/erp-canvas-use-odata-and-http-connection.html
release: australia
product: ERP Integration Framework
classification: erp-integration-framework
topic_type: concept
last_updated: "2026-08-05"
reading_time_minutes: 3
keywords: [erp, canvas, erp canvas, model, integration, data hub, zero, copy, connector, sap, odata, connection]
breadcrumb: [Connecting Zero Copy Connector for ERP to SAP ECC and SAP S/4HANA, Configuring, Zero Copy Connector for ERP, Workflow Data Fabric]
---

# Connecting Zero Copy Connector for ERP to ERP using OData

Extract data securely from ERP OData v2 APIs for use in remote tables and extraction tables.

**Important:**

OData v2 doesn't use snapshot isolation, so you might experience some data consistency issues when retrieving data from an external ERP source.

## Providing OData access to users

You must have an ERP system enabled for OData connections.

To give users OData access, see the following instructions on the SAP help site: [Back-End Server: Assign OData Service Authorization to Users](https://help.sap.com/doc/saphelp_ssb/1.0/en-US/6f/0e415370107d77e10000000a441470/content.htm?no_cache=true).

## Enabling download of XML files

The glide.attachment.extensions system property restricts the file types that can be downloaded. This property is empty by default. Check that the xml file extension hasn't been added to this property. For more information, see [Restrict attachment file extensions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/t_DisablingTheDragAndDropFeature.md).

## System properties

The following are properties related to OData.

|Property|Type|Description|Create manually?|Role needed to edit property|
|--------|----|-----------|----------------|----------------------------|
|sn\_erp\_integration.odata\_max\_record\_fetch\_limit|integer|Limits the number of records fetched for GET calls by adding the $top parameter to the OData calls. This reduces the number of records read from the OData endpoint.|No|admin|
|sn\_erp\_integration.odata\_service\_path|string|After the hostname and port, this path is used to connect with any SAP OData service. Add a URL in **Value** to specify the OData service. The value is a single path, not a list of paths. The default is `/sap/opu/odata/sap`.|Yes|admin|
|sn\_erp\_integration.response\_timeout|integer|Specifies the timeout value for OData response. If OData calls time out frequently, increase the timeout value. Specify the value in seconds. The default is 100 seconds. This value is used for responses both from external web and from a MID Server.|No|admin or sn\_erp\_integration.erp\_admin|
|sn\_erp\_integration.use\_cookies|true \| false|Specifies whether to use cookies for an OData connection.|No|admin or sn\_erp\_integration.erp\_admin|
|sn\_erp\_integration.use\_csrf\_token|true \| false|Indicates whether a CSRF token is sent for OData calls in Zero Copy Connector for ERP operations.|No|admin or sn\_erp\_integration.erp\_admin|

**Note:** To add a property manually, verify that your scope is set to Zero Copy Connector for ERP, then navigate to sys\_properties.list and select **New**.

## Heartbeat information

For an ERP system, there are separate heartbeat indicators for RFC and HTTP. When a system is established, the heartbeats are set to active and the status is updated, including any errors. If the heartbeat calls are successful, BAPI and OData retrieval is triggered in parallel and the status appears on the system record.

\[Omitted image "erpc-system-heartbeats.png"\] Alt text: System record with OData retrieval status of completed.

## More information

For more information about using OData in Zero Copy Connector for ERP, see [Create an OData connection in Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/erp-integration-framework/create-an-odata-connection.md) and [OData capabilities supported by Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/erp-integration-framework/erp-data-hub-odata-query-capabilities.md).

-   **[Add an OData entity to a model operation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/erp-integration-framework/add-an-odata-entity-to-a-model-operation.md)**  
Specify the OData entity that a Zero Copy Connector for ERP \(Enterprise Resource Planning\) model uses for a read, update, or create operation.
-   **[OData capabilities supported by Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/erp-integration-framework/erp-data-hub-odata-query-capabilities.md)**  
Zero Copy Connector for ERP \(Enterprise Resource Planning\) supports the $select, $filter, and $orderby OData v2 query capabilities.
-   **[Create an OData connection in Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/erp-integration-framework/create-an-odata-connection.md)**  
Create an OData v2 connection to link to an ERP system so data can be extracted for use in remote tables and extraction tables.
-   **[Add an OData service manually in Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/erp-integration-framework/erp-add-a-service-manually.md)**  
When adding an entity to a model using OData, if the service you need isn't listed, add the service manually in Zero Copy Connector for ERP \(Enterprise Resource Planning\).
-   **[Configure OAuth authorization code flow for Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/erp-integration-framework/configure-oauth-authorization-code-flow-to-use-in-zero-copy-connector-for-erp.md)**  
Configure OAuth authorization code flow for SAP and use OAuth to authenticate and authorize users for OData endpoints.

**Parent Topic:**[Connecting Zero Copy Connector for ERP to SAP ECC and SAP S/4HANA](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/erp-integration-framework/erp-canvas-connect-to-sap.md)

