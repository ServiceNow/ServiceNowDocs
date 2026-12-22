---
title: Header properties detection in Health Log Analytics
description: In Health Log Analytics, automatic header properties detection separates the transport header from the inner log message and forwards only the inner log message to the source type structure. The inner message contains the actual log data without including shipping information.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/health-log-analytics/hla-header-detection.html
release: brazil
product: Health Log Analytics
classification: health-log-analytics
topic_type: concept
last_updated: "2026-11-10"
reading_time_minutes: 2
keywords: [ServiceNow, Health Log Analytics, HLA, transport header, inner log message, disable header properties detection, automatic header detection, source type structure, shipping information, raw message]
breadcrumb: [Log data auto-mapping and mapping, Set up HLA on your instance, Configuring, Health Log Analytics, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Header properties detection in Health Log Analytics

In Health Log Analytics, automatic header properties detection separates the transport header from the inner log message and forwards only the inner log message to the source type structure. The inner message contains the actual log data without including shipping information.

The Health Log Analytics application supports header properties detection for Fluentd, Beats, and Syslog \(RFC 3164, RFC 5424\).

Starting with Version 33.0.27 - August 2024, the system also supports header properties detection for logs that follow the OpenTelemetry logs data model and semantic conventions. For more information, see the [OpenTelemetry Logs Data Model documentation](https://opentelemetry.io/docs/specs/otel/logs/data-model/).

You can disable header properties detection for a data input. In this case, the Health Log Analytics AI Engine stops extracting properties from the header. Forwarding the complete raw message to the source type structure can be useful in the following situations:

-   The inner log message lacks information for parsing, such as timestamp and severity.
-   The header contains information needed for structuring the log data.
-   The data input forwards the logs fully parsed.

For the procedure to disable header properties detection, see [Map raw log data manually](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/health-log-analytics/hla-data-input-mapping.md).

## Nested log format detection

Some logs contain a second log inside the first. For example, a log forwarder such as Fluentd adds an outer layer with its own timestamp, level, logger, and message, and the message itself holds the actual log. Header properties detection extracts the properties of the outer layer. HLA nested log format detection extracts the properties of the inner log, so that alerts and insights can use them.

With nested format detection, HLA examines the inner message while it analyzes your log data. If the timestamps in the inner message have the same format and appear in about the same position across the sampled logs, HLA identifies a nested format. It then sends the inner message to the AI parser, which generates a parser for the inner log. The parser extracts additional properties, such as the service and host, that support alert creation and give more detailed insights into your logs.

**Parent Topic:**[Log data auto-mapping and mapping in Health Log Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/health-log-analytics/hla-data-input-automapping.md)

