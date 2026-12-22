---
title: Configure elastic event pull connectors for MPN
description: Configure a mobile private network \(MPN\) pull connector instance to collect metrics, including latency KPIs, from specified KPI domains in Elastic data store. The connector publishes metrics for assurance monitoring and analytics.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-service-ops/telecommunications-service-operations-management/configure-mpn-connectors-for-events-and-metrics.html
release: brazil
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Configure event and metric connectors, Configure Telecom Assurance, Configure, Telecommunications Service Operations Management]
---

# Configure elastic event pull connectors for MPN

Configure a mobile private network \(MPN\) pull connector instance to collect metrics, including latency KPIs, from specified KPI domains in Elastic data store. The connector publishes metrics for assurance monitoring and analytics.

## Before you begin

The MID Server MID Server must have Access Control \(ACL\) records for each of the following tables:

-   `sn_tsom_em_conns_kpi_definitions` \(KPI definitions table\)
-   `cmdb_ci_network_service_instance`
-   `cmdb_ci_appl`

For more information, see [Set up a MID Server role](https://www.servicenow.com/docs/r/servicenow-platform/mid-server/t_SetupMIDServerRole.html).

The CIs that you collect metrics for must exist in the CMDB table that you set in the **configuration\_item\_version\_resolution\_filter** parameter, with the mapped fields populated. The connector uses these fields to find each CI and its software version.

Roles required: tsom\_assurance\_admin and assigned roles for MID Server.

## Procedure

1.  Navigate to **All** &gt; **Event Management** &gt; **Integrations** &gt; **Connector Definitions**.

2.  Select **Nokia MPN Pull Connector**.

3.  Open an existing connector instance or create one:

    -   To use an existing instance, select it from the **Connector Instances** list and edit only the fields you need to change.
    -   To create an instance, select **New** and complete all required fields as described in the following steps.
4.  On the form, fill in the fields.

<table id="table_fwp_tj2_kjc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Host IP

</td><td>

URL of the MPN host

</td></tr><tr><td>

Credential

</td><td>

Username and password for basic authentication

</td></tr><tr><td>

Vendor

</td><td>

Vendor of the MPN deployment. The default value is `Nokia`.

</td></tr><tr><td>

configuration\_item\_version\_resolution\_filter

</td><td>

JSON object that tells the connector how to find each CI and its software version in the CMDB. The key is the CMDB table to search. The value is an array of mappings, each from a field in the Elastic source document to a field in that table. Use dot notation for nested source fields. This field is required.

 For example, the following value matches the source `correlation_id` and `hw_id` fields to the `correlation_id` and `model_number` fields on network service instance CIs:

 ```
{
  "cmdb_ci_network_service_instance": [
    { "correlation_id": "correlation_id" },
    { "hw_id": "model_number" }
  ]
}
```

 If no CI matches, the connector uses the `enriched_data.Release` value from the source document.

</td></tr><tr><td>

kpi\_domain identifier

</td><td>

Domains to collect metrics from. Leaving the field empty collects metrics from all domains. Entering one or more domain identifiers, with values separated by commas \(for example, `RAN, Core`\) collect metrics only from specific domains.

</td></tr><tr><td>

Metrics collection schedule

</td><td>

How often, in seconds, the connector collects metrics.

</td></tr></tbody>
</table>    **Note:** The **Nokia Latency Collector Metrics** connector instance in the **Connector Instances** list collects the latency KPIs from a separate Elasticsearch index. For a list of the latency KPIs collected and how the derived KPI is calculated, see [MPN latency KPIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/nokia-mpn-latency-kpis.md).

5.  Add a MID Server.

    1.  In the **MID Servers for Connectors** section, select the plus icon next to **Insert a new row**.

    2.  In the **MID Server** field, enter the name of the MID Server.

    3.  Save your selection by selecting the green check mark.

6.  Enable the connector instance by selecting the **Active** check box.

    You can't activate the instance until **configuration\_item\_version\_resolution\_filter** has at least one field mapping. If it has none, the instance stays inactive and an error message appears.

    The connector begins collecting metrics from Elastic data store.

7.  Select **Update**.


## Result

The connector instance collects metrics, including latency KPIs, from the specified KPI domains in Elastic data store and publishes them for assurance monitoring and analytics.

**Parent Topic:**[Configure event and metric connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/configure-event-and-metric-connectors.md)

**Related topics**  


[MPN latency KPIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/nokia-mpn-latency-kpis.md)

[View metric to CI and resource binding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/view-metric-to-CI-binding.md)

[Event field mapping configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/c_EMEventFieldMapping.md)

[Create an event rule to bind metric events to host CIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-rule-bind-metrics-to-host.md)

[View metric values in the Insights Explorer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/view-metrics-explorer.md)

[Create an Insights Explorer view](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/create-metric-explorer-view.md)

