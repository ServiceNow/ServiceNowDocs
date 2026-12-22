---
title: Manage relay service endpoints through Reverse Tunnel
description: Add or update the service endpoints assigned to a private relay to control which data sources are accessible through Reverse Tunnel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/manage-relay-services.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [relay service endpoints, FQDN, Reverse Tunnel, relay management]
breadcrumb: [Use, Reverse Tunnel, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Manage relay service endpoints through Reverse Tunnel

Add or update the service endpoints assigned to a private relay to control which data sources are accessible through Reverse Tunnel.

## Before you begin

The private relay must be deployed, registered, and connected. The registration status in the Relay \[sn\_zc\_tunnel\_relay\] table must be Successful.

Role required: sn\_zc\_tunnel.relay\_manager

## About this task

Service endpoints specify the hostname and port of each data source routed through the relay.

## Procedure

1.  Navigate to **All** &gt; **Private Relay** &gt; **Relays**.

2.  Open the relay record.

3.  In the relay record, select **Unlock Services** to unlock the Services field.

4.  Select the Lookup using list icon \[Omitted image "lookup-using-list-icon.png"\] Alt text: to open the Service Endpoints list.

5.  Select **New**.

6.  Enter a name for the service endpoint and the FQDN and port number of the data source.

    For example: `acme.snowflakecomputing.com:443`.

    When creating a Zero Copy Connectors connection, the connection URL hostname must exactly match the fully qualified domain name \(FQDN\) registered as a service endpoint.

7.  Select **Submit**.


## Result

At its next configuration poll, which runs every 30 seconds by default, the relay picks up the new service endpoint and reports it to the gateway. The gateway then routes incoming traffic from Zero Copy Connectors to the correct relay.

## What to do next

If the backend data source has an IP allowlist restriction, verify that the relay is running on a machine whose IP address is on the allowlist.

