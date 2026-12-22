---
title: Allow lists for checks
description: An allow list limits which commands Agent Client Collector can run for checks. Each entry sets rules for an executable's arguments and environment variables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/agent-client-collector/check-allowlists.html
release: australia
product: Agent Client Collector
classification: agent-client-collector
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 3
breadcrumb: [ACC deployment - servers, Configuring Agent Client Collector, Agent Client Collector, IT Operations Management]
---

# Allow lists for checks

An allow list limits which commands Agent Client Collector can run for checks. Each entry sets rules for an executable's arguments and environment variables.

An allow list is a security control that limits the commands Agent Client Collector can run on a host. Instead of running any command a check requests, Agent Client Collector runs a check only when the check's command matches an entry in an allow list. Any command that does not match an entry is not run.

Each allow list entry names an executable and sets rules for its arguments, environment variables, and execution mode.

## Where allow list entries are defined

Allow list entries come from one of the following sources, depending on what the check is:

-   Check definitions without assets: The allow list file on the host applies. Default locations are listed in the Default allow list file locations section.

-   Plugin-specified allow lists: Entries tied to a specific plugin asset that ships with a scoped application. Most assets ship their own allow list.

-   Generated allow lists: Created by one of the following generators.

    -   Allow list generator: Draws contents from the records in the Check Definitions \(`sn_agent_check_definition`\) table.
    -   Patterns on Agent allow list generator: Applies only to patterns.

**Note:** The allow list file on the host applies only to check definitions without assets. Assets ship their own allow list, so the host file does not control them.

You can manage the allow list file at scale with a software deployment tool, such as Ansible or SCCM.

## Default allow list file locations

The default allow list file location depends on the host's operating system.

|Operating system|File path|
|----------------|---------|
|Windows|`C:\ProgramData\ServiceNow\agent-client-collector\config\check-allow-list.json`|
|macOS|`/Library/Application Support/servicenow/agent-client-collector/check-allow-list.json`|
|Linux \(deb and rpm\)|`/etc/servicenow/agent-client-collector/check-allow-list.json`|

Beginning in Agent Client Collector version 7.1.1, the system checks both the default allow list file location and allow lists on any of the assets.

## Allow list entry keys

Each allow list entry contains the keys described in the following table.

|Key|Type|Default value|Description|
|---|----|-------------|-----------|
|`exec`|String|N/A|Required. The executable name that must match the check command exactly. The match is a full equality check against the parsed exec token, so `cat` does not match `catch`. An entry with an empty `exec` value fails validation.|
|args|String|N/A|The permitted argument patterns \(exact strings or regular expressions\).|
|sha512|String|N/A|Optional fingerprint of the executable file.|
|`enable_env`|Boolean|false|Optional. A value of `false` strips the check's own `EnvVars` from the execution environment. A value of `true` allows check-provided environment variables to pass through.|
|`skip_arguments`|Boolean|false|Optional. A value of `true` stops the instance-supplied arguments from being matched against `args`. The arguments undergo only a sanitize check, which blocks injected or chained commands. Pattern-type checks skip the sanitize check.|
|`use_regex`|Boolean|false|Optional. A value of `true` treats each entry in `args` as an anchored regular expression \(`^pattern$`\). Every command argument must match at least one pattern. Regex mode skips the sanitize check because disallowed characters are considered valid regex operators.|
|`allow_shell`|Boolean|false|Optional. A value of `false` allows the command to run only in direct exec mode. Shell-mode execution, such as `sh -c`, is denied even when all other rules match. A value of `true` permits shell execution.|

For the allow list configuration file options, see [Configuration file options](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-yml-options.md).

For details on generating an allow list for patterns, see [Generate a Pattern allow list](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/generate-patterns-allow-list.md).

For allow list troubleshooting and error codes, see [Allow list troubleshooting](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/allow-list-troubleshooting.md).

**Parent Topic:**[Deploying Agent Client Collector on servers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-server-deployment.md)

