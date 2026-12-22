---
title: Metric-to-CI binding
description: Metric-to-CI binding associates metrics collected by a pull connector with configuration items \(CIs\) in the Configuration Management Database \(CMDB\). Each supported connector uses default binding logic, which you can override with a custom implementation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-service-ops/telecommunications-service-operations-management/metric-to-ci-binding-tsom-sgc.html
release: brazil
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 5
breadcrumb: [Performance management: Metric collection, Telecom Assurance, Explore, Telecommunications Service Operations Management]
---

# Metric-to-CI binding

Metric-to-CI binding associates metrics collected by a pull connector with configuration items \(CIs\) in the Configuration Management Database \(CMDB\). Each supported connector uses default binding logic, which you can override with a custom implementation.

## Metric-to-CI binding process

When a metric is collected, the platform runs the following sequence to associate each metric with a CMDB CI:

1.  The connector pulls metric data from the vendor and stores it in the metric base \(Clotho\).
2.  If the metric isn't yet bound to a CI, the metric base framework automatically creates an event to record the request for a binding.
3.  An event field mapping rule fires on the new event. Telecommunications Service Operations Management ships preconfigured event field mapping rules for each supported connector source.
4.  The rule delegates to a scripted extension that resolves the appropriate CI for the event. The script updates the `cmdb_ci` field on the event with the resolved CI.
5.  The binding appears in the Metric to CI mappings table. All subsequent metric data for that source-resource pair is then associated with the bound CI directly, without creating another event.

If the scripted extension can't resolve a CI, the event's `cmdb_ci` field is left empty and the metric data is stored in the metric base unbound.

## Default behavior for MPN metrics

No additional configuration is required for CI binding. A scripted extension named `NokiaMPNMetricCIMapper` handles metric-to-CI binding for the MPN pull connector by firing on matching events through an event field mapping rule.

The extension tries the following event fields in order, stopping at the first match. The first lookup uses the CMDB table named in `additional_info.ciClass` on the event \(defaulting to `cmdb_ci`\); the remaining lookups run against `cmdb_ci`.

|Order|Event field|Lookup behavior|
|-----|-----------|---------------|
|1|`additional_info.name`|Matched against `name` on the class specified by `additional_info.ciClass`|
|2|`additional_info.pmDataSource.dn`|Matched by distinguished name traversal in `cmdb_ci`, using the deepest matching component|
|3|`additional_info.pmDataSource.serial_no`|Matched against `serial_number` in `cmdb_ci`|
|4|`additional_info.pmDataSource.hw_id`|Matched against `name` in `cmdb_ci`|
|5|`additional_info.pmDataSource.nhg_alias`|Matched against `name` in `cmdb_ci`|

The `additional_info.name` and `additional_info.pmDataSource.dn` fields can each hold a comma-separated list of values. The extension tries the values from right to left, and the first value that resolves to a CI wins.

On a match, the extension sets the `cmdb_ci` and `ci_type` fields on the event.

## Binding in multi-site deployments

When two sites have CIs with the same name, the extension uses the site identifier on the event to select the CI that belongs to the correct site. The site identifier is the `Assurance_ID` value in `additional_info.pmDataSource`. RAN KPIs carry no `Assurance_ID`, so the extension uses the `nhg_alias` value instead.

The name, distinguished name, serial number, `hw_id`, and `nhg_alias` lookups in the MPN metric event CI lookup order table all apply the same site rule against the **Correlation ID** \(`correlation_id`\) field of the CI:

-   A CI whose `correlation_id` matches the site identifier is preferred.
-   If no such CI exists, a CI with an empty `correlation_id` is used. This fallback lets single-site deployments and CIs that aren't tagged to a site bind normally.
-   A CI whose `correlation_id` belongs to a different site isn't bound.

To bind metrics to the correct CI when more than one site has identically named CIs, set the `correlation_id` of each CI to the `Assurance_ID` value of its site.

## Latency KPI binding

For latency KPIs, the extension tries a latency-specific lookup before the MPN metric lookup order. It runs only when the event has both a name, which holds an IP address, and a data network name \(DNN\) in `additional_info.pmDataSource` \(`prometheus.labels.apn_dnn`\).

1.  The extension finds the DNN CI in the `cmdb_ci_managed_network` table by name.
2.  It searches for the IP address among the name-value pairs of the DNN CI.
3.  If the matching key begins with `switch_ip`, the metric binds to the existing IP Address CI \(`cmdb_ci_ip_address`\) whose `ip_address` equals the IP address. This is the IP Address CI linked to the physical switch. The extension doesn't create a separate switch CI.
4.  For any other key, the metric binds to the network monitoring CI \(`cmdb_ci_network_monitoring`\) with that name.

If this lookup finds no CI, the extension continues with the lookup order for MPN metrics.

## Binding for health status events

Health status events resolve their CI separately from metrics. For each health status record, the CI is the one in the class configured on the health rule that has a `name` equal to the record's `resource_id` and a `correlation_id` equal to its `assurance_id`. Because the same element name can occur in more than one site, both values must match. There is no fallback to a CI with an empty `correlation_id`.

If no CI matches, the health status event is still created, but without a CI, and a warning is logged.

## Overriding the default binding behavior

If the shipped lookup logic doesn't match how your CMDB models the source data, you can override it by providing your own implementation of the `EventFieldMapping` extension point. The platform resolves the implementation at runtime by source name and rule name, so you can substitute your own logic without modifying product code.

For the procedure, see [Override default metric-to-CI binding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/override-metric-ci-binding-tsom-sgc.md).

**Related topics**  


[View metric to CI and resource binding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/view-metric-to-CI-binding.md)

[Event field mapping configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/c_EMEventFieldMapping.md)

[Create an event rule to bind metric events to host CIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-rule-bind-metrics-to-host.md)

[Configure elastic event pull connectors for MPN](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/configure-mpn-connectors-for-events-and-metrics.md)

[View metric values in the Insights Explorer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/view-metrics-explorer.md)

[Create an Insights Explorer view](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/create-metric-explorer-view.md)

[Resource binding](https://www.servicenow.com/docs/r/it-operations-management/metric-intelligence/resource-binding.html)

