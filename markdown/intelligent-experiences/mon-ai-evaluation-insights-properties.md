---
title: Evaluation insight system properties
description: These system properties control how many AI systems evaluation insights analyze in Super Intelligence Control Tower, and how metric drops are detected and rated.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/mon-ai-evaluation-insights-properties.html
release: brazil
topic_type: reference
last_updated: "2026-12-10"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, evaluation insights, system properties, metric drops, sn\_aict\_genai.eval\_insight\_max\_agents, sn\_aict\_genai.aggregated\_correctness\_detection\_settings, sn\_aict\_genai.aggregated\_correctness\_critical\_thresholds]
breadcrumb: [Reference, Monitoring and evaluating AI systems, Monitor AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Evaluation insight system properties

These system properties control how many AI systems evaluation insights analyze in Super Intelligence Control Tower, and how metric drops are detected and rated.

These properties are available for evaluation insights. The sn\_ai\_observe.ai\_observability\_admin role is necessary to set them.

**Note:** To open the System Properties \[sys\_properties\] table, enter `sys_properties.list` in the navigation filter.

<table id="table-evaluation-insight-properties"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Maximum AI systems analyzed per run

 `sn_aict_genai.eval_insight_max_agents`

</td><td>

Maximum number of AI systems that each run of the metric drops and declared-purpose insights analyzes, starting with the AI systems that have the most evaluated traces.-   Type: integer
-   Default value: `5`
-   Location: System Properties \[sys\_properties\] table
-   Learn more: [Evaluation insights](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-evaluation-insights-reference.md)

</td></tr><tr><td>

Metric drop detection settings

 `sn_aict_genai.aggregated_correctness_detection_settings`

</td><td>

Four comma-separated numbers that control which metric drops are detected. A missing or invalid value uses the default for all four.-   Type: string
-   Default value: `5,1,20,500`
-   Supported values, in order:
    1.  Minimum number of sampled traces with a user intent that have a score for a metric before a drop can be detected. Whole number, at least 1. Default: 5.
    2.  Number of standard deviations below the AI system's average that a user intent's average score must fall to be detected as a drop. Raise this value to detect only larger drops. Default: 1.
    3.  Maximum number of drops per AI system that are rated in each run, starting with the largest. Whole number, at least 1. Default: 20.
    4.  Maximum number of evaluated traces sampled per AI system in each run. Whole number, at least 1. Default: 500.
-   Location: System Properties \[sys\_properties\] table
-   Learn more: [Evaluation insights](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-evaluation-insights-reference.md)

</td></tr><tr><td>

Critical metric drop thresholds

 `sn_aict_genai.aggregated_correctness_critical_thresholds`

</td><td>

Three comma-separated numbers that a metric drop must meet to be rated Critical. A drop that misses any of them is rated High or lower. A missing or invalid value uses the default for all three.-   Type: string
-   Default value: `2,0.7,0.1`
-   Supported values, in order:
    1.  Number of standard deviations below the AI system's average that the user intent's average score must fall. Raise this value to reserve Critical for larger drops. Default: 2.
    2.  Share of the user intent's traces, from 0 to 1, that must individually score below the drop cutoff set in the detection settings. Default: 0.7.
    3.  Share of the AI system's sampled traces, from 0 to 1, that the user intent must account for. Default: 0.1.
-   Location: System Properties \[sys\_properties\] table
-   Learn more: [Evaluation insights](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-evaluation-insights-reference.md)

</td></tr></tbody>
</table>**Parent Topic:**[Monitoring and evaluations reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-evaluations-reference.md)

