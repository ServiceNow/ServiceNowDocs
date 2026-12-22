---
title: Configure the Equinix pull connector
description: Configure a connector instance to collect power and environmental metrics from Equinix IBX datacenter facilities and forward alerts to Event Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-service-ops/telecommunications-service-operations-management/set-up-connector-instance-equinix.html
release: brazil
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [Equinix, connector instance, power metrics, environmental metrics, MID Server]
breadcrumb: [Configure data center pull connectors, Configure event and metric connectors, Configure Telecom Assurance, Configure, Telecommunications Service Operations Management]
---

# Configure the Equinix pull connector

Configure a connector instance to collect power and environmental metrics from Equinix IBX datacenter facilities and forward alerts to Event Management.

## Before you begin

-   The TSOM Event Management Connectors plugin \(com.sn\_tsom\_em\_connectors\) must be installed.
-   An API Key credential record must exist for the Equinix OAuth2 client secret. The client secret must not be stored as a connector instance parameter.
-   To bind metrics to CIs, the cabinet CIs for your Equinix facilities must exist in the CMDB as records in the Cabinet \[cmdb\_ci\_container\_cabinet\] table, with **Name** matching the Equinix cabinet labels. The connector doesn't create CIs. For more information, see [CI binding for Equinix metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/equinix-connector-metrics.md).

Role required: tsom\_assurance\_admin

## About this task

The connector runs two jobs. On the metrics schedule, it authenticates with OAuth2, gets the IBX sites for each account in **accounts**, and requests cabinet- and circuit-level power readings and zone-level environmental readings for each IBX. On the events schedule, it retrieves system alerts in pages of 100. Alerts aren't filtered by the **accounts** list; the connector retrieves all alerts that the OAuth2 client can access.

You can configure multiple accounts on a single connector instance by entering a comma-separated list of account numbers.

## Procedure

1.  Navigate to **All** &gt; **Event Management** &gt; **Integrations** &gt; **Connector Definitions**.

    **Note:** You can also discover and open this connector from Service Operations Workspace. From the navigation pane, select the AIOps Configuration Center icon, select **Add integration**, and search for **Equinix Pull Connector** in the Integration Launchpad.

2.  Select **Equinix Pull Connector**.

3.  Create or edit a connector instance.

    |Goal|Action|
    |----|------|
    |**Create an instance**|Select **New**.|
    |**Edit an instance**|Select the existing instance.|

4.  In the **Host** field, enter the hostname of the Equinix Colo Portal Open API, for example `api.equinix.com`.

    Enter a hostname with no path. If you omit `https://`, the connector adds it.

5.  Complete the following fields.

    |Field|Description|
    |-----|-----------|
    |client\_id|OAuth2 client ID for your Equinix account.|
    |accounts|Comma-separated list of Equinix account numbers to poll. Don't include spaces. Example: `123456,234567`.|
    |debug|Field that must remain empty.|

6.  Create an API Key credential, enter the Equinix OAuth2 client secret in the **API Key** field, and link the credential to the connector instance.

    The connector retrieves the client secret from the API Key credential linked to the instance at runtime. The connector doesn't read other credential types.

7.  Add the metrics that you need the connector instance to collect to its metrics list.

    A new connector instance has no metrics, and it collects nothing until you add rows to its metrics list \(`sn_em_connector_instance_metrics`\). The connector collects only active rows. The metric names must match exactly, including case. The supported metrics are:

    -   Cabinet: `amps`, `kva`, `kw`
    -   Circuit: `amps`, `kva`, `kw`
    -   Zone: `Temperature`, `Humidity`
    The metric names `amps`, `kva`, and `kw` are lowercase. `Temperature` and `Humidity` are capitalized. The connector doesn't collect deactivated metrics.

8.  Add the MID Server.

    1.  In the MID Servers for Connectors section, select the plus icon next to **Insert a new row**.

    2.  In the **MID Server** field, enter the name of the MID Server.

    3.  Select the green check mark to save your selection.

9.  Save the connector instance.

    |Goal|Action|
    |----|------|
    |**Save a new instance**|Select **Submit**.|
    |**Save changes to an existing instance**|Select **Update**.|

10. Select **Test Connector**.

    A successful test confirms that authentication and the hierarchy call for the first account in **accounts** both succeed. The test doesn't check the other accounts, or access to the power, environment, or alerts APIs.

    If the test fails, the API Key credential might not be linked to the connector instance, or it might not contain the correct OAuth2 client secret. Verify the credential and the **client\_id** and **Host** values. Also check the **accounts** value, and make sure that the MID Server can reach the host, for example through a proxy or firewall.

11. Activate the connector instance by selecting the **Active** check box.

12. Select **Update**.


## Result

The connector begins polling on the configured schedule. Power and environmental readings appear in MetricBase, and cabinet readings link to the matching cabinet CIs. System alerts are forwarded to Event Management. The first run collects alerts from the previous 10 minutes.

If power readings don't appear for a cabinet, the cabinet CI might not exist in the CMDB, or its name might not match the Equinix cabinet label.

**Parent Topic:**[Configure event and metric connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/configure-event-and-metric-connectors.md)

