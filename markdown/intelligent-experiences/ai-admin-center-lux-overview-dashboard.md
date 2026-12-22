---
title: Overview dashboard in AI Admin Center \(Lux UI\)
description: Use the Overview dashboard on the Analytics page to monitor key metrics for AI asset activation, adoption, and usage across your organization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/ai-admin-center-lux-overview-dashboard.html
release: australia
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 4
keywords: [AI Admin Center, Now Assist Center, AI, AI setup]
breadcrumb: [View AI assets usage and performance \(Lux UI\), Monitor, AI Admin Center, Enable AI experiences]
---

# Overview dashboard in AI Admin Center \(Lux UI\)

Use the Overview dashboard on the Analytics page to monitor key metrics for AI asset activation, adoption, and usage across your organization.

**Important:** Lux is the new user experience for AI Admin Center. For more information on the Lux experience, see [AI Admin Center user experience \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-user-experience.md).

The Next Experience AI Admin Center workspace is being prepared for future deprecation and will no longer be supported. For more information on the Next Experience UI, see [AI Admin Center workspace \(Next Experience UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-center-workspace.md).

In AI Admin Center version 6.1, the Next Experience and Lux user interfaces are both available.

**Note:** This topic describes the AI Admin Center feature based on the Lux user interface \(UI\). If you're using the Next Experience UI for AI Admin Center, see the Next Experience UI version of this topic.

## Overview dashboard

The Overview dashboard displays a summary of AI asset activation, adoption, and usage across your organization. Use the dashboard to monitor the state of your AI assets and track user engagement across departments.

Use the **Date** filter at the top of the Overview dashboard to set the time range for the metrics on the page. The default time range is **Last 3 months**.The **Number of users using skills**, **Number of users using assistants**, and **Number of users using AI agents** charts in the **Adoption** section don't use the **Date** filter. These charts show data for the last 12 months.

Bar charts on the dashboard list departments in descending order of value. Departments with a value of zero aren't shown.

\[Omitted image "ai-admin-center-lux-analytics-overview.png"\] Alt text: Overview dashboard on the Analytics page of the AI Admin Center.

## Activation

The Activation section displays the current number of active AI assets and their trends over the selected time range.

-   **Active skills**

    This area of the dashboard displays the total number of skills that are currently active in your instance. Use this count to understand the scale of your deployed skill library.

-   **Active assistants**

    This area of the dashboard displays the total number of assistants that are currently active in your instance. Use this count to track the scale of your deployed assistant configurations.

-   **Active AI agents**

    This area of the dashboard displays the total number of AI agents that are currently active in your instance. Use this count to understand the scope of your active AI agent deployments.AI agent configurations that aren't linked to an AI agent aren't included in the count.

-   **Active asset trends**

    This area of the dashboard displays a trend line chart showing the count of active skills, assistants, and AI agents over the selected time range. Use the trend lines to monitor how your active asset inventory has changed over time and identify periods of growth or reduction across asset types.


## Adoption

The **Adoption** section shows how users across departments are engaging with AI assets.

-   **Number of users using skills**

    This area of the dashboard displays the number of users who used skills in the last 12 months, grouped by department. Use this visualization to identify which departments have the highest skill adoption and which may benefit from further enablement.

-   **Number of users using assistants**

    This area of the dashboard displays the number of users who used assistants in the last 12 months, grouped by department. Use this visualization to compare assistant adoption levels across departments and identify engagement patterns.

-   **Number of users using AI agents**

    This area of the dashboard displays the number of users who used AI agents in the last 12 months, grouped by department. Use this visualization to track AI agent adoption across your organization and identify departments with strong or limited engagement.

-   **Users by asset type**

    This area of the dashboard displays a trend line chart showing the cumulativenumber of users per asset type \(skills, assistants, and AI agents\) over the selected time range, on a daily basis. Use the trend lines to compare adoption levels across asset types and identify shifts in user preferences over time.


## Usage

The **Usage** section displays the total number of executions for each AI asset type, grouped by department and asset type, over the selected time range.

-   **Total number of skill executions**

    This area of the dashboard displays the total number of times skills were executed in the selected time range, grouped by department. Use this visualization to understand which departments are driving the most skill usage and identify high-volume execution patterns.

-   **Total assistant executions**

    This area of the dashboard displays the total number of assistant executions in the selected time range, grouped by department. Use this visualization to identify departments with the highest assistant usage and compare execution volumes across your organization.

-   **Total AI agent executions**

    This area of the dashboard displays the total number of AI agent executions in the selected time range, grouped by department. Use this visualization to track AI agent usage patterns across departments and identify areas of high or low engagement.

-   **Total executions by asset type**

    This area of the dashboard displays a trend line chart showing the total executions for skills, assistants, and AI agents over the selected time range. Use the trend lines to compare usage volumes across asset types and monitor changes in execution patterns over time.


**Parent Topic:**[View AI assets usage and performance in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-view-ai-usage.md)

