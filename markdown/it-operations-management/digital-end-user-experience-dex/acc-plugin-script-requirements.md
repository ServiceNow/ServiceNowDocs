---
title: ACC plugin script requirements
description: Follow these requirements when you write the Ruby script and the allowlist of an Agent Client Collector \(ACC\) plugin package that runs a custom remedial action.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/digital-end-user-experience-dex/acc-plugin-script-requirements.html
release: brazil
product: Digital End-User Experience \(DEX\)
classification: digital-end-user-experience-dex
topic_type: reference
last_updated: "2026-12-10"
reading_time_minutes: 3
keywords: [acc plugin requirements, runCmd arguments, remedial action output, dex error codes, acc allowlist attributes]
breadcrumb: [ACC plugin reference for custom remedial actions, DEX Application and Device Health reference, Reference, Digital End-User Experience, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# ACC plugin script requirements

Follow these requirements when you write the Ruby script and the allowlist of an Agent Client Collector \(ACC\) plugin package that runs a custom remedial action.

## runCmd method arguments

The acc-f-commons plugin includes the CommandRunner class. Call its runCmd method from your Ruby script to run the PowerShell or shell script and get its output. The method takes the following arguments.

<table id="table_acc_runcmd_args"><thead><tr><th>

Argument

</th><th>

Description

</th></tr></thead><tbody><tr><td>

cmd

</td><td>

Full command line, as a string. The command runs through the operating system shell, so escape any input values. For example, on Windows: `powershell -NoProfile -ExecutionPolicy Bypass -File "<path>\clear_temp_files.ps1" -DaysOld 7`. On macOS: `/bin/bash <path>/clear_temp_files.sh 7`.

</td></tr><tr><td>

logger

</td><td>

Ruby Logger object. The method logs the command output at the debug level, warnings from standard error at the warn level, and errors from standard error at the error level. Set the logger level to `FATAL`. Otherwise, the log lines are written to standard output and corrupt the JSON output of the script.

</td></tr><tr><td>

cmdPrefix

</td><td>

Optional string added before the command, for example `sudo`. On Windows, use `mode con:cols=32766 lines=1 & chcp 65001 > nul &` to avoid line wrapping and force UTF-8 output. Pass `nil` or an empty string for no prefix.

</td></tr><tr><td>

errorsAndWarnings

</td><td>

Whether the method also returns standard error. When `true`, the method returns the standard output and standard error if the command returns a warning or fails. Any other value, including the default `nil`, returns the standard output and `nil`. Pass `true` for custom remedial actions.

</td></tr><tr><td>

raiseException

</td><td>

Whether the method raises an exception when the command fails. Applies only when **errorsAndWarnings** is `true`. When `true` \(default\), the method raises a StandardError with the standard error text. When `false`, the method returns the standard output and standard error so that the script can handle the error. Pass `false` for custom remedial actions.

</td></tr></tbody>
</table>## Ruby script output

The Ruby script must print one JSON object to standard output so that DEX can process the result. The object includes the following fields.

|Field|Description|
|-----|-----------|
|status|Result of the action: `success` or `failure`.|
|type|Type of the item the action runs on. Must be `device` for custom remedial actions.|
|metric\_type|Type of the metric. Must be `remedial_action` for custom remedial actions.|
|message|Custom text that describes the result of the action.|
|keys|Unique identifier of the action. For example, `clear_temp_files`.|
|data|Result of the action. Must not be empty when the status is `success`. Must be empty \(`{}`\) when the status is `failure`. In the samples, the script output is stored under the action key. For example, `{"clear_temp_files": {"files_removed": 12, "bytes_freed": 40960, "days_old": 7}}`.|
|errors|Error details. Must be empty \(`{}`\) when the status is `success`. When the status is `failure`, must contain a DEX error code in the format `SN-DEX-<nnnn>` and can include a custom message. In the samples, the error is stored under the action key. For example, `{"clear_temp_files": {"code": "SN-DEX-0701", "message": "days_old must be between 1 and 365"}}`.|

The sample scripts use the following error codes.

|Error code|When the sample uses it|
|----------|-----------------------|
|SN-DEX-0001|The Ruby script raises an unexpected error.|
|SN-DEX-0300|The PowerShell script fails or returns no output.|
|SN-DEX-0500|The shell script fails or returns no output.|
|SN-DEX-0701|An input value isn't valid. For example, **days\_old** isn't a whole number from 1 through 365.|

For more information and sample output, see the [Rules to follow custom check definitions within custom remedial actions \[KB3233489\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233489) article in the Now Support Knowledge Base.

## Allowlist entry attributes

Each entry in the allowlist file of the plugin uses the following attributes.

<table id="table_acc_allowlist_attributes"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

exec

</td><td>

Name of the Ruby script that the check runs.

</td></tr><tr><td>

args

</td><td>

Argument strings that the script accepts, including check parameters in the `--<name>=<value>` format.

</td></tr><tr><td>

skip\_arguments

</td><td>

Whether to skip argument validation.

 -   true: Checks the arguments only for illegal characters, specifically \|;\\&lt;&gt;&amp;'$\(\).
-   false: Runs the command only if every argument matches an entry in **args**.

</td></tr><tr><td>

use\_regex

</td><td>

Whether to evaluate each entry in **args** as a regular expression. The expression must be valid in JSON and compatible with Go.

</td></tr><tr><td>

allow\_shell

</td><td>

Whether the entry can run in shell mode.

</td></tr></tbody>
</table>**Parent Topic:**[ACC plugin reference for custom remedial actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/acc-plugin-reference.md)

