---
title: Allow list troubleshooting
description: Use the troubleshooting scenarios and error codes to diagnose and resolve allow list issues that cause Agent Client Collector checks to fail.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/agent-client-collector/allow-list-troubleshooting.html
release: brazil
product: Agent Client Collector
classification: agent-client-collector
topic_type: reference
last_updated: "2026-11-22"
reading_time_minutes: 2
breadcrumb: [ACC-F reference, Agent Client Collector reference, Agent Client Collector, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Allow list troubleshooting

Use the troubleshooting scenarios and error codes to diagnose and resolve allow list issues that cause Agent Client Collector checks to fail.

|Scenario|Issue|Cause|Solution|
|--------|-----|-----|--------|
|Combined mode doesn't use my global entries|After upgrade, checks that rely only on your global allow list are still denied.|`allow-list-global-only` may be true, or the global file read failed while combining and the agent reverted back to plugin-only.|Set `allow-list-global-only: false` and `allow-list-combine: true`. Inspect the agent log for a warning about the global file failing to load.|
|Plugin-only behavior is needed|You want to enforce only the plugin-shipped allow list.|Combined mode is active by default.|Set `allow-list-combine: false` in the agent configuration file and restart the agent.|

|Error code|Issue|Cause|Resolution|
|----------|-----|-----|----------|
|ACC-2001|The check executable isn't in the allow list.|The `exec` field doesn't match the first token of the command.|Add the executable name exactly as it appears in the check command, case-sensitive.|
|ACC-2002|The executable is allowed but the arguments aren't.|The argument combination or regex doesn't cover the actual command.|Verify each argument appears in an `args` entry. If `use_regex` is true, confirm the regex matches the argument in its entirety. The regex must compile in Go and be valid JSON \(for example, backslashes must be escaped\) to be used in the allow list.|
|ACC-2003|The command contains a forbidden character.|Forbidden shell characters such as `;`, `|`, backticks, or shell evaluation sequences are present.|Rewrite the check to avoid command chaining. Use only permitted argument forms.|
|ACC-2004|An argument looks like a regex but is invalid.|An `args` entry with regex metacharacters doesn't compile.|Validate the regex in a separate tool before adding it to the allow list. The regex must compile in Go and be valid JSON \(for example, backslashes must be escaped\) to be used in the allow list.|
|ACC-2005|The entry exists but the check runs in shell mode and the entry doesn't permit shell mode.|`allow_shell` is false for the matched entry while the check uses shell execution.|Set `allow_shell: true` for the entry, or change the check to use execv mode if appropriate.|
|ACC-2006|The allow list file can't be read or contains no entries.|The file is missing \(for example, the file at the default installer path was deleted or moved\), has bad permissions, has malformed syntax, or the list is empty.|Verify the file path matches the `allow-list` property in the agent configuration file \(per the default locations\). Confirm the file is valid JSON or YAML, and ensure at least one entry exists.|

**Parent Topic:**[Agent Client Collector Framework reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/agent-client-collector-reference.md)

