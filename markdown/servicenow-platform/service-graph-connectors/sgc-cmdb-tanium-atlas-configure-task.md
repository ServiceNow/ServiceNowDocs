---
title: Configure the Tanium environment for the Service Graph Connector for Tanium Atlas
description: Configure your Tanium environment to import data using the Service Graph Connector for Tanium Atlas.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/service-graph-connectors/sgc-cmdb-tanium-atlas-configure-task.html
release: australia
product: Service Graph Connectors
classification: service-graph-connectors
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 2
breadcrumb: [Tanium Atlas, Service Graph Connectors, Integrating third-party data into CMDB, Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Configure the Tanium environment for the Service Graph Connector for Tanium Atlas

Configure your Tanium environment to import data using the Service Graph Connector for Tanium Atlas.

## Before you begin

Role required: Tanium administrator

## About this task

The Service Graph Connector for Tanium Atlas authenticates to Tanium using an API token. To follow Tanium's security best practices, the token must be bound to an identity that has only the roles required by the integration—not a privileged administrator account. For more information, see [Service Graph Connector for Tanium Atlas](https://help.tanium.com/bundle/ug_itam/page/servicenow/itam/sgc_atlas.html) and [Creating API tokens for ServiceNow](https://help.tanium.com/bundle/ug_itam/page/servicenow/itam/create_api_key_endpoints.html#create_api_key_endpoints_it_asset_management).

|Identity|Description|
|--------|-----------|
|Service account \(recommended\)|Default identity. Provides the cleanest separation of integration permissions from human users.|
|Persona|Use this identity only if your organization doesn't permit dedicated service accounts.|

After you configure an identity, create an API token. Provide the resulting API token to the ServiceNow administrator who sets up the Service Graph Connector for Tanium Atlas.

**Note:** The Service Graph Connector for Tanium Atlas doesn't include an endpoint filter and doesn't use the Tanium Asset view filtering that the Service Graph Connector for Tanium uses to exclude endpoints from the CMDB. The connector imports every endpoint that the Tanium service account or persona bound to its API token can view, as determined by the computer management groups that are assigned to that account or persona. To limit which endpoints the connector imports, assign only the computer management groups that contain those endpoints to the service account or persona before you create the API token \(see [Reference: Restrict which endpoints the connector imports](https://help.tanium.com/bundle/ug_itam/page/servicenow/itam/restrict_endpoints.html#restrict_endpoints_it_asset_management)\).

## Procedure

1.  [Configure an identity for binding the API token](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-configure-identity.md).

    Configure either a service account \(recommended\) or a persona for binding the API token that is used by the Service Graph Connector for Tanium Atlas. Use a persona only if a service account isn't permitted by your organization. Create an identity that has only the roles required by the integration.

2.  [Create an API token](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-create-api-token.md).

    After configuring the identity \(service account or persona\), generate the API token to be used by the Service Graph Connector for Tanium Atlas.


