---
title: Reverse Tunnel architecture
description: A private relay opens outbound connections to your instance and to the gateway. Knowing the ports and their purposes helps you configure firewall rules.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/integrate-applications/reverse-tunnel-architecture.html
release: australia
topic_type: concept
last_updated: "2026-09-29"
reading_time_minutes: 4
keywords: [Reverse Tunnel, architecture, private relay, gateway, ports]
breadcrumb: [Explore, Reverse Tunnel, Workflow Data Fabric]
---

# Reverse Tunnel architecture

A private relay opens outbound connections to your instance and to the gateway. Knowing the ports and their purposes helps you configure firewall rules.

Reverse Tunnel requires outbound access on port 443 and on two gateway ports, a data port and an admin port. Use this information to explain the purpose of each host and port when you request firewall changes.

To understand gateway, private relay, and Gateway Controller, see [Reverse Tunnel overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/exploring-reverse-tunnel.md).

## How it works

The figure shows the connections between your network and the ServiceNow network. Arrows show which component opens each connection.

The private relay opens every connection that crosses the internet. The requests from the gateway travel back to the relay over the data port connection that the relay opened.

\[Omitted image "reverse-tunnel-architecture-diagram.png"\] Alt text: Diagram showing the relay connecting outbound to the instance on port 443 and to the gateway on the admin and data ports.

Reverse Tunnel components communicate in the following sequence:

1.  The private relay connects to your ServiceNow instance on port 443 to register, request its certificate, and retrieve its relay and tunnel configuration.
2.  When the relay registers, the instance assigns gateway records to the relay record. If the gateways don't exist yet, the Gateway Controller creates them first.
3.  The relay opens outbound connections to each gateway host on the admin port and the data port, and uses its certificate to authenticate with the gateway.
4.  After its connection to the gateway is authenticated, the relay reports the service endpoints registered on its relay record to the gateway. The gateway then routes requests to the correct relay. The relay gets its service endpoint list from the instance through configuration polling. When a service endpoint changes, the relay picks up the new list at its next configuration poll and reports it to the gateway again.
5.  When a zero copy connector sends a request for a data source in your network, the gateway routes the request through the data port connection to the relay.
6.  The relay forwards the request to the data source registered as a service endpoint on the relay record.

For details about how the gateway authenticates the relay, see [Reverse Tunnel mTLS authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/reverse-tunnel-mtls.md).

## Hosts and ports the relay connects to

The relay host machine requires outbound access to the hosts and ports in the following table. For gateway hosts, the **Data Port** and **Admin Port** fields in each gateway record are the source for the port numbers. The table lists the values currently in use.

|Host|Port|Purpose|
|----|----|-------|
|ServiceNow instance|443|Relay registration, certificate signing requests, retrieval of relay and tunnel configuration, and periodic checks for configuration updates|
|Each gateway host|4281 \(**Data Port** field\)|Requests from the instance to data sources in your environment|
|Each gateway host|4290 \(**Admin Port** field\)|Tunnel-related activities, such as health checks|

To find the gateway hostnames for your relay, see [Verify outbound network access for a private relay](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/verify-relay-outbound-access.md).

## Considerations

-   Gateway hostnames aren't available until the relay registers with the instance. Your network administrator must open port 443 to the instance first. After the gateways appear on the relay record, open the data port and admin port to each gateway host.
-   The relay connects to multiple gateway hosts for redundancy and reliability. ServiceNow determines the number of gateway hosts, and the number can change. Each gateway host requires access on both the data port and the admin port.
-   How you configure outbound firewall rules depends on your network environment and is managed by your network administrator.

## Multiple relays

You can run more than one relay for the same data sources. Relays that back each other up should register the same service endpoints. When a request for a data source arrives, the gateway does the following:

-   Finds the relays that registered the requested hostname.
-   Skips any relay that doesn't have an open tunnel to that gateway.
-   Alternates among the remaining relays in round-robin order.

A second relay protects against the failure of one relay or its host. If a relay fails, new connections move to the other relay automatically. Connections that are open through the failed relay are dropped, and clients must reconnect. Two relays don't cover everything that a full high-availability setup covers.

Each relay supports a maximum number of concurrent streams, set by the `max-streams` property. When a relay reaches that limit, new streams are rejected and traffic is distributed to another relay. For more information, see [Relay properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/relay-properties-reference.md).

**Related topics**  


[Verify outbound network access for a private relay](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/verify-relay-outbound-access.md)

[Connect a private relay to the Reverse Tunnel gateway](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/connect-customer-relay.md)

