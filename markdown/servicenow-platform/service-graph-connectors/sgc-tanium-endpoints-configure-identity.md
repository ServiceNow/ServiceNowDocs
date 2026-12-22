---
title: Configure an identity for binding the API token
description: Create either a service account \(recommended\) or a persona to bind the API token that is used by the Service Graph Connector for Tanium Atlas Endpoints. Use a persona only if a service account isn't permitted by your organization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/service-graph-connectors/sgc-tanium-endpoints-configure-identity.html
release: australia
product: Service Graph Connectors
classification: service-graph-connectors
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
breadcrumb: [Configure the Tanium environment, Tanium Atlas Endpoints, Service Graph Connectors, Integrating third-party data into CMDB, Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Configure an identity for binding the API token

Create either a service account \(recommended\) or a persona to bind the API token that is used by the Service Graph Connector for Tanium Atlas Endpoints. Use a persona only if a service account isn't permitted by your organization.

## Before you begin

Role required: Tanium administrator

## About this task

To follow Tanium's security best practices, the token must be bound to an identity that has only the roles required by the integration—not a privileged administrator account. For more information, see [Service Graph Connector for Tanium Atlas](https://help.tanium.com/bundle/ug_itam/page/servicenow/itam/sgc_atlas.html) and [Creating API tokens for ServiceNow](https://help.tanium.com/bundle/ug_itam/page/servicenow/itam/create_api_key_endpoints.html#create_api_key_endpoints_it_asset_management).

## Procedure

1.  Log in to the **Tanium Endpoint Console**.

2.  Navigate to **Administration** &gt; **Permissions**.

3.  Configure an identity for binding the API token.

    -   Configure a service account \(recommended\):
        1.  Select **Users**.
        2.  Add a user or edit an existing user:
            -   Select **New User**, and then specify a user name.
            -   If a user already exists, select the **Name** of the user, and then select **Edit Mode**.
    -   Configure a persona \(only if a service account isn't permitted by your organization\):
        1.  Select **Personas**.
        2.  Add a persona or edit an existing persona:
            -   Select **New Persona** to add a persona.
            -   If a persona already exists, select the **Name** of the persona, and then select **Edit Mode**.
4.  Assign the required roles:

    -   Interact Basic User
    -   Asset User
    -   Gateway User
    Manual permission configuration isn't required because these roles automatically assign all the necessary permissions \(such as Gateway API access and Sensor read access\).

5.  If the integration uses additional sensors, assign read permission for the additional sensors, and then enable access to their content sets.

6.  Assign the required Computer Group access to import data.

    If Computer Group access isn't assigned, data won't be returned after an API call.

7.  Assign users to the identity.

8.  Select **Save** to complete the configuration.


