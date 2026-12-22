---
title: Equinix connector metrics and alerts
description: The Equinix pull connector collects power metrics at the cabinet and circuit levels, environmental metrics at the zone level, and system alerts, which it forwards as events.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-service-ops/telecommunications-service-operations-management/equinix-connector-metrics.html
release: brazil
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 5
keywords: [Equinix, metrics, reference]
breadcrumb: [Reference, Telecommunications Service Operations Management]
---

# Equinix connector metrics and alerts

The Equinix pull connector collects power metrics at the cabinet and circuit levels, environmental metrics at the zone level, and system alerts, which it forwards as events.

## Cabinet metrics

The connector collects the following power metrics by default for each cabinet in the account's facility hierarchy. The connector names each cabinet in MetricBase by combining the IBX code, the level \(`CABINET`\), and the Equinix cabinet label, and replacing colons and other special characters with underscores. For example, the cabinet `SG3:03:070210:0308` in IBX `SG3` appears as `SG3_CABINET_SG3_03_070210_0308`.

The connector collects a field only if an active row for it exists in the connector instance's metrics list. To collect other fields from the Equinix power response, such as `powerFactor` or `percentageKva`, add an active row to the metrics list with metric type **Cabinet** and the exact field name.

|Metric|Description|
|------|-----------|
|kw|Real power draw, in kilowatts \(kW\).|
|kva|Apparent power draw, in kilovolt-amperes \(kVA\).|
|amps|Current, in amperes.|

## Circuit metrics

The connector collects the following power metrics by default for each circuit in the account's facility hierarchy. The connector names each circuit in MetricBase by combining the IBX code, the level \(`CIRCUIT`\), and the Equinix circuit identifier \(`levelValue`\), and replacing colons and other special characters with underscores.

|Metric|Description|
|------|-----------|
|kw|Real power draw, in kilowatts \(kW\).|
|kva|Apparent power draw, in kilovolt-amperes \(kVA\).|
|amps|Current, in amperes.|

## Zone metrics

The connector collects the following environmental metrics for each zone in the account's facility hierarchy. The zone is identified in MetricBase by its Equinix zone label, for example `SG3:3:03:HALL7:Z1`.

|Metric|Description|
|------|-----------|
|Temperature|Ambient temperature for the zone, in degrees Celsius.|
|Humidity|Relative humidity for the zone, as a percentage.|

## CI binding for Equinix metrics

The Equinix connector doesn't create CIs. Instead, event rules bind incoming Equinix metrics to existing CIs in the CMDB. Each rule matches on the resource type that the connector reports for the metric, then looks up a CI whose **Name** exactly matches the cabinet identifier that Equinix reports \(`levelValue`\), for example `SG3:03:070210:0308`.

To bind cabinet metrics, Cabinet \[cmdb\_ci\_container\_cabinet\] CIs must already exist in the CMDB with names that match the Equinix cabinet identifiers.

|Event rule|Matches|CI binding|
|----------|-------|----------|
|Equinix Cabinet Event Rule|Metrics with resource starting with `Cabinet`|Binds to a Cabinet \[cmdb\_ci\_container\_cabinet\] CI whose name matches the cabinet's label.|
|Equinix Cage Event Rule|Events with resource starting with `Cage`|Binds to a Cage \[cmdb\_ci\_cage\] CI whose name matches the cage's label. The connector doesn't collect cage metrics.|
|Equinix Circuit Event Rules|Metrics with resource starting with `Circuit`|Not bound to a CI.|
|Equinix Temperature and Humidity Event Rule|Metrics named `temperature` or `humidity`|Not bound to a CI.|

## System alerts

The connector retrieves system alerts in a single paginated search \(100 alerts per page\) and forwards each alert as an event. The **accounts** parameter doesn't filter alerts.

The connector converts each Equinix system alert into one event. The following table shows how the alert fields map to the event fields.

|Event field|Value|
|-----------|-----|
|Source|`Equinix`|
|Node|The asset identifier of the alert \(`asset.assetUid`\), for example `SG3.GENSET-GS-3-A3`.|
|Resource and Type|The asset type of the alert \(`asset.assetType`\), for example `Generator`.|
|Message key|The display name of the alert condition \(`value.alertTagValueDisplayName`\), for example `Low Fuel Level`. If the alert has no display name, the connector uses the alert ID \(`alertUid`\).|
|Severity|Derived from the alert `status` value. See the following table.|
|Additional fields|The connector also sets `hostname`, `asset_type`, `alert_uid`, `alert_status`, and `alert_tag_value_display_name` on the event.|

The connector sets the event severity from the alert `status` value. The comparison isn't case-sensitive.

|Alert status|Event severity|
|------------|--------------|
|`critical`|1|
|`major`, `error`|2|
|`minor`, `warning`, `warn`|4|
|`clear`, `cleared`, `resolved`, `closed`, `normal`|5|
|Any other value, or no value|4|

The first run collects alerts from the previous 10 minutes.

**Parent Topic:**[Telecommunications Service Operations Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/components-installed-with-tsom.md)

**Related topics**  


[Configure the Equinix pull connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/set-up-connector-instance-equinix.md)

