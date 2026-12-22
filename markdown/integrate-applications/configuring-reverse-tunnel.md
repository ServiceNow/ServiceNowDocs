---
title: Configuring Reverse Tunnel
description: Configure Reverse Tunnel to establish secure, private connectivity between your private cloud data sources and Workflow Data Fabric.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/integrate-applications/configuring-reverse-tunnel.html
release: australia
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [Reverse Tunnel configuration, private relay setup]
breadcrumb: [Reverse Tunnel, Workflow Data Fabric]
---

# Configuring Reverse Tunnel

Configure Reverse Tunnel to establish secure, private connectivity between your private cloud data sources and Workflow Data Fabric.

## Configuration overview

Private relays authenticate with the gateway automatically by using certificates. ServiceNow issues and renews the certificates, so you don't need to configure or manage them.

Before you start, ask your network administrator to allow outbound access from the relay host machine to the hosts and ports described in [Reverse Tunnel architecture](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/reverse-tunnel-architecture.md).

1.  [Connect a private relay to the Reverse Tunnel gateway](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/connect-customer-relay.md) — Configure and register a private relay to establish an encrypted connection to the Reverse Tunnel gateway.
2.  [Verify outbound network access for a private relay](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/verify-relay-outbound-access.md) — Verify that the relay host machine can reach each gateway host on its data port and admin port.
3.  [Configure relay behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/configure-relay-properties.md) — Set relay behavior using the `Relay Property [sn_zc_tunnel_relay_prop]` table or the `config.yaml` file.

## Setup checklist

Setting up Reverse Tunnel involves tasks in two places: your ServiceNow instance and your network. Use this checklist to track the tasks in each place.

In the ServiceNow instance \(relay manager\):

-   Install the `sn_zc_tunnel` app.
-   Create the relay service account with the sn\_zc\_tunnel.relay\_user role.
-   Confirm that the relay record appears under **All** &gt; **Private Relay** &gt; **Relays**.
-   Confirm that gateway records appear in the **Gateways** field.
-   Add a service endpoint for each data source \(FQDN and port\).
-   Create the Zero Copy Connectors connection and test it.

In your network \(relay host and network administrator\):

-   Verify outbound access to the instance on port 443.
-   Download, extract, configure, and start the Reverse Tunnel Relay.
-   Verify outbound access to each gateway host on ports 4281 \(data\) and 4290 \(admin\) after the relay registers.

