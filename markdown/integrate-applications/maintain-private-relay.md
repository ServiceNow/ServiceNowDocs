---
title: Private relay maintenance
description: Keep a private relay running and up to date, and remove it when you no longer need it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/maintain-private-relay.html
release: brazil
topic_type: concept
last_updated: "2026-11-26"
reading_time_minutes: 3
keywords: [Reverse Tunnel, private relay, upgrade, decommission]
breadcrumb: [Use, Reverse Tunnel, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Private relay maintenance

Keep a private relay running and up to date, and remove it when you no longer need it.

## Run the relay as a service

On Linux, the relay installs as a systemd service that runs with root privileges. The service runs only if root owns the relay installation files. This requirement prevents an unprivileged account from modifying files that later run with root privileges. The service is enabled, so it starts again after every reboot.

To run the relay as a service on Linux:

1.  To let the service start, make root the owner of the installation folder.

    ```
    sudo chown -R root:root <install-dir>
    ```

2.  To start the relay as a service, run the following command from the installation folder.

    ```
    sudo ./start.sh
    ```


If you skip the ownership change, the service fails to start, and `logs/wrapper.log` shows a `Permission denied` error.

On Windows, the relay runs as a Windows service that starts automatically when the host restarts. To install and start the service, open a Command Prompt as Administrator and run `start.bat` from the relay folder. The first run installs the service and starts it. Later runs only start it.

## Restart the relay

Changes to properties in the Relay Property \[sn\_zc\_tunnel\_relay\_prop\] table are applied during the next configuration polling cycle, so you don't need to restart the relay for them. For details, see [Configure relay behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/configure-relay-properties.md).

You also don't need to restart the relay after you update the service account password in `config.yaml`, because the relay reloads the file automatically.

Restart the relay in the following cases:

-   To restart after all registration attempts fail: the relay closes its gateway connections and stops, and it doesn't restart on its own. Fix the cause first, and then start the relay again. For details, see [Troubleshooting Reverse Tunnel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/reverse-tunnel-troubleshooting.md).
-   To retry a failed certificate renewal right away, instead of waiting for the next daily certificate check.

To start, stop, or restart the relay, run the matching script from the installation folder. On Linux, run the script with `sudo`. On Windows, run it from an Administrator command prompt.

|Action|Linux|Windows|
|------|-----|-------|
|Start the relay|`start.sh`|`start.bat`|
|Stop the relay|`stop.sh`|`stop.bat`|
|Restart the relay|`restart.sh`|`restart.bat`|

## Upgrade the relay

Relay upgrades are manual. To upgrade the relay, download the new version of the Reverse Tunnel Relay from the ServiceNow Store and run it. Keep the existing `config.yaml` file and `security` folder:

-   The `config.yaml` file stores the relay record ID. If you use a new `config.yaml` file, the relay registers again as a new relay.
-   The relay renews its certificate only when the certificate is missing, revoked, or close to expiring, so it keeps using the certificate in the existing `security` folder.

## Decommission a relay

To retire a relay, complete the following tasks:

1.  To keep connections working, move the relay's service endpoints first. Add the same service endpoints to the **Services** list on another relay, and confirm that the other relay's status is Up. Zero Copy Connectors connections that use the retired relay fail unless another relay serves the same service endpoints.
2.  To block the relay's access, revoke the relay certificate and deactivate the relay's service account, or remove the sn\_zc\_tunnel.relay\_user role from that account. Neither happens automatically. Revoking the certificate alone doesn't block the relay, because the relay requests a replacement certificate by using its service account. For details, see [Reverse Tunnel mTLS authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/reverse-tunnel-mtls.md).
3.  To stop the relay and remove its service, run `remove.sh` with `sudo` on Linux, or `remove.bat` from an Administrator command prompt on Windows, from the installation folder. You can't stop a relay from the instance. The script doesn't delete any files.
4.  To remove the relay's private key and configuration from the host, delete the whole relay installation folder. The `security` folder, which holds the private key, stays on the host until you delete it.
5.  To remove the relay from the instance, delete its relay record. Relay records can't be deactivated. Deleting the record also deletes the relay's properties, statistics, and uploaded log files.

