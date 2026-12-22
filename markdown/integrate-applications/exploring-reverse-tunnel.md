---
title: Exploring Reverse Tunnel
description: Reverse Tunnel enables Zero Copy Connectors to reach private or on-premises data sources through encrypted outbound connections without having to open inbound firewall ports.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/integrate-applications/exploring-reverse-tunnel.html
release: australia
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [Reverse Tunnel, private connectivity, Zero Copy Connectors, Workflow Data Fabric]
breadcrumb: [Reverse Tunnel, Workflow Data Fabric]
---

# Exploring Reverse Tunnel

Reverse Tunnel enables Zero Copy Connectors to reach private or on-premises data sources through encrypted outbound connections without having to open inbound firewall ports.

## Reverse Tunnel overview

A private relay deployed in your network connects outbound to a gateway hosted by ServiceNow.

A Gateway Controller creates and manages gateway instances. When a relay registers, the instance assigns gateways to the relay automatically.

\[Omitted image "reverse-tunnel-overview.png"\] Alt text: Diagram showing how a private relay connects outbound through a gateway to route encrypted requests from zero copy connectors to on-premises data sources.

When Zero Copy Connectors request a data source in your network, the gateway routes the encrypted request through the relay without decrypting it. Relays authenticate automatically using certificates that the ServiceNow iPKI service issues and renews.

To set up Reverse Tunnel, complete the following activities in order:

<table id="cf-exploring-parent-workflow-table"><thead><tr><th>

Activity

</th><th>

Description

</th></tr></thead><tbody><tr><td>

App installation

</td><td>

The relay manager installs the Reverse Tunnel app \(`sn_zc_tunnel`\) from the [ServiceNow Store](https://store.servicenow.com/store), which provides the interface to manage relays and service endpoints.

</td></tr><tr><td>

Service account creation

</td><td>

The relay manager creates a service account in User Administration with the sn\_zc\_tunnel.relay\_user role and notes the password for relay configuration. The service account must exist before the relay first connects to the instance, because the relay configuration needs its user name and password.

</td></tr><tr><td>

Relay setup

</td><td>

The relay manager downloads the Reverse Tunnel Relay artifact from the ServiceNow Store, extracts the files, verifies outbound access to the instance on port 443, and configures and starts the relay. For details, see [Connect a private relay to the Reverse Tunnel gateway](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/connect-customer-relay.md).

</td></tr><tr><td>

Relay record configuration

</td><td>

After the relay starts, the relay registers with the instance and a new record is created in the Relay \[sn\_zc\_tunnel\_relay\] table.Gateway records are automatically added to the Gateways field, tied to the instance name. If the **Gateways** field is empty, select **Recreate Gateways** on the relay record.

</td></tr><tr><td>

Network access verification

</td><td>

The relay manager verifies that the relay host machine can reach each gateway host on its data port and admin port. For details, see [Verify outbound network access for a private relay](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/verify-relay-outbound-access.md).

</td></tr><tr><td>

Service endpoint registration

</td><td>

The relay manager adds a service endpoint to the relay record for each data source to be accessed through the tunnel. For details, see [Manage relay service endpoints through Reverse Tunnel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/manage-relay-services.md).

</td></tr><tr><td>

Zero Copy Connectors connection setup

</td><td>

The relay manager configures the connector in Zero Copy Connectors with the required credentials and tests the connection. For details, see [Connect a private relay to the Reverse Tunnel gateway](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/connect-customer-relay.md).

</td></tr></tbody>
</table>## Reverse Tunnel users

|User|Description|
|----|-----------|
|Relay manager|Registers and manages private relays and monitors relay connection and registration health. Requires the sn\_zc\_tunnel.relay\_manager role.|
|Relay user|A service account that the private relay uses to authenticate with the instance and fetch its configuration.|

## Reverse Tunnel benefits

-   Connect to private cloud or on-premises data sources without opening inbound firewall ports.
-   Establish encrypted connections between your network and Workflow Data Fabric without exposing data source credentials or IP addresses.For details, see [Reverse Tunnel security and data privacy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/reverse-tunnel-security.md).
-   Manage and monitor private relay registrations and connection health from your ServiceNow instance.

## Reverse Tunnel and MID Server

A private relay and a MID Server both run in your network and connect outbound to ServiceNow, so neither requires inbound firewall ports. They serve different purposes. You can run a private relay and a MID Server side by side on the same host.

|Use|When|
|---|----|
|Reverse Tunnel|A zero copy connector connection must reach a private cloud or on-premises data source and you can't open inbound firewall ports.|
|MID Server|The instance must reach resources in your network for Discovery, Orchestration, integrations, or similar tasks.|

For a full comparison, see [Reverse Tunnel and MID Server comparison](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/reverse-tunnel-mid-server-comparison.md).

## Related resources

To learn more about configuring and using Reverse Tunnel, see:

-   [Reverse Tunnel architecture](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/reverse-tunnel-architecture.md)
-   [Configuring Reverse Tunnel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/configuring-reverse-tunnel.md)
-   [Monitoring and managing private relays](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/using-reverse-tunnel.md)
-   [Reverse Tunnel security and data privacy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/reverse-tunnel-security.md)
-   [Troubleshooting Reverse Tunnel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/reverse-tunnel-troubleshooting.md)

