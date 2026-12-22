---
title: Configure an anomaly alert for an MPN data input
description: Configure a log anomaly alert for a Mobile Private Network \(MPN\) data input that generated its own source type.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-service-ops/telecommunications-service-operations-management/configure-anomaly-alert-for-new-mpn-data-input.html
release: brazil
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [MPN, anomaly alert, Health Log Analytics, log anomaly alert]
breadcrumb: [Configure event and metric connectors, Configure Telecom Assurance, Configure, Telecommunications Service Operations Management]
---

# Configure an anomaly alert for an MPN data input

Configure a log anomaly alert for a Mobile Private Network \(MPN\) data input that generated its own source type.

## Before you begin

A data input and, if applicable, a source type must exist, as described in [Extend MPN security log collection with a data input](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/extend-mpn-security-log-collection-with-a-new-data-input.md).

Role required: tsom\_assurance\_admin

## About this task

The predefined **MPN Security Log Anomaly** alert is configured for the predefined MPN source type. It fires on each `ERROR` log event, with no aggregation window, and creates an alert with Major severity. If your data input generated its own source type, configure a matching alert for it.

## Procedure

1.  Navigate to **All** &gt; **Health Log Analytics** &gt; **Log Anomaly Detection** &gt; **Define Alert** and select **Create Alert**.

2.  Select the index corresponding to the data input and source type pairing you configured.

    Index names combine the application name and the source type name, for example **Nokia MPN Staging Security Logs-Nokia\_MPN\_Security\_Logs\_OOB\_Source\_Type** for the predefined alert.

3.  Define the filter or query for the condition to detect.

    For example, specify a severity or field value. Use the **Lexical Keywords**, **Metrics Threshold Raises**, or **Advanced Log Alert Filter** related lists if a simple filter isn't sufficient. To match the predefined alert, use the filter `level=ERROR`.

4.  Set the trigger thresholds, then set the alert severity, name, and description.

    Trigger thresholds include the number of matches, time period, and consecutive periods. The predefined alert uses 1 match, no time period, 1 consecutive period, and Major severity.

5.  Activate the alert and validate it with a test event.

    Use **Muted Metrics** to temporarily suppress noisy conditions while you tune the alert.


**Parent Topic:**[Configure event and metric connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/configure-event-and-metric-connectors.md)

