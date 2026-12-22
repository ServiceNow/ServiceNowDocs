---
title: Generate an Agent Client Collector allowlist
description: Specify the checks to be included in the list of checks that are enabled to run on the agent.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/agent-client-collector/acc-generate-allow-list.html
release: brazil
product: Agent Client Collector
classification: agent-client-collector
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Enabling ACC data collection, ACC deployment - shared between servers and endpoints, Configuring Agent Client Collector, Agent Client Collector, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Generate an Agent Client Collector allowlist

Specify the checks to be included in the list of checks that are enabled to run on the agent.

## Before you begin

Role required: agent\_client\_collector\_admin

## About this task

The default allowlist includes all validated checks, and is included in the base system policies. If the allowlist cannot be read correctly, no checks run on the agent.

## Procedure

1.  Navigate to **All** &gt; **Agent Client Collector** &gt; **Check Definitions**.

    The **Check Definitions** page appears.

2.  In the **Related Links** section at the bottom of the page, click **Generate allow-list content**.

    **Note:** Alternatively, you can click a check definition or check instance record and click **Generate allow-list content** to generate a complete allowlist.

    The **Agent Client Collector Command Allow-list Generator** page appears, with the list of checks scanned from the **Command** field of the check instance records.

    The values appear with the following attributes:

<table id="table_kzq_xh2_ylb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

exec

</td><td>

The executing command.

</td></tr><tr><td>

args

</td><td>

Possible argument strings.

</td></tr><tr><td>

skip\_arguments

</td><td>

Boolean. Determines whether to verify that the argument was added to the allowlist.-   **true**: Skips argument validation and checks only for illegal characters, specifically \|;\\&lt;&gt;&amp;'$\(\)
-   **false**: Executes argument validation to ensure that the argument is included in the allowlist. If it is not, the command cannot execute.


</td></tr><tr><td>

use\_regex

</td><td>

Boolean. Determines whether to evaluate the **arg** strings as a regular expression.-   **true**: Evaluates each entry in the args array as a regular expression
-   **false**: Evaluates each entry in the args array as it is.
**Note:** Ensure that the regex is useable in valid JSON format and is golang compatible.

</td></tr><tr><td>

allow\_shell

</td><td>

Boolean. Allow for the given entry to be executed in shell mode and for check definitions to default to **execv**. -   **true**: This allowlist entry permits execution in shell mode.
-   **false**: This allowlist entry doesn't permit execution in shell mode.


</td></tr></tbody>
</table>3.  Copy the entries you want to include in the allowlist and add them to the agent's `check-allow-list.json` file, either manually or using an automation tool.

    The location of this file is indicated in the **allow-list** parameter of the agent's `acc.yml` file. The default location is:

    -   Windows: `C:\ProgramData\ServiceNow\Agent Client Collector\check-allow-list.json`
    -   Linux: `/etc/servicenow/agent-client-collector/check-allow-list.json`

**Parent Topic:**[Enabling Agent Client Collector data collection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/data-collection-enabling.md)

