---
title: View your automation opportunities \(Lux UI\)
description: Review the automation opportunities that AI Agent Advisor has identified for your instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/ai-admin-center-lux-view-automation-opportunities.html
release: australia
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 6
keywords: [AI Admin Center, Now Assist Center, AI, AI setup, AI Agent Advisor]
breadcrumb: [AI Agent Advisor in AI Admin Center, Use, AI Agent Advisor, AI Admin Center, Enable AI experiences]
---

# View your automation opportunities \(Lux UI\)

Review the automation opportunities that AI Agent Advisor has identified for your instance.

**Important:** Lux is the new user experience for AI Admin Center. For more information on the Lux experience, see [AI Admin Center user experience \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-user-experience.md).

The Next Experience AI Admin Center workspace is being prepared for future deprecation and will no longer be supported. For more information on the Next Experience UI, see [AI Admin Center workspace \(Next Experience UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-center-workspace.md).

In AI Admin Center version 6.1, the Next Experience and Lux user interfaces are both available.

## Before you begin

Automation discovery must be set up and an analysis run must be completed. For more information, see [Set up a data source for analysis \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-set-up-data-source.md).

Role required: sn\_na\_center.nac\_admin

## About this task

After AI Agent Advisor completes an analysis, it produces a prioritized list of automation opportunities and recommended AI agentsbased on your instance data. Follow these steps to review the identified opportunities and assess which ones to act on.

**Note:** This topic describes the AI Admin Center feature based on the Lux user interface \(UI\). If you're using the Next Experience UI for AI Admin Center, see the Next Experience UI version of this topic.

## Procedure

1.  Navigate to **All** &gt; **AI Admin Center** &gt; **Home** or **Admin** &gt; **AI Admin Center**.

2.  Review the **Automation opportunities** section of the home page to see the top automation opportunities.

    The **Top recurring issues** tab shows the recurring issues in your instance that can be helped by building a custom AI agent. The **Recommended AI agents** tab shows the pre-built agents that you can activate to address multiple issues.

    \[Omitted image "ai-admin-center-lux-home-opportunities-2.png"\] Alt text: Automation opportunities section of the home page showing the top opportunities with the estimated impact information.

3.  Do one of the following:

    -   Select a card to view its details.

        The opportunity opens in a side panel showing the details. AI Agent Advisor generates the resolution steps using the data from existing records on your instance.

        \[Omitted image "ai-admin-center-lux-advisor-details.png"\] Alt text: Side panel showing the details of an automation opportunity.

    -   Select **View all** to view the complete list of automation opportunities.

        You can also select **Automation opportunities** \(\[Omitted image "icon-aiac-lux-nav-ai-agent-advisor.png"\] Alt text: Automation opportunities icon.\) in the side navigation panel to view the list.

        The Automation opportunities page opens showing a **Top recurring issues** tab and a **Recommended AI agents** tab, each witha searchable list.

4.  Select a tab.

    -   **Top recurring issues** tab

        The **Top recurring issues** tab shows the recurring issues in your instance that can be helped by building a custom AI agent.

        \[Omitted image "ai-admin-center-lux-advisor-opportunities-page-issues.png"\] Alt text: Automation opportunities page showing a list of top recurring issues.

        The list of top recurring issues shows the following information.

<table id="table_f4r_ffv_mlc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Recurring issues

</td><td>

Name of the issue with a link to view the details.

</td></tr><tr><td>

Status

</td><td>

Status of the opportunity.

-   New: New opportunity discovered. No action has been taken yet.
-   In progress: The opportunity has been viewed, but no custom agent has been built and activated for it yet.
-   Done: A custom agent is created and activated to address the issue.


</td></tr><tr><td>

Solution type

</td><td>

Type of AI agent: Custom

</td></tr><tr><td>

Sources

</td><td>

Data source where the recurring issue was discovered.

 For more information on configuring a data source, see [Set up a data source for analysis \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-set-up-data-source.md).

</td></tr><tr><td>

Est. annual issues

</td><td>

Total number of records for the year analyzed to generate the automation opportunity.

</td></tr><tr><td>

Est. annual time saved in hrs

</td><td>

The estimated amount of time required for your workforce to fully address the issue.

 You can adjust the estimate in the settings. For more information, see [Set up a data source for analysis \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-set-up-data-source.md).

</td></tr><tr><td>

Est. annual cost savings

</td><td>

The estimated cost for your workforce to solve the issues automated by the AI agent.

 Formula: Total open hours × Active handling time rate × hourly labor cost

 You can adjust the estimate in the settings. For more information, see [Set up a data source for analysis \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-set-up-data-source.md).

</td></tr><tr><td>

Est. deflection rate

</td><td>

The estimated percentage of your records that are addressed by the opportunity’s matched agentic workflows, AI agents, AI specialists, or tools.

</td></tr></tbody>
</table>    -   **Recommended AI agents** tab

        The **Recommended AI agents** tab shows the pre-built agents that you can activate to address multiple issues.

        \[Omitted image "ai-admin-center-lux-advisor-opportunities-page-agents.png"\] Alt text: Automation opportunities page showing a list of recommended AI agents.

        The list of recommended AI agents shows the following information.

<table id="table_xrg_vlx_mlc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

AI agents

</td><td>

Name of the agent with a link to view the details.

</td></tr><tr><td>

Status

</td><td>

Activation status of the AI agent.

-   Inactive
-   Active


</td></tr><tr><td>

Solution type

</td><td>

Type of AI agent: Pre-built

</td></tr><tr><td>

Sources

</td><td>

Data source where the AI agent addresses a recurring issue.

 For more information on configuring a data source, see [Set up a data source for analysis \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-set-up-data-source.md).

</td></tr><tr><td>

Est. annual issues

</td><td>

Total number of records for the year analyzed to generate the automation opportunity.

</td></tr><tr><td>

Est. annual time saved in hrs

</td><td>

The estimated amount of time required for your workforce to fully address the issue automated by the AI agent.

 You can adjust the estimate in the settings. For more information, see [Set up a data source for analysis \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-set-up-data-source.md).

</td></tr><tr><td>

Est. annual cost savings

</td><td>

The estimated cost for your workforce to solve the issues automated by the AI agent.

 Formula: Total open hours × Active handling time rate × hourly labor cost

 You can adjust the estimate in the settings. For more information, see [Set up a data source for analysis \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-set-up-data-source.md).

</td></tr><tr><td>

Est. deflection rate

</td><td>

The estimated percentage of your records that are addressed by the AI agent and the agentic workflows, AI agents, AI specialists, or tools it uses.

</td></tr></tbody>
</table>5.  Select a combination of sort, filter, and display options to refine the list.

    -   Select a status filter option.
    -   Type in the search box and select the **Submit search** icon \(\[Omitted image "icon-now-assist-center-search.png"\] Alt text: Submit search icon.\) to filter by search criteria.
    -   Select the filter button \(\[Omitted image "icon-now-assist-center-filter.png"\] Alt text: Filter icon.\), choose one or more filters, and select **Apply**.
    -   Select the **List layout** button \(\[Omitted image "icon-aiac-lux-list.png"\] Alt text: Grid layout icon.\)to display the opportunities in a list or **Gallery layout** \(\[Omitted image "icon-aiac-lux-gallery.png"\] Alt text: Gallery layout icon.\) to show them as stacked cards.
6.  Change the columns that appear in the list.

    1.  Select the **Personalize fields** button \(\[Omitted image "icon-aiac-lux-personalize.png"\] Alt text: Personalize columns icon.\).

        The **Personalize fields** box opens.

    2.  Customize the columns as needed.

        -   Select an option in the **Available** listto add the column to your list. Deselect an option in the **Selected** listto remove it.
        -   Drag one or more columns to a different location to change the order in which they appear in your list. Columns ordered from top to bottom in the panel appear from left to right in the list table.
        -   Select **Reset to default** to restore the column configuration before your changes.
    3.  Select **Apply**.


## What to do next

Implement an automation opportunity. For more information, see [Implement an automation opportunity \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-implement-automation-opportunity.md).

**Parent Topic:**[AI Agent Advisor in AI Admin Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/using-ai-agent-advisor-in-now-assist-center.md)

