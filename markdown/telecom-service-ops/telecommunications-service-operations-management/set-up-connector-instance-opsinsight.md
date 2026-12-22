---
title: Configure the OpsInsight pull connector
description: Configure a connector instance to collect power and environmental metrics from OpsInsight datacenter facilities.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-service-ops/telecommunications-service-operations-management/set-up-connector-instance-opsinsight.html
release: brazil
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 5
keywords: [OpsInsight, connector instance, environmental metrics, MID Server]
breadcrumb: [Configure data center pull connectors, Configure event and metric connectors, Configure Telecom Assurance, Configure, Telecommunications Service Operations Management]
---

# Configure the OpsInsight pull connector

Configure a connector instance to collect power and environmental metrics from OpsInsight datacenter facilities.

## Before you begin

-   The TSOM Event Management Connectors application \(plugin ID com.sn\_tsom\_em\_connectors, scope **sn\_tsom\_em\_conns**\) must be installed.

-   The OpsInsight host name and API key must be available.


Role required: sn\_tsom\_em\_core.tsom\_assurance\_admin

## About this task

The OpsInsight connector collects power and environmental metrics from OpsInsight for every location that your API key can access. On each run, the connector authenticates with your API key, retrieves the locations, and then reads the metadata and current values for each location, room, device type, and device. If the session token expires during a run, the connector uses the API key to get a new token and retries the request once.

The connector collects metrics only. It doesn't collect events or alerts. It collects only the metrics that are registered and active in the connector instance's metrics list.

## Procedure

1.  Navigate to **All** &gt; **Event Management** &gt; **Integrations** &gt; **Connector Definitions**.

    **Note:** You can also discover and open this connector from Service Operations Workspace. From the navigation pane, select the AIOps Configuration Center icon, select **Add integration**, and search for **OpsInsight Pull Connector** in the Integration Launchpad.

2.  Select **OpsInsight Pull Connector**.

3.  Select **OpsInsight\_Instance** to edit the predefined connector instance, or select **New** to create another instance.

4.  In the **Host** field, enter the host name of your OpsInsight API.

    -   Enter the host name only, with no path and no trailing slash. The connector adds `https://` when you don't enter a protocol. To use HTTP, enter `http://` explicitly.

    -   If the API uses a non-standard port, include it in the host value, for example `host.example.com:8443`. The connector doesn't use the **Port** field.

    -   The predefined instance ships with `4m2s3p.procyon.opsinsight.io` as the host. Replace this value with your own host name.

5.  Create an API Key credential, enter your OpsInsight API key in the **API Key** field, and link the credential to the connector instance.

    The connector retrieves the API key from the API Key credential linked to the instance at runtime. The connector doesn't read other credential types.

6.  Turn on metric collection \(the **kpi** field\) and enter a collection interval.

    The predefined instance collects every 30 seconds. The connector definition's default interval is 60 seconds. Event collection settings have no effect on this connector.

7.  Enable the connector instance by selecting the **Active** check box.

    The predefined connector instance is already active.

8.  Select **Submit** for a new instance, or **Update** for the predefined instance.

    The metrics list and the MID Server list work only after the record is saved. After you submit a new instance, open it again.

9.  In the metrics list, add a row for each metric to collect, and make sure that each row is active.

    For each row, enter the connector's metric type and metric name, not the raw OpsInsight names. Names that aren't in the tables in this step pass through unchanged. If the form has a **Metric ID** field, enter `1`. The shipped rows use 1, and the connector doesn't use the value.

    The predefined instance's list contains an active `kw` metric for the Cabinet and Power Equipment metric types. The connector doesn't collect inactive metrics.

    |OpsInsight device|Metric type to enter|
    |-----------------|--------------------|
    |CABINET|Cabinet|
    |CIRCUIT, STS|Power Equipment|
    |CRAH|CRAC/CRAH|
    |PANEL|Panel|
    |PQM|Power Meter|

    |OpsInsight metric|Metric name to enter|
    |-----------------|--------------------|
    |CircuitWatts, CabinetWatts|kw|
    |Temperature\_Underfloor|SLATmp|
    |Humidity\_Underfloor|SLARh|
    |Temperature\_Remote|SLATmp\_Remote|
    |Humidity\_Remote|SLARh\_Remote|
    |Equipment\_Failure|Failure|
    |kW\_Input\_A, kW\_Output\_A \(same pattern for B and C\)|Phase A \(Phase B, Phase C\)|

    For all other metrics, replace hyphens with underscores, for example `Voltage_Input_A_B` or `Battery_Capacity_Percent`.

10. Add the MID Server.

    1.  In the MID Servers for Connectors section, select the plus icon next to **Insert a new row**.

    2.  In the **MID Server** field, enter the name of the MID Server.

    3.  Select the green check mark to save your selection.

11. Select **Update**.

12. Select **Test Connector**.

    **Note:** A passing test shows only that the MID Server can reach the host. The test doesn't check the API key. API key problems appear at the first collection run, in the **Last error message** field of the connector instance.

    The test succeeds when the OpsInsight API responds to a ping request with `pong`.

    If the test fails, verify the **Host** value and that the MID Server can reach the OpsInsight API.


## Result

The connector begins polling at the configured interval. The metrics that are registered for the connector instance arrive in MetricBase with the source `OpsInsight`. The connector creates configuration items \(CIs\) automatically. CI names follow the pattern `location_room_devicetype_device`, with every character other than letters, digits, and underscores replaced by an underscore.

If metrics don't appear for a device, the metric might not be registered or active for the connector instance. The connector skips any metric type or metric that isn't registered.

If collection stops returning data, check the **Last error message** field of the connector instance and the MID Server agent log. A bad API key might appear as a JSON parse error instead of an invalid key message, because the connector doesn't check the response status before parsing. Search the agent log for these strings:

-   `OpsInsightConnector`

-   `METRIC_PROCESSED`, which logs the expected, sent, and skipped counts

-   `Wrong timestamp`, which marks metrics that the connector skipped because their timestamp was invalid or earlier than 2025


**Parent Topic:**[Configure event and metric connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/configure-event-and-metric-connectors.md)

