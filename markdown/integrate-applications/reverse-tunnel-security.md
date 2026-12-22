---
title: Reverse Tunnel security and data privacy
description: The private relay uses end-to-end encryption and mutual TLS to protect connections and data between your network and Workflow Data Fabric. You control access by registering only the service endpoints your connectors need.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/reverse-tunnel-security.html
release: brazil
topic_type: concept
last_updated: "2026-11-26"
reading_time_minutes: 4
keywords: [Reverse Tunnel, security, data privacy, private relay]
breadcrumb: [Explore, Reverse Tunnel, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Reverse Tunnel security and data privacy

The private relay uses end-to-end encryption and mutual TLS to protect connections and data between your network and Workflow Data Fabric. You control access by registering only the service endpoints your connectors need.

## Connections and encryption

The private relay opens only outbound connections, so you don't need to open inbound firewall ports to your network. Before any data is exchanged, the gateway and the relay authenticate each other with mutual TLS \(mTLS\). For details, see [Reverse Tunnel mTLS authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/reverse-tunnel-mtls.md).

The gateway routes encrypted traffic between Workflow Data Fabric and the relay without decrypting it.

The traffic is encrypted from end to end. The connector encrypts its traffic before the traffic leaves ServiceNow, and the traffic stays encrypted until it reaches your data source. The gateway and the relay pass the traffic along as is, so neither can read it.

To route a request, the gateway reads only its destination, which is the hostname and port of the data source. The gateway can't access credentials, queries, or results.

## Access to data sources

The relay forwards requests only to the data sources registered as service endpoints on the relay record and rejects requests for any other destination. The relay performs this check, not the gateway. The gateway verifies only that the relay is genuine, by using the relay certificate. Register only the service endpoints that your Zero Copy Connectors connections need. For details, see [Manage relay service endpoints through Reverse Tunnel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/manage-relay-services.md).

If a data source restricts access to an IP allowlist, add the IP address of the relay host machine to that allowlist.

## Data source credentials

You enter the credentials for each data source in the Zero Copy Connectors connection, not on the relay.

The connector uses the credentials inside ServiceNow and sends them to the data source inside the encrypted session. The gateway and the relay pass that session along but can't open it, and they don't store or log the credentials.

The gateway sees only the hostname and port of the data source, not its IP address. The relay resolves the IP address inside your network, so ServiceNow never needs it.

**Note:** Data source hostnames are visible in the service endpoint records and in the relay logs.

## Relay service account

The relay authenticates with your instance by using a service account with the sn\_zc\_tunnel.relay\_user role.

-   Assign only the sn\_zc\_tunnel.relay\_user role to the service account. This role includes everything the relay needs to communicate with the instance, so extra roles only add risk.
-   Protect the password. The relay stores it as plain text in the **glide.relayUserPassword** setting of the `config.yaml` file, so restrict access to the relay installation folder to the account that runs the relay. The relay doesn't write the password to its logs.

The tunnel runs on the relay certificate, not on the service account password, so changing the password doesn't drop the tunnel connection. The relay uses the password only for its calls to the instance, such as configuration polling and certificate renewal.

To rotate the service account password:

1.  To stop the old password from working, change the password on the service account in the instance.
2.  To restore the relay's access to the instance, update **glide.relayUserPassword** in `config.yaml` right away. The relay reloads the file automatically, so you don't need to restart it.

Between the two steps, the relay's calls to the instance fail and are retried on the next cycle, so keep the gap short.

## Relay host machine

The relay stores its certificate locally and keeps its record ID in the `config.yaml` file.

The relay host stores the following sensitive items:

-   The service account user name and password, in the **glide.relayUserId** and **glide.relayUserPassword** settings of `config.yaml`.
-   The relay private key and certificate, in the `security` folder next to `config.yaml`.

Restrict access to the relay installation folder to the account that runs the relay. On Linux, the relay runs as a systemd service with root privileges, and it runs only if root owns its installation files. This requirement prevents an unprivileged account from modifying files that later run with root privileges. For the setup steps, see [Private relay maintenance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/maintain-private-relay.md).

## Data handling and logging

The gateway and the relay don't store or cache your data. They pass it along without keeping a copy.

Both keep logs about connections, not about the data inside them:

-   Gateway logs include the destination hostname, the relay and customer IDs, and timing.
-   Relay logs include the gateway hostnames, the data source hostnames, and connection events. With debug logging turned on, relay logs add more connection detail, such as when each connection opens and closes.

Neither the gateway nor the relay logs passwords, queries, or results, at all log levels. Hostnames appear in the relay logs at every log level.

