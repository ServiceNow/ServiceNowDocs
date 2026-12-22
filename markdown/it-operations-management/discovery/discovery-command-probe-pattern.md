---
title: Discovery commands for probes and patterns
description: Discovery commands are used for both probe and pattern-based discovery to access configuration items \(CIs\) in your environment.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery/discovery-command-probe-pattern.html
release: australia
product: Discovery
classification: discovery
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 2
keywords: [discovery commands, probe commands, pattern commands]
breadcrumb: [Configuring Discovery, Discovery, ITOM Visibility, IT Operations Management]
---

# Discovery commands for probes and patterns

Discovery commands are used for both probe and pattern-based discovery to access configuration items \(CIs\) in your environment.

For information about Service Mapping commands, see [Prerequisites for performing top-down discovery using Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/prerequisites-service-mapping.md).

For information about MID Server privileged commands, see [MID Server privileged commands](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/c_PrivilegedCommandsForMIDServer.md).

## Probe-based discovery

Discovery runs several different types of commands during probe-based horizontal discovery. Some of these commands require elevated privileges to run.

<table id="table_uc1_rfz_k2c"><thead><tr><th>

Command/Permission

</th><th>

Resource

</th></tr></thead><tbody><tr><td>

SSH commands requiring a privileged user

</td><td>

[Privileged SSH commands for probe-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/discovery-ssh-command-require-priv.md)

</td></tr><tr><td>

SSH commands not requiring a privileged user

</td><td>

[Non-privileged SSH commands during probe-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/discovery-ssh-probe-commands.md)

</td></tr><tr><td>

Windows commands and permissions

</td><td>

-   [Windows probes and permissions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/r_DiscoWinProbesAndPermissions.md)
-   [PowerShell commands run by Discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/powershell-cmdlets-run-by-discovery.md)

</td></tr><tr><td>

Additional permissions

</td><td>

[Discovery probe permissions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/r_AdditionalPermissions.md)

</td></tr></tbody>
</table>## Pattern-based discovery

Discovery runs several different types of commands during pattern-based horizontal discovery. Some of these commands require elevated privileges to run. For pattern-based discovery, you can view all the commands used by a specific infrastructure or application pattern on the ServiceNow AI Platform and validate them before running discovery. For cloud resource patterns, you can view all the required permissions in the Cloud Discovery patterns spreadsheet.

<table id="table_tpb_k3z_k2c"><thead><tr><th>

Action

</th><th>

Resource

</th></tr></thead><tbody><tr><td>

View commands used by infrastructure and application patterns

</td><td>

-   [View Patterns commands through the Discovery Patterns module](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/view-command-pattern-discovery.md)\*
-   [View Patterns commands through the Command List module](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/view-pattern-command-in-command-list.md)
-   [Command List form for pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/commands-list-discovery.md)

</td></tr><tr><td>

Validate commands used by infrastructure and application patterns

</td><td>

-   [Validate commands used in pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/validate-discovery-commands.md)\*
-   [View command validation task results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/view-command-validation-task-results.md)
-   [Command Validation Tasks form for pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/command-validation-reference.md)

</td></tr><tr><td>

View permissions required by cloud resource patterns

</td><td>

[Cloud Discovery patterns spreadsheet](https://downloads.docs.servicenow.com/resource/enus/api/servicenow-discovery-patterns-api-details.xlsx)

</td></tr></tbody>
</table>\* These tasks are exclusive to the discovery\_admin role and can't be performed by users with the pde\_viewer role.

**Related topics**  


[KB1123625: Command Validation Tool](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB1123625)

