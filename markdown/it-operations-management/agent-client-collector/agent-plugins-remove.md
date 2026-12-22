---
title: Clear Agent Client Collector plugins
description: Clear the plugin and configuration file cache folder and control plugin downloads. Clearing the cache folder removes unwanted plugins that have synced to the agent.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/agent-client-collector/agent-plugins-remove.html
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

# Clear Agent Client Collector plugins

Clear the plugin and configuration file cache folder and control plugin downloads. Clearing the cache folder removes unwanted plugins that have synced to the agent.

## Before you begin

Ensure that the following are installed on your system:

-   Agent Client Collector Framework \(ACC-F\), starting with version 3.5.5
-   MID Server
-   CMDB
-   Agent Client Collector agent, starting with version 3.5.5
-   ACC Global Utilities

Ensure that the **disable\_assets** system property in the `acc.yml` configuration file is set to **false**.

Role required: agent\_client\_collector\_admin

## Procedure

1.  Navigate to **All** &gt; **Agent Client Collector** &gt; **Agents**.

2.  Select an agent.

3.  In the **Related Links** section, select **Clear ACC Plugins**.

4.  In the confirmation dialog box, select **Clear ACC Plugins**.

5.  Select **Collect host data** to re-download your plugins from the instance.

    Plugins download automatically when used by their respective checks/policies.


**Parent Topic:**[Enabling Agent Client Collector data collection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/data-collection-enabling.md)

