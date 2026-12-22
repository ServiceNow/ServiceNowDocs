---
title: Connect a private relay to the Reverse Tunnel gateway
description: Configure and register a private relay to establish an encrypted connection to the Reverse Tunnel gateway.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/integrate-applications/connect-customer-relay.html
release: australia
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [private relay, relay registration, Reverse Tunnel, config.yaml]
breadcrumb: [Configure, Reverse Tunnel, Workflow Data Fabric]
---

# Connect a private relay to the Reverse Tunnel gateway

Configure and register a private relay to establish an encrypted connection to the Reverse Tunnel gateway.

## Before you begin

-   The host machine must be running Linux x86-64 or Windows x86-64.
-   The host machine must have outbound network access to the ServiceNow instance on port 443.
-   After the relay registers, the host machine must also have access to each gateway host on its data port and admin port. For the purpose of each port, see [Reverse Tunnel architecture](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/reverse-tunnel-architecture.md).
-   A service account with the sn\_zc\_tunnel.relay\_user role must exist. The relay configuration needs the user name and password of this account before the relay can connect to the instance.
-   Each data source that you connect through the relay must support TLS connections. The tunnel carries only encrypted connections, and the gateway closes any connection that doesn't begin an encrypted session.

Role required: sn\_zc\_tunnel.relay\_manager

## Procedure

1.  Download the relay artifact Reverse Tunnel Relay from the ServiceNow Store.

2.  Extract the artifact files.

3.  Verify outbound network access from the host machine to your ServiceNow instance on port 443.

    Replace `<instance>` with the name of your ServiceNow instance.

    On Windows, run the following command:

    ```
    Test-NetConnection -ComputerName <instance>.service-now.com -Port 443
    ```

    On Linux, run the following command:

    ```
    nc -zv <instance>.service-now.com 443
    ```

    For examples of the output, see [Verify outbound network access for a private relay](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/verify-relay-outbound-access.md).

4.  To register the relay with your instance, configure and start the relay.

    In the `config.yaml` file in the extracted folder, set the following values:

    -   **glide.instanceUrl**: The full URL of your ServiceNow instance.
    -   **glide.relayUserId** and **glide.relayUserPassword**: The user name and password of the relay service account.
    -   **name** \(optional\): A name for the relay. Each relay name must be unique on the instance. The default is `snc_relay`.
    Then start the relay. On Linux, run `start.sh` with `sudo`. Before you start the relay for the first time, make root the owner of the installation folder. For details, see [Private relay maintenance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/maintain-private-relay.md). On Windows, run `start.bat` from an Administrator command prompt.

    For the full onboarding steps, see [Onboarding to the Private Connectivity Relay \[KB3097669\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3097669) in the Now Support Knowledge Base.

5.  Navigate to **All** &gt; **Private Relay** &gt; **Relays** and verify a relay record was created.

    **Note:** After successful registration, a record ID is stored in the `config.yaml` file. Do not modify or remove this value.

    Gateway records appear in the **Gateways** field of the relay record. If the field is empty, select **Recreate Gateways** on the relay record.

6.  Verify outbound network access from the relay host machine to each gateway host.

    Outbound firewall rules must permit access to each gateway host on its data port and admin port. For the required steps, see [Verify outbound network access for a private relay](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/verify-relay-outbound-access.md).

7.  Register service endpoints on the relay.

    Add a service endpoint for each data source that you want to access through the tunnel. For the steps, see [Manage relay service endpoints through Reverse Tunnel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/manage-relay-services.md). The relay reports the registered service endpoints to the gateway, which routes incoming traffic to the correct relay.

8.  Set up the Zero Copy Connectors connection.

    1.  Navigate to **All** &gt; **Zero Copy Connectors** \(Workflow Data Fabric\).

    2.  Select the connector you want to configure with the relay.

    3.  Enter the credentials for the connector.

        **Note:** The connection URL hostname must exactly match the FQDN registered as a service endpoint. If the backend data source has an IP allowlist restriction, verify the relay is running on the same machine that is on the allowlist.

    4.  Select **Test Connection**.

        If the connection test succeeds, the private tunnel setup is complete.


## What to do next

To verify that the relay is connected, see [Monitor relay connection health](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/monitor-relay-health.md).

To change relay behavior, such as enabling debug logging, see [Configure relay behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/configure-relay-properties.md).

