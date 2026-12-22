---
title: Configure the StackInfra pull connector
description: Configure a connector instance to collect power metrics from StackInfra datacenter devices.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-service-ops/telecommunications-service-operations-management/set-up-connector-instance-stackinfra.html
release: brazil
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: task
last_updated: "2026-12-06"
reading_time_minutes: 5
keywords: [StackInfra, connector instance, power metrics, MID Server]
breadcrumb: [Configure data center pull connectors, Configure event and metric connectors, Configure Telecom Assurance, Configure, Telecommunications Service Operations Management]
---

# Configure the StackInfra pull connector

Configure a connector instance to collect power metrics from StackInfra datacenter devices.

## Before you begin

-   The TSOM Event Management Connectors plugin \(**sn\_tsom\_em\_conns**\) must be installed.

-   An API Key credential record must exist for the StackInfra OAuth2 client secret. The client secret must not be stored as a connector instance parameter.

-   The StackInfra client ID and the base URL of the StackInfra OAuth2 authorization server must be available.

-   A MID Server must be installed and running, and it must have network access to both the StackInfra API server \(the **Host** value\) and the OAuth2 authorization server \(the **auth\_url** value\).


Role required: sn\_tsom\_em\_core.tsom\_assurance\_admin

## About this task

The StackInfra connector collects power metrics from StackInfra for your client ID. On each run, the connector gets an OAuth2 token, and then retrieves the service details for your client ID. The service details list each device and the data points for that device. The connector reports the individual device readings.

The connector collects metrics only; it doesn't collect events. By default, the connector instance collects metrics every 30 seconds.

The connector collects only the metrics that are registered for the connector instance. The predefined connector instance collects the `Power Active Total` metric for Power Distribution Unit / Integrated Instrumentation devices.

## Procedure

1.  Navigate to **All** &gt; **Event Management** &gt; **Integrations** &gt; **Connector Definitions**.

    **Note:** You can also discover and open this connector from Service Operations Workspace. From the navigation pane, select the AIOps Configuration Center icon, select **Add integration**, and search for **StackInfra Pull Connector** in the Integration Launchpad.

2.  Select **StackInfra Pull Connector**.

3.  Select **StackInfra\_Instance** to edit the predefined connector instance, or select **New** to create another instance.

4.  In the **Host** field, enter the host name of the StackInfra API.

    Don't add a trailing slash or a path. If you don't enter a protocol, the connector uses HTTPS.

5.  In the Connector Instance Values related list, add or edit a row for each of the following parameters.

    |Parameter|Description|
    |---------|-----------|
    |client\_id|OAuth2 client ID for your StackInfra account. The connector also uses this value to retrieve the service details for your account.|
    |auth\_url|Base URL of the OAuth2 authorization server. Enter the full URL, including `https://`, without a trailing slash. The connector adds `/oauth2/token` to this value to request a token.|
    |debug|Option to turn on debug logging for troubleshooting. Enter `true` \(lowercase\) to turn on debug logging. Any other value, or an empty value, keeps it off.|

6.  In the **Credential** field, select the API Key credential that contains the StackInfra OAuth2 client secret.

    The connector retrieves the client secret from the API Key credential linked to the instance at runtime. The connector doesn't read other credential types. Make sure that the credential is available to the MID Server that you add to this instance. If the MID Server can't use the credential, the token request fails and the connection test fails.

7.  If you created a new instance, select **Submit** to save it, and then reopen it.

8.  Review the metrics list for the connector instance and make sure that the metrics you need to collect are active.

    The connector collects only the active rows in the connector instance's metrics list \(`sn_em_connector_instance_metrics`\). The predefined connector instance's list contains an active `Power Active Total` metric for the Power Distribution Unit / Integrated Instrumentation device type. The connector doesn't collect inactive metrics.

    A new instance starts with an empty metrics list. To add a metric, add a row with its metric type and metric name. These values must match the StackInfra device type and data point name exactly, including capitalization. The connector skips a value that doesn't match, without displaying an error.

9.  Add the MID Server.

    1.  In the MID Servers for Connectors section, select the plus icon next to **Insert a new row**.

    2.  In the **MID Server** field, enter the name of the MID Server.

    3.  Select the green check mark to save your selection.

10. Turn on the connector instance by selecting the **Active** check box.

    The predefined connector instance is inactive until you select this check box.

11. Select **Update**.

12. Select **Test Connector**.

    The test succeeds when the StackInfra API returns the service details for your client ID.

    If the test fails, verify the **Host**, **client\_id**, and **auth\_url** values, and verify that the linked API Key credential contains the correct client secret. Also verify that the MID Server is running, that it can reach the **Host** and **auth\_url** servers, and that the credential is available to the MID Server.


## Result

The connector begins collecting metrics every 30 seconds, and the metrics that are registered for the connector instance appear in MetricBase.

The connector names each configuration item `<location>_<device name>`, with any character other than a letter, digit, or underscore replaced by an underscore. The connector skips a reading that has a missing or invalid timestamp.

If metrics don't appear for a device, the metric might not be registered for the connector instance. The connector skips any device type or metric that isn't registered.

**Parent Topic:**[Configure event and metric connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/configure-event-and-metric-connectors.md)

