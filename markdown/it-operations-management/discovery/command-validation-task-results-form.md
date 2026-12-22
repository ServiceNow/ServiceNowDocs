---
title: Command Validation Task Results form
description: The Command Validation Task Results form displays the outcome of a pattern command test, including the command, the tested IP address, and the result details.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery/command-validation-task-results-form.html
release: australia
product: Discovery
classification: discovery
topic_type: reference
last_updated: "2026-11-19"
reading_time_minutes: 1
keywords: [command validation, command validation task results, pattern-based discovery]
breadcrumb: [Discovery reference, Discovery, ITOM Visibility, IT Operations Management]
---

# Command Validation Task Results form

The Command Validation Task Results form displays the outcome of a pattern command test, including the command, the tested IP address, and the result details.

For information about viewing the results of a command validation task, see [View command validation task results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/view-command-validation-task-results.md).

The following table describes the fields on the form.

<table id="table-command-validation-task-results-fields"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Command Validation Test

</td><td>

The command validation task record that produced this result.

</td></tr><tr><td>

Result

</td><td>

The status of the command validation. Possible values:-   SUCCESS: The command returned output with no exception and no failure status. This is the default value.
-   FAILURE: The command returns an internal parsing exception, or the probe output has a failure status.
-   EMPTY RESPONSE: The command ran but returned no output. The **Result Details** field shows `empty response returned`.

</td></tr><tr><td>

IP Address

</td><td>

The IP address that the command was tested against.

</td></tr><tr><td>

State

</td><td>

The current state of the command validation. Possible values: Pending, Starting, Processing, Done, Cancelled, and Skipped.

</td></tr><tr><td>

MID Server

</td><td>

The name of the MID Server used to run the command.

</td></tr><tr><td>

OS Class

</td><td>

The CI class that represents the server on which the command was tested.

</td></tr><tr><td>

Command Type

</td><td>

The type of command:-   **Shell Command**
-   **WMI Query**
-   **SNMP Query** \(Tabular and Scalar\)
-   **SNMP Walk**
-   **HTTP GET** \(for Basic Authentication credentials, not Token\)

</td></tr><tr><td>

Command

</td><td>

The command for which you need to test credentials.For example, `/api/v1/pods?limit=50` or `sudo dmidecode`.

You can select only commands from the list of available commands.

Starting with Pattern Designer Enhancements version 3.12.1, the maximum length is 4,000 characters.

</td></tr><tr><td>

Result Details

</td><td>

The output of the command execution.

</td></tr><tr><td>

Error Code

</td><td>

The exception code returned by the command. This field is populated only when the **Result** is FAILURE.

</td></tr></tbody>
</table>**Parent Topic:**[Discovery reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/discovery-references.md)

**Related topics**  


[Discovery commands for probes and patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/discovery-command-probe-pattern.md)

[View command validation task results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/view-command-validation-task-results.md)

