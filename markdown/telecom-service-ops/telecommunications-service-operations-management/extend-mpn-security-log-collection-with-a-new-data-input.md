---
title: Extend MPN security log collection with a data input
description: Add an Elasticsearch data input to collect security logs from another Mobile Private Network \(MPN\) environment and route them into the existing MPN pipeline.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-service-ops/telecommunications-service-operations-management/extend-mpn-security-log-collection-with-a-new-data-input.html
release: brazil
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [MPN, security log, Elastic data input, Health Log Analytics, log anomaly alert]
breadcrumb: [Configure event and metric connectors, Configure Telecom Assurance, Configure, Telecommunications Service Operations Management]
---

# Extend MPN security log collection with a data input

Add an Elasticsearch data input to collect security logs from another Mobile Private Network \(MPN\) environment and route them into the existing MPN pipeline.

## Before you begin

Roles required:

-   tsom\_assurance\_admin
-   Assigned role for MID Server

## About this task

Use this task when you need to collect security logs from an MPN environment or feed that isn't covered by the predefined data input described in [Configure security log collection for MPN](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/configure-security-log-collection-for-mpn.md). For example, you might need to collect logs from another MPN environment or feed that emits the same type of security-event payloads. Instead of building a new pipeline from scratch, you can create an Elasticsearch data input and route its samples into the existing, already-published MPN source type.

## Procedure

1.  Navigate to **All** &gt; **Health Log Analytics** &gt; **Data Input** &gt; **Data Inputs** and create an Elasticsearch data input.

2.  On the **Transport** tab, set **Server URL** to the new source's endpoint, and choose an **Authentication method** with the matching credential record.

    Configure any additional transport tuning fields as needed, such as maximum connections per route, maximum scroll slices, and MID Server certificate policy check.

3.  On the **Query Settings** and **Advanced** tabs, set the index pattern, **Timestamp field**, polling interval, and the MID Server the data input runs on.

4.  Save the data input, select **Test Connection** to confirm connectivity, then select **Publish**.

5.  From the data input record, use the **Go to Mapping** related link to open its mapper record.

    You can also navigate directly to **All** &gt; **Health Log Analytics** &gt; **Mapping** &gt; **Data Input Mapping** and select the mapper record for this data input.

6.  Choose a mapping approach based on whether the new log stream matches the existing MPN security log shape \(NDAC, COVE, AWS CloudWatch, or Management-Plane\).

    -   **Reuse the existing pipeline**

        Select the predefined MPN mapping script template from the **JS functions templates** list to route samples into the already-published MPN source type, then save and publish. Use this option when the new log stream is a variant of the same security-event shape already handled by that source type.

    -   **Generate a new pipeline**

        Leave **JS functions templates** unselected and turn off **Enable auto map from log field**. On **Publish**, samples are classified automatically and a new source type is generated for this data input. Review the result under **Health Log Analytics** &gt; **Source Types** and **Source Type Structures**. If the new log format is similar enough, you can apply the predefined MPN multi-source parser template to the generated source type structure. This approach avoids writing a new parser.

    Either way, use **Test** to preview mapping results against the raw input samples before you publish.


## Result

The new data input streams security log data into the MPN pipeline alongside the out-of-box source, producing the same structured fields described in [MPN security log fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/nokia-mpn-security-log-fields.md).

**Parent Topic:**[Configure event and metric connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/configure-event-and-metric-connectors.md)

**Related topics**  


[Configure security log collection for MPN](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/configure-security-log-collection-for-mpn.md)

[MPN security log fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/nokia-mpn-security-log-fields.md)

[Configure an anomaly alert for an MPN data input](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/configure-anomaly-alert-for-new-mpn-data-input.md)

