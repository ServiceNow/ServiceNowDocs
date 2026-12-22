---
title: Skill details page in AI Admin Center \(Lux UI\)
description: Use the skill details page to analyze the usage, departmental adoption, and AI Guardian results of a single generative AI skill.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/ai-admin-center-lux-skill-details.html
release: australia
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 2
keywords: [AI Admin Center, Now Assist Center, skill analytics, performance]
breadcrumb: [Performance dashboard \(Lux UI\), View AI assets usage and performance \(Lux UI\), Monitor, AI Admin Center, Enable AI experiences]
---

# Skill details page in AI Admin Center \(Lux UI\)

Use the skill details page to analyze the usage, departmental adoption, and AI Guardian results of a single generative AI skill.

**Note:** This topic describes the AI Admin Center feature based on the Lux user interface \(UI\). If you're using the Next Experience UI for AI Admin Center, see the Next Experience UI version of this topic.

## Opening the skill details page

On the **Skills** sub-tab of the Performance dashboard, select a skill name. The skill details page opens with the **Usage**, **Adoption**, and **AI Guardian** tabs. Select **Back to all skills** to return to the list. For more information about the list, see [Performance dashboard in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-performance-explorer-dashboard.md).

Use the **Date** filter to set the time range. The default time range is **Last 3 months**. On the **Usage** and **Adoption** tabs, use the **Channels** filter to show data for **All** channels, **Now Assist Panel**, **In Product**, or **Virtual Agent**. The **AI Guardian** tab has the **Date** filter only.

## Usage

-   **Total AI Actions**

    The total number of AI actions in the selected period.

-   **Average daily unique users**

    The average number of distinct users who invoked the skill each day. The value is the sum of each day's unique users divided by the number of days in the **Daily unique users** chart.

-   **Executed successfully**

    The percentage of invocations that completed without error.

-   **Daily unique users**

    A trend chart of the daily count of distinct users who used the skill. A user who invokes the skill several times on the same day counts once for that day.

-   **Daily skill engagement**

    A trend chart of the daily count of skill invocations.

-   **Skill feedback**

    A breakdown of skill executions by feedback outcome.


## Adoption

-   **Department with highest usage**

    A chart that ranks departments by how often their users invoked the skill.

-   **AI actions comparison by user department**

    A table of the **Number of AI actions** for each **Department**.


In both widgets, AI actions by users who don't have a department are counted under **Others**.

## AI Guardian

The **AI Guardian** tab shows the results of AI Guardian screening for the skill, in two groups.

-   **Offensive content**

    **Guardrail-added latency**, the extra response time added by the offensive-content screening step. **Percentage flagged as offensive**, the share of interactions flagged as containing offensive content. **Total offensive content occurrences**, the total interactions where offensive content was detected. **Categories of offensive content**, a breakdown of flagged content by category.

-   **Prompt Injection**

    **Guardrail-added latency**, the extra response time added by the prompt-injection screening step. **Percentage flagged as prompt injection**, the share of interactions flagged as a prompt-injection attempt. **Total prompt injection occurrences**, the total interactions where a prompt-injection attempt was detected.


**Parent Topic:**[Performance dashboard in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-performance-explorer-dashboard.md)

