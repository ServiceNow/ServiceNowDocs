---
title: Create an API token
description: Create an API token to be used by the Service Graph Connector for Tanium Atlas.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/service-graph-connectors/sgc-tanium-atlas-create-api-token.html
release: australia
product: Service Graph Connectors
classification: service-graph-connectors
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure the Tanium environment, Tanium Atlas, Service Graph Connectors, Integrating third-party data into CMDB, Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Create an API token

Create an API token to be used by the Service Graph Connector for Tanium Atlas.

## Before you begin

Role required: Tanium administrator

## About this task

To follow Tanium's security best practices, the token must be bound to an identity that has only the roles required by the integration—not a privileged administrator account. For more information, see [Service Graph Connector for Tanium Atlas](https://help.tanium.com/bundle/ug_itam/page/servicenow/itam/sgc_atlas.html) and [Creating API tokens for ServiceNow](https://help.tanium.com/bundle/ug_itam/page/servicenow/itam/create_api_key_endpoints.html#create_api_key_endpoints_it_asset_management).

The Service Graph Connector for Tanium Atlas doesn't include an endpoint filter and doesn't use the Tanium Asset view filtering that the Service Graph Connector for Tanium uses to exclude endpoints from the CMDB. The connector imports every endpoint that the Tanium service account or persona bound to its API token can view, as determined by the computer management groups that are assigned to that account or persona. To limit which endpoints the connector imports, assign only the computer management groups that contain those endpoints to the service account or persona before you create the API token \(see [Reference: Restrict which endpoints the connector imports](https://help.tanium.com/bundle/ug_itam/page/servicenow/itam/restrict_endpoints.html#restrict_endpoints_it_asset_management)\).

## Procedure

1.  Log in to the **Tanium Atlas Console**.

2.  Navigate to **Administration** &gt; **Permissions** &gt; **API Tokens**.

3.  Select **New API Token**.

4.  Configure the following values:

    -   **Notes**: Enter the integration name and the ServiceNow instance.
    -   **Expiration**: Set the value to more than `7 days` \(recommended\).

        **Note:** ServiceNow verifies token validity every 24 hours. If the token validity is 1 day or less, the token is rotated.

    -   **Trusted IP Addresses**: Enter the IP addresses of the ServiceNow MID Server or instance.
5.  Select **Create**.

6.  Copy the token and store the token information securely.


## What to do next

Provide the API token to the ServiceNow administrator who configures the data source for the Service Graph Connector for Tanium Atlas.

