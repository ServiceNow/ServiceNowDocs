---
title: Configuration file options
description: Options available in the acc.yml configuration file.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/agent-client-collector/acc-yml-options.html
release: brazil
product: Agent Client Collector
classification: agent-client-collector
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [ACC-F reference, Agent Client Collector reference, Agent Client Collector, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configuration file options

Options available in the `acc.yml` configuration file.

<table id="table_w45_t4x_dxb"><thead><tr><th>

Option

</th><th>

Type

</th><th>

Default

</th><th>

Description

</th><th>

Example

</th></tr></thead><tbody><tr><td>

name

</td><td>

String

</td><td>

Agent\_&lt;value of the **hostname** command&gt;

</td><td>

Agent ID registered on the SN instance can be specified by the user. The result of the 'hostname' command is used as the default.Modifying this value on an already registered agent changes the Agent ID.

</td><td>

`name: <name of agent>`

</td></tr><tr><td>

backend-url

</td><td>

List

</td><td>

`wss://127.0.0.1:8800/ws/events`

</td><td>

List of MID Webserver endpoint URLs to communicate with. If communication cannot be configured with the first URL, the system moves to the ensuing URLs until it establishes a connection. Works when `enable-auto-mid-selection=true`

</td><td>

`backend-url: <mid server ip>:<websocket port>`

</td></tr><tr><td>

api-key

</td><td>

String

</td><td>

&lt;None&gt;

</td><td>

API key used by the MID Server to authenticate incoming agent connections. Value is encrypted on initial agent startup.

</td><td>

`api-key: <mid web server api key>`

</td></tr><tr><td>

user

</td><td>

String

</td><td>

admin

</td><td>

Username used for basic authentication.If this parameter is empty, the agent does not start.

</td><td>

`user: "agent-01"`

</td></tr><tr><td>

password

</td><td>

String

</td><td>

admin

</td><td>

Password used for basic authentication. Value is encrypted on initial agent startup.If this parameter is empty, the agent does not start.

</td><td>

`password: <secure-password>`

</td></tr><tr><td>

log-level

</td><td>

String

</td><td>

Info

</td><td>

Amount of logging to appear in the acc.log file. Values:-   Panic
-   Fatal
-   Error
-   Warn
-   Info
-   Debug

</td><td>

`log-level: debug`

</td></tr><tr><td>

allow-list

</td><td>

String

</td><td>

-   Windows: `C:\ProgramData\ServiceNow\agent-client-collector\config\check-allow-list.json`
-   Linux: `/etc/servicenow/agent-client-collector/check-allow-list.json`
-   macOS: `/Library/Application Support/servicenow/agent-client-collector/check-allow-list.json`

</td><td>

Path to the JSON file that contains the list of check commands the agent can execute. Comment out this parameter to disable the allow-list.This parameter is enabled only when it points to a valid file.

**Note:**

-   In a Windows environment, the shell-evaluation checks for `$(...)` and `${...}` aren't used because backslash is a path separator.
-   Paths inside `args` regex entries may use backslashes on Windows and forward slashes on Linux and macOS.

</td><td>

`allow-list: /etc/agent/check-allow-list.json`

</td></tr><tr><td>

appl\_classification\_behavior

</td><td>

List

</td><td>

simple

</td><td>

Indicates whether to enable shell CI creation on the agent.Possible values are:

-   simple: Indicates that shell CI creation is enabled.
-   off: Indicates that no shell CIs are created for the application.
-   full: Indicates that complete Discovery of the application CIs is performed using patterns.

</td><td>

`appl_classification_behavior: off`

</td></tr></tbody>
</table><table id="table_hcj_gtx_dxb">
</table>|Property|Default|Description|
|--------|-------|-----------|
|fetch-certificates-from-mid|True|Status of whether the public certificates are retrieved from the MID Server for plugin asset validation.|

<table id="table_mw3_cy3_vfc"><thead><tr><th>

Option

</th><th>

Type

</th><th>

Default

</th><th>

Description

</th><th>

Example

</th></tr></thead><tbody><tr><td>

pac-file

</td><td>

String\(Required\)

</td><td>

"" \(empty\)

</td><td>

Specifies the location of the PAC file to use for proxy configuration. Can be either:-   A local file path \(such as: `file:///etc/proxy/proxy.pac`\)
-   A remote URL \(such as: `https://proxy.company.com/proxy.pac`\)

</td><td>

`pac-file: "https://proxy.company.com/proxy.pac"`

</td></tr><tr><td>

pac-cache-ttl

</td><td>

Duration\(Optional\)

</td><td>

30m \(30 minutes\)

</td><td>

Determines how long proxy rules from the PAC file are cached in memory.Setting this to 0 disables caching.

</td><td>

`pac-cache-ttl: "1h" # Cache for 1 hour`

</td></tr><tr><td>

pac-refresh-interval

</td><td>

Duration\(Optional\)

</td><td>

30m \(30 minutes\)

</td><td>

Specifies how often the agent is to check for updates to the PAC file.Useful when the PAC file is hosted remotely and may be updated periodically.

</td><td>

`pac-refresh-interval: "15m" # Check for updates every 15 minutes`

</td></tr><tr><td>

pac-dial-timeout

</td><td>

Duration\(Optional\)

</td><td>

30s \(30 seconds\)

</td><td>

Indicates the amount of time to wait when establishing a connection through a proxy server before timing out.

</td><td>

`pac-dial-timeout: "10s" # 10 second timeout`

</td></tr><tr><td>

pac-reset-on-connect-failure

</td><td>

Boolean\(Optional\)

</td><td>

true

</td><td>

When set to true, the agent clears the PAC cache and attempts to refresh the PAC file if a proxy connection proxy fails. This helps recover from proxy configuration changes or temporary proxy issues.

</td><td>

`pac-reset-on-connect-failure: true`

</td></tr></tbody>
</table>**Parent Topic:**[Agent Client Collector Framework reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/agent-client-collector-reference.md)

