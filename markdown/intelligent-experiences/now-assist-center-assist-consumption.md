---
title: AI Admin Center Assist usage page
description: Use the Assist usage page in AI Admin Center to monitor assist consumption trends and identify which AI assets are consuming the most assists across your organization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/now-assist-center-assist-consumption.html
release: brazil
topic_type: concept
last_updated: "2026-12-09"
reading_time_minutes: 6
keywords: [AI Admin Center, Now Assist Center, AI, AI setup, assist consumption, assist usage]
breadcrumb: [View your assist consumption \(Lux UI\), Managing assist consumption \(Lux UI\), Setting up AI capabilities and configurations, AI Admin Center, Getting started with AI, Enable AI Experiences]
---

# AI Admin Center Assist usage page

Use the Assist usage page in AI Admin Center to monitor assist consumption trends and identify which AI assets are consuming the most assists across your organization.

## Assist usage page

The Assist usage page is accessible from the side navigation bar in AI Admin Center. Use the page to track total assist consumption and identify usage patterns across AI assets, departments, and users.

The **Overview** tab has two sections. Select **Current instance** or **All instances** at the top of the tab to switch between them. The page opens to the **Current instance** section.

-   **Current instance**: Shows the assists consumed by the AI assets on this instance for the date range that you select.
-   **All instances**: Shows account-level assist usage for every instance on your account, for the current measurement period.

## Current instance section

The **Current instance** section shows the assists consumed on this instance. Use the date range picker at the top of the section to set the time range for all widgets in the section.

The default time range is **Last 3 months**. You can also select a custom start date and end date. Clear the date range to return to the default time range.

-   **Total Assist Consumption**

    This area of the page displays a bar chart summarizing the assists consumed on this instance in the selected date range. The chart has one bar for each category: **Skills**, **Agents**, **Agentic Workflows**, **Agent tools**, and **Others**. Each bar is labeled with its share of the total. The **Others** category includes assists consumed by assistants and evaluations.

-   **Total assist usage trend**

    This area of the page displays a column chart showing the total number of assists consumed over the selected date range. Select **Day** or **Week** to set the time interval of the chart.

-   **Assists by asset type**

    This area of the page displays a trend chart showing assist consumption over the selected date range for each category: **Skills**, **Agents**, **Agentic Workflows**, **Agent tools**, and **Others**. Select **Day** or **Week** to set the time interval. This setting also applies to the **Total assist usage trend** chart.

-   **Skills, Agents, and Agentic workflows**

    These areas of the page display one table for each asset type. Each table lists the assets that consumed assists in the selected date range, ranked by the assists consumed.

    -   **Asset name**

        The name of the skill, AI agent, or agentic workflow.

    -   **Total executions**

        The total number of executions for the asset in the selected date range.

    -   **Assists used**

        The total number of assists consumed by the asset in the selected date range.

    Use the search box to find an asset by name. Select a column heading to sort the table, and use the pagination controls to move between pages.

-   **Tools**

    This area of the page displays a table of the assists consumed by agent tools in the selected date range, grouped by generative AI feature.

    -   **Feature**

        The generative AI feature that the tool executions belong to. A feature with no name is shown as **\(empty\)**.

    -   **Total executions**

        The total number of tool executions for the feature in the selected date range.

    -   **Assists used**

        The total number of assists consumed by tool executions for the feature in the selected date range.

-   **Assistant-level usage**

    This area of the page displays a table with one row for each assistant that consumed assists in the selected date range.

    -   **Asset name**

        The name of the assistant.

    -   **Conversations**

        The number of conversations with the assistant in the selected date range.

    -   **Assists used**

        The total number of assists consumed by the assistant in the selected date range. The total includes assists from conversations, AI agents, and agent tools, and matches the assist totals in assistant analytics.

-   **Top 10 departments by assist consumption**

    This area of the page displays a bar chart of the 10 departments of requesting users that consumed the most assists in the selected date range. A department with no name is shown as **\(empty\)**.

-   **Assists by domain**

    This area of the page displays a table of the assists consumed in each domain in the selected date range, with **Domain** and **Assists used** columns. The table appears only when domain separation is in use on the instance.


## All instances section

The **All instances** section shows account-level assist usage for every instance on your account. The data comes from the licensing engine and covers the current measurement period. The date range picker doesn't apply to this section.

-   **Overall usage**

    This area of the page shows the assists used in the current measurement period across all instances.

    -   **Total assists purchased**: The number of assists purchased for your account.
    -   **Total assists consumed**: The number of assists consumed across all instances.
    -   **Available assists**: The number of purchased assists that haven't been consumed yet.
    A progress bar shows the percentage of purchased assists that have been used. A status label shows whether usage is **Within limit**, **Near limit**, **At limit**, or **Over limit**. The **Last updated** date shows when the licensing data was last refreshed.


The rest of the section depends on the `sn_na_center.view_cross_instance_assists` system property.

-   If the property isn't set to `true`, the section shows **Assist usage and entitlements** links. The **View assist usage**, **View instances**, and **View subscriptions** links open the matching pages in Subscription Management in a new browser tab.
-   If the property is set to `true`, the section also shows the **Assists used** chart and the **Instances** and **Subscriptions** tables.

-   **Assists used**

    This area of the page displays a chart of the assists used across all instances over the last 365 days of settled licensing data, compared with the assists purchased. Select **Yearly**, **Monthly**, **Weekly**, or **Daily** to set the period. Select **View total utilization** to open the chart in a full-width **Total utilization** view. Use the breadcrumb to return to the **Assist usage** page.

-   **Instances**

    This area of the page displays a table of the instances on your account and their assist consumption in the current measurement period.

    -   **Name**

        The name of the instance.

    -   **Type**

        The instance type, either **Production** or **Subproduction**.

    -   **Accrual time**

        The time that the assist count for the instance was last accrued.

    -   **Assists used**

        The number of assists used by the instance. **Data sharing restricted** appears when the instance doesn't share its usage data.

-   **Subscriptions**

    This area of the page displays a table of the active, expired, and closed subscriptions on your account. The columns shown depend on the data available on your instance.

    -   **Subscription**

        The name of the subscription.

    -   **Meter type**

        The type of meter used to measure the subscription.

    -   **Entitlement type**

        The type of entitlement for the subscription.

    -   **Start date**

        The start date of the subscription.

    -   **End date**

        The end date of the subscription.

    -   **Purchased**

        The number of assists purchased with the subscription.

    -   **Prorated quantity**

        The prorated number of assists for the subscription.


A widget in the **All instances** section shows **Not available** when its licensing data can't be shown, for example when no licensing data exists for the account.

