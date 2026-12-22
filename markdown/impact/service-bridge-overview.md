---
title: Secure data transfer
description: Data transfer between the Impact Delivery Instance and Impact Store Application is facilitated via a ServiceNow secure data synchronization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/impact/service-bridge-overview.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Data synchronization reference, Impact reference, Impact]
---

# Secure data transfer

Data transfer between the Impact Delivery Instance and Impact Store Application is facilitated via a ServiceNow secure data synchronization.

ServiceNow Impact uses a core technology that enables secure integration and real-time data synchronization, maintaining consistency across both instances. The framework primarily handles outbound and inbound payloads using the sendPayload\(\) method for data transmission. sendPayload is a function that enables JSON data transfer to the transport queue. It is used internally and configured by the ServiceNow team to package and send data between the Impact Delivery Instance \(IDI\) and Impact Store Application. Tables are mapped between the two instances, and custom logic is applied for specific data synchronization needs.

For information on configuring the data transfer between the Impact Store Application and the Impact Delivery Instance see [Configuring Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configuring-impact-platform.md).

For more information on Impact table mapping, see [Table and field level mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/table-field-level-mapping.md) and [Dependent applications installed with the Impact Store App](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/data-sync-idi-store.md).

**Parent Topic:**[Data synchronization reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/data-synchronization-reference.md)

