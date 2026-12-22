---
title: Service Graph Connector for Tanium Atlas
description: Use the Service Graph Connector for Tanium Atlas to integrate the data discovered by Tanium Atlas into your ServiceNow instance to support various use cases.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/service-graph-connectors/sgc-integration-tanium-atlas.html
release: australia
product: Service Graph Connectors
classification: service-graph-connectors
topic_type: concept
last_updated: "2026-10-06"
reading_time_minutes: 2
breadcrumb: [Service Graph Connectors, Integrating third-party data into CMDB, Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Service Graph Connector for Tanium Atlas

Use the Service Graph Connector for Tanium Atlas to integrate the data discovered by Tanium Atlas into your ServiceNow instance to support various use cases.

## Request apps on the Store

Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

## Supported versions

-   Zurich Patch 4
-   Australia
-   Brazil

## Use cases

The following examples describe how you can use the Service Graph Connector for Tanium Atlas:

-   Maintain an accurate and up-to-date inventory of Tanium Atlas configuration items \(CIs\) in the CMDB.
-   Identify and assess dependencies between CIs discovered by Tanium Atlas.
-   Identify data quality issues, reconcile inconsistencies, and manage incidents and changes on discovered CIs.
-   Schedule periodic synchronization of Tanium Atlas data to keep your CMDB up to date.
-   Detect delta changes for efficient incremental imports from Tanium to the ServiceNow AI Platform.
-   Perform detailed hardware and software inventory tracking, with or without Software Asset Management \(SAM\) installed.
-   Track software usage and reclaim licenses by detecting removed software with SAM installed.

## Configuring a connection for the connector

Use the SGC Central view in the Service Graph Workspace or CMDB Workspace to install the connector and configure the connection. The view enables you to install and discover connectors and to manage the full life cycle of creating, editing, monitoring, and debugging connections. For instructions, see [Configure Service Graph Connector for Tanium Atlas using SGC Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgcc-configure-tanium-atlas.md).

## CMDB integrations dashboard

The Integration Commons for CMDB store app provides a dashboard with a central view of the status, processing results, and processing errors of all installed integrations. You can see metrics for all integration runs. You can filter the view to a specific CMDB integration, a specific time duration, or a specific integration run. For more details about monitoring Tanium Atlas integrations in the CMDB Integrations Dashboard, see [Using the CMDB Integrations Dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/cmdb-integration-commons/integration-commons-for-cmdb.md).

## Additional resources

See the following resources for additional information on the Tanium set up:

-   [Service Graph Connector for Tanium Atlas](https://help.tanium.com/bundle/ug_itam/page/servicenow/itam/sgc_atlas.html)
-   [Service Graph Connector for Tanium Atlas requirements](https://help.tanium.com/bundle/ug_itam/page/servicenow/itam/sgc_atlas_requirements.html)
-   [Creating API tokens for ServiceNow](https://help.tanium.com/bundle/ug_itam/page/servicenow/itam/create_api_key_endpoints.html#create_api_key_endpoints_it_asset_management)

**Related topics**  


[Service Graph Connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/cmdb-sgc-available.md)

[Configure the Tanium environment for the Service Graph Connector for Tanium Atlas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-cmdb-tanium-atlas-configure-task.md)

[Configure Service Graph Connector for Tanium Atlas using SGC Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgcc-configure-tanium-atlas.md)

[CMDB classes targeted in Service Graph Connector for Tanium Atlas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-classes.md)

[Data mapping for Service Graph Connector for Tanium Atlas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-data-mapping-tanium-atlas.md)

