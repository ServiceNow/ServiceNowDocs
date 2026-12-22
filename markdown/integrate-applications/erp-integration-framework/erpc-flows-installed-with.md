---
title: Flows installed with Zero Copy Connector for ERP
description: Zero Copy Connector for ERP \(Enterprise Resource Planning\) includes ERP flows that run automatically.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/erp-integration-framework/erpc-flows-installed-with.html
release: brazil
product: ERP Integration Framework
classification: erp-integration-framework
topic_type: reference
last_updated: "2026-10-22"
reading_time_minutes: 1
keywords: [erp, canvas, erp canvas, integration, data hub, zero, copy, connector, sap, flow]
breadcrumb: [Reference, Zero Copy Connector for ERP, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Flows installed with Zero Copy Connector for ERP

Zero Copy Connector for ERP \(Enterprise Resource Planning\) includes ERP flows that run automatically.

You don't need to do anything to activate the flows, but you can customize them in Workflow Studio, for example, to change the time that they run each day. For more information, see [Edit a flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/flow-edit.md).

**Note:** Zero Copy Connector for ERP appears as **ERP Integration** when you work with it in Workflow Studio.

The flows that Zero Copy Connector for ERP automatically runs are:

-   Get SAP BAPIs and tables when system becomes active: This flow runs as soon as the heartbeat for an ERP system is live. It detects and retrieves the available BAPIs \(Business Application Programming Interfaces\) and tables for use when managing models. This flow also reads the OData catalog service if the OData heartbeat is successful.
-   ETL SAP BAPIs and Tables From all systems: This flow calls the Get SAP BAPIs and tables when system becomes active. The flow runs every night to retrieve any changes to available BAPIs and tables on the ERP system.

The flows write data to the following tables:

-   sn\_erp\_integration\_sap\_tables
-   sn\_erp\_integration\_sap\_bapi\_list

**Parent Topic:**[Zero Copy Connector for ERP reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erp-integration-reference.md)

