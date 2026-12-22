---
title: Configure the Digital Realty pull connector
description: Configure a connector instance to collect power and equipment metrics from Digital Realty datacenter sites.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-service-ops/telecommunications-service-operations-management/set-up-connector-instance-digitalrealty.html
release: brazil
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: task
last_updated: "2026-12-06"
reading_time_minutes: 4
keywords: [Digital Realty, connector instance, power metrics, MID Server]
breadcrumb: [Configure data center pull connectors, Configure event and metric connectors, Configure Telecom Assurance, Configure, Telecommunications Service Operations Management]
---

# Configure the Digital Realty pull connector

Configure a connector instance to collect power and equipment metrics from Digital Realty datacenter sites.

## Before you begin

-   The TSOM EM Connectors plugin \(sn\_tsom\_em\_conns\) must be installed.

-   The Digital Realty API subscription key, authorization value, and client ID for your account must be available.


Role required: sn\_tsom\_em\_core.tsom\_assurance\_admin

## About this task

The Digital Realty connector collects metrics from the Digital Realty datacenter API. On each run, the connector gets an OAuth2 token, retrieves the list of sites, and then reads the current values and the data point definitions for each site. The connector skips any data point whose current value is empty or 0.

The connector collects only the metrics that are registered for the connector instance. The predefined connector instance collects the `kWTtl` metric for Power Meter devices and the `CmnFlt` metric for uninterruptible power supply \(UPS\) devices.

## Procedure

1.  Navigate to **All** &gt; **Event Management** &gt; **Integrations** &gt; **Connector Definitions**.

    **Note:** You can also discover and open this connector from Service Operations Workspace. From the navigation pane, select the AIOps Configuration Center icon, select **Add integration**, and search for **DigitalRealty Pull Connector** in the Integration Launchpad.

2.  Select **DigitalRealty Pull Connector**.

3.  Select **DigitalRealty\_Instance** to edit the predefined connector instance, or select **New** to create another instance.

    A new instance starts with an empty metrics list. Add a row for each metric \(metric type and metric name\). The metric type and metric name must exactly match the `AssetType` and `FunctionName` values in the Digital Realty API, including case.

4.  In the **Host** field, enter the host name of the Digital Realty API.

    Enter the host name only, without `https://`. The connector adds `https://` when it builds the token request URL.

5.  In the Additional Parameters related list of the connector instance, add a row for each of the following parameters.

    |Parameter|Description|
    |---------|-----------|
    |client\_id|OAuth2 client ID for your Digital Realty account.|
    |auth\_id|Full value of the `Authorization` header for the token request, including any prefix such as `Basic`. The connector sends this value unchanged, so the token request fails if the prefix is missing.|
    |auth\_key|Subscription key for the Digital Realty API.|

6.  Create an API Key credential, enter the Digital Realty OAuth2 client secret in the **API Key** field, and then select the credential in the **Credential** field of the connector instance.

    The connector retrieves the client secret from the API Key credential linked to the instance at runtime. If the credential isn't selected in the **Credential** field, the connector sends an empty secret and the token request fails. The connector doesn't read other credential types. Don't store the client secret as a connector instance parameter.

7.  Review the metrics list for the connector instance and make sure that the metrics you need to collect are active.

    The connector collects only the active rows in the connector instance's metrics list \(`sn_em_connector_instance_metrics`\). The predefined connector instance's list contains an active `kWTtl` metric for the Power Meter device type and an active `CmnFlt` metric for the UPS device type. The connector doesn't collect inactive metrics.

    The metric type and metric name of each row must exactly match the `AssetType` and `FunctionName` values in the Digital Realty API, including case. If they don't match, the connector collects no data for that row and doesn't display an error.

8.  Add the MID Server.

    1.  In the MID Servers for Connectors section, select the plus icon next to **Insert a new row**.

    2.  In the **MID Server** field, enter the name of the MID Server.

    3.  Select the green check mark to save your selection.

9.  Enable the connector instance by selecting the **Active** check box.

    The predefined connector instance is inactive until you select this check box.

10. Select **Update**.

11. Select **Test Connector**.

    The test succeeds when the Digital Realty API returns the list of data locations.

    If the test fails, verify the **Host** field and the **client\_id**, **auth\_id**, and **auth\_key** parameters, and verify that the API Key credential is selected in the **Credential** field and contains the correct client secret.


## Result

The connector begins polling on the configured schedule, and the metrics that are registered for the connector instance appear in MetricBase.

If metrics don't appear for a device, the metric might not be registered for the connector instance, or the data point might not have a current value. The connector skips any device type or metric that isn't registered and any data point whose value is empty or 0. The connector also collects nothing, without showing an error, if the metric type or metric name doesn't exactly match the `AssetType` or `FunctionName` value in the Digital Realty API \(case-sensitive\).

**Parent Topic:**[Configure event and metric connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/configure-event-and-metric-connectors.md)

