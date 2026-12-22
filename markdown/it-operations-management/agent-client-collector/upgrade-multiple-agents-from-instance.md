---
title: Upgrade multiple agents in an instance
description: When performing selective upgrade of an agent in an instance, you can select multiple instances to upgrade at once.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/agent-client-collector/upgrade-multiple-agents-from-instance.html
release: brazil
product: Agent Client Collector
classification: agent-client-collector
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Agent Client Collector upgrade overview, ACC deployment - servers, Configuring Agent Client Collector, Agent Client Collector, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Upgrade multiple agents in an instance

When performing selective upgrade of an agent in an instance, you can select multiple instances to upgrade at once.

## Before you begin

Selective upgrade is available for the agents version 2.7.0 and above.

Supported Operating Systems: Windows, Linux and macOS.

Agent Client Collector installs need to access the installation URL. For details, contact customer support. MID connected agents can download the installer from the MID Server \(`https://<MID-WEBSERVER-URI:PORT>/static/acc_installers`\).

Ensure that data files are up to date by restarting the MID Server and collecting host data. For details on collecting host data, see [Run host data collection on demand](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/acc-run-discovery.md).

Select the version to which you want to upgrade your agent.

1.  Navigate to **All** &gt; **System Properties** &gt; **All Properties**.
2.  Select **New**.
3.  Assign the following values:
    -   Name = **sn\_agent.agent\_upgrade\_version**
    -   Type = **string**
    -   Value = The version number to be upgraded to, in the format &lt;major\_version.minor\_version.patch\_version&gt;. For example: **4.3.2**
4.  Select **Submit**.

If you do not select a version, the agent automatically upgrades to the current Agent Client Collector Framework scoped app version.

**Note:**

Ensure that you have sudo permissions and that the following configurations are set:

<table id="table_pld_k4m_klc"><thead><tr><th>

OS

</th><th>

Commands

</th><th>

Agent version

</th></tr></thead><tbody><tr><td>

CentOS,Red Hat

</td><td>

-   `/usr/bin/systemctl start acc`
-   `/usr/bin/systemctl stop acc`
-   `<systemctl location> daemon-reload` \(default location is `/usr/bin`\)
-   `/usr/bin/rpm/systemd-run -Uv <cache dir location>/upgrade/agent-client-collector-upgrade.rpm`

 Default cache directory location: `/var/cache/servicenow/agent-client-collector`

 -   `unzip -o`: Unzips the signature file to validate the installation.
-   `openssl dgst -sha256 -verify`: Verifies use of a signature from a servicenow installation file.

 **Note:** If you installed the Linux agent using the `--relocate` flag \(for example,

```
rpm -i --relocate /var/cache=/opt/cache
      agent-client-collector-<version_number>-x86_64.rpm
```

\), you must have permission to execute the following commands:

-   `sudo /usr/bin/rpm -q --queryformat '[%{PREFIXES}\\n]' agent-client-collector`
-   `sudo /usr/bin/rpm -q --queryformat '[%{INSTPREFIXES}\\n]' agent-client-collector`

These commands are used by the upgrade script to detect the original relocations and generate the correct upgrade command. Upgrading without the relocation commands might cause installation to fail.

</td><td>

2.7

</td></tr><tr><td>

Debian, Ubuntu

</td><td>

-   `/usr/bin/systemctl start acc`
-   `/usr/bin/systemctl stop acc`
-   `<systemctl location> daemon-reload` \(default location is `/usr/bin`\)
-   `/usr/bin/dpkg/systemd-run --install --refuse-downgrade --skip-same-version <cache dir location>/upgrade/agent-client-collector-upgrade.deb`

 Default cache directory location: `/var/cache/servicenow/agent-client-collector`

 -   `unzip -o: Unzips the signature file to validate the installation`
-   `gpg -import && gpg --verify: Verifies use of a signature from a servicenow installation file.`

</td><td>

2.7

</td></tr></tbody>
</table><table id="table_xtb_r4m_klc"><thead><tr><th>

OS

</th><th>

OS version

</th><th>

Commands

</th><th>

Agent version

</th></tr></thead><tbody><tr><td>

macOS

</td><td>

 

</td><td>

-   `/bin/launchctl load -w /Library/LaunchDaemons/com.sn.acc.plist`
-   `launchctl unload -w /Library/LaunchDaemons/com.sn.acc.plist`
-   `installer -target / -pkg /Library/Application\ Support/servicenow/agent-client-collector/cache/upgrade/agent-client-collector-upgrade.pkg`

</td><td>

2.7

</td></tr></tbody>
</table>Role required: agent\_client\_collector\_admin

## About this task

You can select up to 50 agents at a time for upgrade. To upgrade large numbers of agents, incorporate the Agent Client Collector into your software deployment tools.

When working with MID-less agents, ensure that the agents can communicate with the ServiceNow Content Delivery Network \(CDN\). For details, see [Configure a download proxy for Agent Client Collector upgrades](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/configure-agent-upgrade-proxy.md).

Selective upgrade doesn't support Agent Client Collector to MID Server communication via mTLS.

## Procedure

1.  Navigate to **All** &gt; **Agent Client Collector** &gt; **Agents**.

2.  Select the check box next to the agents that you want to upgrade.

    You can select up to 20 agents.

3.  In the **Actions on selected rows...** box, select **Upgrade agent**.

4.  In the confirmation dialog box, select **Upgrade**.


**Parent Topic:**[Agent Client Collector upgrade overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/acc-agent-upgrade-overview.md)

**Related topics**  


[Upgrade an agent in an instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/upgrade-agent-from-instance.md)

