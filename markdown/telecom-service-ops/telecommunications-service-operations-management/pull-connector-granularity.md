---
title: Pull connector granularity
description: Granularity sets how a pull connector divides each polling window into sub-intervals when it collects metrics from the source system API.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/telecom-service-ops/telecommunications-service-operations-management/pull-connector-granularity.html
release: australia
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Performance management: Metric collection, Telecom Assurance, Explore, Telecommunications Service Operations Management]
---

# Pull connector granularity

Granularity sets how a pull connector divides each polling window into sub-intervals when it collects metrics from the source system API.

Pull connectors for Cisco Meraki and Fortinet use two related timing settings:

-   **Polling interval**

    How often the connector calls the source system API. The default polling interval is 15 minutes.

-   **Granularity**

    How the connector divides each polling window into sub-intervals for collection. With a granularity of 5 minutes, the connector collects the polling window in 5-minute sub-intervals.


For example, with a 15-minute polling interval and 5-minute granularity, each polling cycle collects three 5-minute sub-intervals.

In each polling cycle, the connector sends one request to the organization API. For each granularity sub-interval in the polling window, the connector then sends a separate request to the metrics API. In the example above, each polling cycle sends one organization API request and three metrics API requests.

Each connector type and API endpoint has minimum and maximum values for the granularity and metrics collection schedule fields. Some limits are checked when you save the connector instance, and the system reverts any value outside the supported range. Other limits are applied when the connector collects metrics. For the specific constraints per connector and API type, see [Pull connector granularity constraints](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-service-ops/telecommunications-service-operations-management/pull-connector-granularity-constraints.md).

**Related topics**  


[Configure a metric pull connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-service-ops/telecommunications-service-operations-management/configure-an-event-pull-connector.md)

[Configure elastic event pull connectors for MPN](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-service-ops/telecommunications-service-operations-management/configure-mpn-connectors-for-events-and-metrics.md)

