---
title: Generate a Pattern allow list
description: Generate an allow list for a selection of patterns, to configure the patterns permitted to run on an agent.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/agent-client-collector/generate-patterns-allow-list.html
release: brazil
product: Agent Client Collector
classification: agent-client-collector
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [ACC deployment - endpoints, Configuring Agent Client Collector, Agent Client Collector, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Generate a Pattern allow list

Generate an allow list for a selection of patterns, to configure the patterns permitted to run on an agent.

## Before you begin

Ensure that the following plugins are installed on your instance:

-   Discovery \(com.snc.discovery\)
-   Pattern Designer Enhancements \(com.sn\_itom\_pde\); version 3.9.1 or above
-   **Pattern Allowlist Generator** available as part of Agent Client Collector for Visibility Content 1.5.0 \(202512\)

Role required: discovery\_admin or agent\_client\_collector\_admin

## Procedure

1.  Navigate to **All** &gt; **Pattern Designer** &gt; **Patterns allowlist for ACC**.

    The **Pattern Allowlist Generator** page appears.

2.  Select the type of pattern selection in the **Pattern Selection** section.

    -   **All patterns**: The allow list generates for all patterns on the agent.
    -   **Specific patterns**: The allow list generates on the agent only for the patterns you select.

        After selecting this option, choose the patterns from which you want the allow list to be generated.

3.  Select **Generate Allowlist**.

4.  Select **Copy** to copy the generated allow list.

5.  Append the copied allow list into the existing `check-allow-list.json` allow list on the agent.

    The patterns specified in the allow list are permitted to run on the agent.

    The allow list's default location is:

    -   Windows: `C:\ProgramData\ServiceNow\agent client collector\config\check-allow-list.json`
    -   Linux: `/etc/servicenow/agent-client-collector/check-allow-list.json`
    **Note:**

    -   The location of the allow list file is set by the `allow-list` parameter in the `acc.yml` file. If you changed this parameter, use the path specified there. Add your custom allow list entries to this file. If a check fails with the error "check command denied by the agent allow list", confirm that your entries are in the file that the `allow-list` parameter points to.
    -   To generate allow list for commands nested within EVAL\(\) in a pattern step, ensure the Pattern Designer Enhancements plugin is v3.9.1 or above.

-   **[Define temporary variables for a pattern allowlist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/define-temp-variables.md)**  
Define temporary variables by assigning values such as executable paths, config file paths, and so forth. Defining temporary variables ensures that runtime commands are successful.

**Parent Topic:**[Deploying Agent Client Collector on endpoints](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/acc-endpoint-deployment.md)

