---
title: Troubleshooting Reverse Tunnel
description: Find the cause of common private relay and connection problems and the steps to resolve them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/integrate-applications/reverse-tunnel-troubleshooting.html
release: australia
topic_type: reference
last_updated: "2026-11-26"
reading_time_minutes: 4
keywords: [Reverse Tunnel, troubleshooting, private relay]
breadcrumb: [Reference, Reverse Tunnel, Workflow Data Fabric]
---

# Troubleshooting Reverse Tunnel

Find the cause of common private relay and connection problems and the steps to resolve them.

## Relay registration and connectivity

|Symptom|Cause|Resolution|
|-------|-----|----------|
|No relay record appears in the Relay \[sn\_zc\_tunnel\_relay\] table after the relay starts.|The relay host machine can't reach your instance on port 443.|Ask your network administrator to allow outbound access to the instance on port 443, and then test the connection. For the commands, see [Connect a private relay to the Reverse Tunnel gateway](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/connect-customer-relay.md).|
|No relay record appears in the Relay \[sn\_zc\_tunnel\_relay\] table after the relay starts.|The relay can't authenticate with the instance by using its service account.|Verify that the service account has the sn\_zc\_tunnel.relay\_user role and that the relay is configured with the correct password. If the user name or password is wrong, copy the correct values from the service account on the instance into the **glide.relayUserId** and **glide.relayUserPassword** settings in `config.yaml`. If the role is missing, open the service account's record in the User \[sys\_user\] table on the instance and add the sn\_zc\_tunnel.relay\_user role.|
|The relay stops, and `logs/wrapper.log` shows `Relay registration failed with HTTP status 400` with an `Invalid relay name` message.|A relay with the same name is already registered with the Successful status, for example a relay that uses the default name, `snc_relay`.|In `config.yaml`, set **name** to a value that no other relay on the instance uses. Then start the relay by running `start.sh` or `start.bat`. The relay reads its name only when it registers at startup.|
|The **Gateways** field on the relay record is empty.|The gateways weren't created.|On the relay record, select **Recreate Gateways**.|
|A connection check to a gateway host on the data port or the admin port fails.|An outbound firewall rule is missing or incorrect, or another network issue blocks the connection.|Share the gateway hostname and port with your network administrator. For the checks, see [Verify outbound network access for a private relay](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/verify-relay-outbound-access.md).|
|The relay closes its gateway connections and stops after it tries to register its service endpoints.|The relay used up all the attempts set by **reregistration-max-attempts**. Registration fails when the relay can't reach the gateway on the data port or the admin port. For example, because a firewall rule blocks the connection, or when the gateway rejects the registration.|Test the connection to each gateway host on both ports. For the checks, see [Verify outbound network access for a private relay](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/verify-relay-outbound-access.md). Look for the error in `logs/wrapper.log`. Fix the cause, and then start the relay again. The relay doesn't restart on its own.|
|The relay certificate isn't renewed before it expires.|The relay can't reach the instance on port 443, the service account password or role is wrong, or the instance rejects the renewal request.|Check `logs/wrapper.log` for messages such as `Error during certificate expiration check` or `Certificate re-provisioning failed`. Restore access to the instance on port 443, or correct the service account password or role. Then wait for the next daily certificate check, or restart the relay to retry right away. The existing certificate keeps working until it expires.|

## Relay registration status

A relay record has one of the following registration statuses. There is no Failed status. If registration can't complete, no relay record appears.

|Status|Meaning|
|------|-------|
|Pending|The relay record exists, but registration isn't complete. Registration completes when a relay with the same name registers. Until then, the instance rejects the relay's other requests with an `Unregistered relay` error.|
|Successful|Registration is complete, and the relay works normally. No other relay can use its name. If a second relay tries to register with the same name, it gets an `Invalid relay name` error.|

## Zero Copy Connectors connections

The table lists the causes and resolutions for **Test Connection** failure for a Zero Copy Connectors connection.

|Cause|Resolution|
|-----|----------|
|The connection URL hostname doesn't exactly match the fully qualified domain name \(FQDN\) registered as a service endpoint.|Update the connection URL or the service endpoint so that the hostnames match exactly.|
|No service endpoint is registered on the relay record for the data source.|Add a service endpoint for the data source. For details, see [Manage relay service endpoints through Reverse Tunnel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/manage-relay-services.md).|
|The data source restricts access to an IP allowlist that doesn't include the relay host machine.|Add the IP address of the relay host machine to the data source allowlist.|

## Known errors and workarounds

See [Onboarding to the Private Connectivity Relay \[KB3097669\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3097669) in the Now Support Knowledge Base.

## Collect relay logs

The relay writes its logs to `logs/wrapper.log` in the relay folder, on both Windows and Linux.

To get the logs without access to the relay host, select **Fetch Relay Logs** on the relay record. The relay then uploads its `wrapper.log` file to the Relay Log File \[sn\_zc\_tunnel\_relay\_log\_file\] table on the instance. This action is available in version 1.0.2 and later of the Reverse Tunnel app.

To get more detail about a problem, turn on debug logging by setting the **debug** relay property to true. For details, see [Configure relay behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/configure-relay-properties.md). At the default log level, the logs contain little troubleshooting detail. Debug logging adds connection details but doesn't add request contents or credentials.

