---
title: Indirect discovery system properties
description: These system properties control the schedule and volume of indirect discovery in Super Intelligence Control Tower.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-reference-indirect-discovery-properties.html
release: brazil
topic_type: reference
last_updated: "2026-11-17"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, indirect discovery, system properties, sn\_ai\_observe.rediscovery.config, sn\_ai\_observe.rediscovery.enabled]
breadcrumb: [Reference, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Indirect discovery system properties

These system properties control the schedule and volume of indirect discovery in Super Intelligence Control Tower.

These properties are available for indirect discovery and are installed with the Super Intelligence Control Tower - Evaluations plugin. The admin role is necessary to set system properties.

**Note:** To open the System Properties \[sys\_properties\] table, enter `sys_properties.list` in the navigation filter.

<table id="table-indirect-discovery-properties"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Schedule and volume of indirect discovery

 `sn_ai_observe.rediscovery.config`

</td><td>

Six comma-separated whole numbers that control how often indirect discovery checks each AI system and how many AI systems it handles at a time. A missing, non-numeric, or zero value uses its default.-   Type: string
-   Default value: `1440,30,7,200,2000,1000`
-   Supported values, in order:
    1.  Minutes between checks for each AI system. Default: 1440. The request job runs every hour and asks for a sample trace from each AI system that is due, so values below 60 are treated as 60.
    2.  Days between complete checks, which check every component of an AI system again even when its traces show no changes. Default: 30.
    3.  Days over which complete checks are spread, so that they don't all run on the same day. Default: 7. Leave at the default.
    4.  Maximum number of new components, such as tools, models, prompts, and sub-agents, added for an AI system in a single update. When a trace contains more, the rest are added in later updates. Default: 200.
    5.  Maximum number of AI systems asked for a sample trace in one run of the hourly **Request Control Tower asset re-discovery** job. Default: 2,000, which suits most instances. For a large inventory, set a value up to 5,000.
    6.  Maximum number of AI systems whose sample traces are processed in one run of the **Process Control Tower asset re-discovery** job, which runs every 15 minutes. Default: 1,000. When you raise the fifth value, raise this value by the same factor.
-   Location: System Properties \[sys\_properties\] table
-   Learn more: [Adjust how indirect discovery updates AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configure-indirect-discovery.md)

</td></tr><tr><td>

Full discovery and daily checks for indirect discovery

 `sn_ai_observe.rediscovery.enabled`

</td><td>

Option to request full discoveries and run daily checks for AI systems found through indirect discovery.-   Type: true \| false
-   Default value: `true`
-   Supported values:
    -   `true`: AI systems get a full discovery after their first trace and are checked for changes on the schedule set in `sn_ai_observe.rediscovery.config`.
    -   `false`: Indirect discovery doesn't run full discoveries, including the one after the first trace of an AI system. AI systems are still added with basic details from their first trace.
-   Location: System Properties \[sys\_properties\] table
-   Learn more: [Discovering AI assets through indirect discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-discovering-trace-connectors.md)

</td></tr></tbody>
</table>