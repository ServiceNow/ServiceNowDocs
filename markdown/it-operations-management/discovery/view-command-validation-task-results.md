---
title: View command validation task results
description: View the results of command validation tasks to verify you have the correct credentials and permissions to run pattern-based discovery successfully.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery/view-command-validation-task-results.html
release: australia
product: Discovery
classification: discovery
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Discovery commands for probes and patterns, Configuring Discovery, Discovery, ITOM Visibility, IT Operations Management]
---

# View command validation task results

View the results of command validation tasks to verify you have the correct credentials and permissions to run pattern-based discovery successfully.

## Before you begin

-   Verify that Pattern Designer Enhancements \(sn\_itom\_pde\) is installed.
-   Verify that a command validation task has been created. For more information, see [Validate commands used in pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/validate-discovery-commands.md).

Role required: One of the following.

-   discovery\_admin
-   pde\_viewer \(starting with Pattern Designer Enhancements version 3.9.0\)

## About this task

Starting with Pattern Designer Enhancements version 3.9.0, the new pde\_viewer role can view the command validation task results through the **Command Validation Tasks** and **Command Validation Task Results** modules but can't edit or modify them.

## Procedure

1.  Navigate to **All** &gt; **Pattern Designer** &gt; **Command Validation Tool** &gt; **Command Validation Tasks**.

2.  In the **Number** column, search for the relevant command validation task.

3.  Select the relevant command validation task.

4.  Verify that the **Status** field is set to **Complete**.

5.  In the **Command Validation Task Results** tab, check if **FAILURE** appears in the **Result** column.

6.  If any of the commands failed, select the link in the **Command Type** column.

7.  Review the failure description in the **Results Details** column.

    For information about the rest of the fields, see [Command Validation Task Results form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/command-validation-task-results-form.md).


## What to do next

If you're using the discovery\_admin role and a command fails, follow the remediation suggestions in the **Open suggestions to troubleshoot failure** related link.

1.  Select the **Open suggestions to troubleshoot failure** link.

    \[Omitted image "pde-command-validation-task-result-suggestion.png"\] Alt text: Open suggestions to troubleshoot failure

2.  Follow the instructions in the **Steps to Remediate** window.

**Note:** This functionality isn't available to users with the pde\_viewer role.

**Related topics**  


[Command Validation Tasks form for pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/command-validation-reference.md)

[Discovery commands for probes and patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/discovery-command-probe-pattern.md)

[Command List form for pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/commands-list-discovery.md)

