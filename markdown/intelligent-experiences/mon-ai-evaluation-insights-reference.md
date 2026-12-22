---
title: Evaluation insights
description: Evaluation insights in Super Intelligence Control Tower identify AI systems whose metric scores or usage need attention. Each insight type has its own detection criteria, schedule, and requirements.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/mon-ai-evaluation-insights-reference.html
release: brazil
topic_type: reference
last_updated: "2026-12-10"
reading_time_minutes: 6
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, evaluation insights, recommendations, metric drops, declared purpose, actionable insights]
breadcrumb: [Reference, Monitoring and evaluating AI systems, Monitor AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Evaluation insights

Evaluation insights in Super Intelligence Control Tower identify AI systems whose metric scores or usage need attention. Each insight type has its own detection criteria, schedule, and requirements.

Each evaluation insight appears as a recommendation in the Evaluation category. For how recommendations appear on the monitoring overview, see [Monitoring overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-monitoring-overview.md).

## Metric drops

Flags user intents for which an AI system scores lower on a metric than it does across all of its traces.

-   **Applies to**

    External AI systems whose evaluated traces carry a user intent.

-   **Schedule**

    Once a day, using the traces evaluated during the previous day.

-   **AI systems analyzed**

    The AI systems with the most evaluated traces during that day, up to 5 by default. For each AI system, up to 500 evaluated traces are sampled from across the day.

-   **Metrics analyzed**

    The quality score, the safety score, and every scored evaluation metric. All scores are compared on the same scale, on which a higher score is better.

-   **Detection**

    A metric drop is detected for a user intent when both of these conditions are met:

    -   At least 5 of the sampled traces with that user intent have a score for the metric.
    -   The average score of those traces is at least 1 standard deviation below the AI system's average for the metric.
    Up to 20 drops per AI system are rated in each run, starting with the largest.

-   **Severity**

    The Score and Categorization Insight skill rates each drop as Critical, High, Moderate, or Low and writes the reason for the rating. A drop can be rated Critical only when it meets all of these thresholds:

    -   The average score of the traces with that user intent is at least 2 standard deviations below the AI system's average for the metric.
    -   At least 70% of those traces individually score at least 1 standard deviation below the AI system's average, which shows that the drop is consistent across the user intent.
    -   The user intent accounts for at least 10% of the AI system's sampled traces that have a score for the metric.
    A drop that misses any of these thresholds is rated High or lower.

-   **Recommendation**

    One recommendation for each severity that has findings, titled Critical metric drops, High metric drops, Moderate metric drops, or Low metric drops. Opening a recommendation lists the findings for that severity, grouped by AI system. Each finding covers one AI system, user intent, metric, and severity, and includes the reason for its rating. Findings are read-only.

-   **Retention**

    A finding is kept for 7 days after it was last detected. A recommendation remains available as long as its severity has findings. If the same drop is rated differently on different days, it appears under each severity until the older finding expires.

-   **Requirements**

    The Score and Categorization Insight skill must be active. While the skill is inactive, metric drops aren't detected. To turn on the skill, see [Activate an AI skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md) and select the **Platform** &gt; **AI Control Tower** workflow.


To change the default values for detection and the Critical thresholds, see [Evaluation insight system properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-evaluation-insights-properties.md).

## Usage that deviates from declared purpose

Flags AI systems whose actual usage differs from the use and purpose declared on their asset records.

-   **Applies to**

    External AI systems whose evaluated traces carry a user intent and whose asset record has a value in every use and purpose field, including the additional use and purpose details. For the fields, see [Use and purpose fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-asset-use-purpose-fields.md).

-   **Schedule**

    Once an hour, using the sessions evaluated during the previous hour.

-   **AI systems analyzed**

    The AI systems with the most evaluated traces during that hour, up to 5 by default. For each AI system, up to 500 of the most recent evaluated sessions are analyzed.

-   **Detection**

    The Use and Purpose vs Intent Insight skill compares the user intents in the AI system's traces with its declared use and purpose, and determines whether the usage deviates enough to report.

-   **Severity**

    Set by the Use and Purpose vs Intent Insight skill for each recommendation.

-   **Recommendation**

    One recommendation for each AI system, with a title and description that the skill writes. When a later run detects the deviation again, the existing recommendation is updated. Opening the recommendation lists the traces where the deviation was found. When the skill identifies no specific traces, the recommendation opens the AI system's asset record.

-   **Retention**

    A recommendation remains available until it's completed or deleted, or until 90 days after it was last updated.

-   **Requirements**

    The Use and Purpose vs Intent Insight skill must be active. While the skill is inactive, deviations from declared purpose aren't detected. To turn on the skill, see [Activate an AI skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md) and select the **Platform** &gt; **AI Control Tower** workflow.


## Actionable insights for ServiceNow AI agents

Flags quality issues in ServiceNow AI agents, with the metrics that they affect and their root causes.

-   **Applies to**

    ServiceNow AI agents.

-   **Schedule**

    Once a day, using the completed agent executions from the previous day, in UTC.

-   **AI systems analyzed**

    The five ServiceNow AI agents with the most traces during the previous day.

-   **Detection**

    The evaluation results of the agents' completed executions are analyzed to identify issues, the metrics that they affect, and their root causes.

-   **Severity**

    Each issue has a high, medium, or low impact, which sets the severity of its recommendation.

-   **Recommendation**

    One recommendation for each issue, with a description of the issue and its root cause. Opening the recommendation takes you to the evaluation optimizations for that evaluation run in AI Skill Kit.

-   **Retention**

    A recommendation remains available until it's completed or deleted, or until 90 days after it was last updated.

-   **Requirements**
    -   The Now Assist for Prompt Assistance plugin \(com.sn.prompt\_assist\) must be active.
    -   The AI Control Tower - Generate Actionable Insights scheduled job must be active. The job is inactive by default.
    -   Trace data must be retained. When trace retention is set to delete traces, these insights are turned off. See [Configure trace data retention and access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-configure-trace-retention.md).

**Parent Topic:**[Monitoring and evaluations reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-evaluations-reference.md)

