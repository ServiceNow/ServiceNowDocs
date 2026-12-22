---
title: Monitor relay connection health
description: View the heartbeat status of a private relay to verify connectivity.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/monitor-relay-health.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [relay health, tunnel status, relay monitoring, Reverse Tunnel]
breadcrumb: [Use, Reverse Tunnel, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Monitor relay connection health

View the heartbeat status of a private relay to verify connectivity.

## Before you begin

The private relay must be deployed and registered. The registration status in the Relay \[sn\_zc\_tunnel\_relay\] table must be successful.

Role required: sn\_zc\_tunnel.relay\_manager

## Procedure

1.  Navigate to **All** &gt; **Private Relay** &gt; **Relays**.

2.  Open the relay record to monitor.

3.  Review the health monitoring table on the relay record.

    |Field|Description|
    |-----|-----------|
    |Status|Whether the relay is Up or Down. The relay is Up if its last heartbeat arrived within three times the configuration poll interval, which is 90 seconds by default. A scheduled job refreshes the status every 30 seconds.|
    |Last Seen|Date and time of the last successful heartbeat from the relay, shown with relative age. Updated in real time.|


## What to do next

If the relay isn't connected, see [Troubleshooting Reverse Tunnel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/reverse-tunnel-troubleshooting.md).

