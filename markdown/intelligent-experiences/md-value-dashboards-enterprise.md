---
title: Value dashboards
description: The Value dashboard provides real-time visibility into the productivity gains and financial returns delivered by your Control Tower agents. Track hours saved, cost savings, net returns, and system performance to measure ROI and demonstrate AI investment impact.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/md-value-dashboards-enterprise.html
release: brazil
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 6
breadcrumb: [Dashboards, Explore, Measure AI systems, Measure AI systems, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Value dashboards

The Value dashboard provides real-time visibility into the productivity gains and financial returns delivered by your Control Tower agents. Track hours saved, cost savings, net returns, and system performance to measure ROI and demonstrate AI investment impact.

The Value dashboard aggregates metrics across all deployed AI agents and systems, enabling you to understand the business impact of your Control Tower implementation. Use this dashboard to track productivity improvements, monitor financial returns, compare agent performance, and communicate value to stakeholders.

To view the Value dashboard on Control Tower, navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Insights** &gt; **Value**.\[Omitted image "aict-value-dashboard.png"\] Alt text: View the Value dashboard and the different value metrics.

**Note:** All metrics on the Value dashboard default to the last 30 days. Use the time period selector in the top-right corner to adjust the date range and view metrics for different time periods \(for example, last 7 days, last 90 days, or a custom range\).

## Productivity gains

The Productivity gains section displays the total hours and the money saved across all AI systems during the selected time period. This metric represents direct productivity improvements delivered by AI agents through:

-   **Hours saved**

    Total agent-hours of work eliminated or accelerated through AI automation. The trend line shows how hours saved has changed over time, with percentage comparison to the previous period.

-   **Money saved**

    Monetary value of the productivity gains, calculated in dollar terms. This metric helps translate productivity improvements into business-relevant financial impact.


Both these metrics include trend lines showing daily fluctuations and a percentage comparison badge indicating whether productivity is increasing or decreasing relative to the previous period.

In the Productivity Gains section, select the right navigation arrow to access the AI System Productivity Gains page. Here, you will find a list of AI systems along with their productivity gains displayed in both hours and currency.

To change the time period, select the calendar drop-down menu, select the desired time period, and then select **Apply**.

## Value breakdown by AI system

The Value breakdown by AI system section lists the top-performing AI agents and their individual productivity contributions, ranked by hours saved.

For each agent, the dashboard displays:

-   Agent name
-   Hours saved by that agent or USD saved by the agent

    **Note:** You can view the value breakdown either by hours or USD using the drop-down.

-   Percentage change compared to the previous period

This breakdown helps you identify which agents deliver the most value, prioritize optimization efforts, and allocate resources toward the highest-impact use cases.

## Net AI returns

The Net AI returns section shows the net financial return from AI consumption after deducting costs. This metric represents the true ROI of your AI investment.

The Net AI return displays:

-   Money saved minus Total AI cost
-   Percentage change relative to the previous period
-   A trend line about how the net returns have evolved over time

Use this metric to demonstrate business value and justify continued investment in Control Tower capabilities.

## Usage by user and department page

The Usage by user and department section shows a detailed breakdown of AI costs and adoption across users and departments in your organization. To open the page, select the external link icon on the Usage by user and department card on the Value dashboard. The section currently supports ServiceNow and Anthropic AI systems.

The dashboard displays:

-   **Filters and actions**

    Date range: The period for all data on the page. The default is the last 30 days.

    Sync records: Retrieves the latest usage records.

    Vendor: Shows data for the selected vendor or all supported vendors.

    AI systems: Shows data for all AI systems combined.

-   **Totals for selected AI systems**

    The summary metrics reflect the selected vendor, AI systems, and date range:

    Assists consumed: The total number of assists used.

    Tokens consumed: The total number of tokens used.

    Total cost: The total cost attributed to users.

    Total users: The number of users who consumed AI.

    Departments: The number of departments those users belong to.

-   **Breakdown tables**

    The By department tab lists each department with these columns: usage, assists consumed, tokens consumed, cost, and total users. The By user tab shows the same breakdown for individual users. In both tabs, you can search, filter, and sort the table.

    The By user tab shows per-user usage and cost with anonymous IDs by default. Your administrator can show real user details instead, or hide the tab, to match your organization's privacy requirements. For more information, see [User identity display in usage reporting](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mv-user-identity-display.md).


## Total AI cost

The Total AI cost section displays the total usage cost across all AI systems, measured in assists and tokens \(Enterprise AI\). This metric reflects the investment required to generate the value shown on the dashboard.

-   The aggregated cost across all deployed AI systems
-   Percentage change relative to the previous period
-   A bar chart showing daily cost distribution, broken down by Assist and Tokens displayed with legends.

Monitor this metric to optimize AI spending and understand the cost-to-value ratio of your deployment.

View the AI cost overview and the AI cost breakdown by selecting the external link icon on the Total AI cost section. On the Total AI cost value page, you will see:

-   The AI cost overview trend with AI total cost in USD vs the selected time period \(to change the time period, select the calendar drop-down, choose the time period, and select **Apply**\).

    **Note:** You can view this data for all vendors or a selected vendor.

-   The AI cost breakdown data for only those AI systems and vendors whose token consumption is captured via integrations or manual cost configuration.

## AI system usage

The AI system usage section provides insights into how your AI systems are being consumed across the organization through:

-   **Productivity gains by vendor**

    The Productivity gains by vendor visualization shows how the value is distributed across different AI vendors \(for example, ServiceNow, Microsoft, Amazon\). The donut chart helps you understand which vendor platforms contribute the most to your overall value delivery.

-   **Persona mix**

    The Persona mix section indicates which user personas are driving the most value from your Control Tower. This metric shows what percentage of your AI systems serve fulfiller personas or other user types.

    The persona mix helps target adoption efforts, identify the under-served user groups, and prioritize agent development for high-value personas.

-   **Model performance**

    The Model performance section indicates the AI model types powering your Control Tower systems. For example, this metric flags whether all your AI systems are using agentic AI models or if you're using a mix of model types.

    Use this insight to verify consistency in AI capabilities and plan upgrades to newer, higher-performing models.

-   **Platform spread**

    The Platform spread section shows which platforms are running your AI systems. For example, this metric displays what percentage of your AI runs on ServiceNow, Microsoft, Amazon or other platforms.

    Monitor platform spread to understand vendor dependencies, plan multi-vendor strategies, and optimize for platform consolidation if needed.


You can view the overall AI system usage displayed agent-wise. This includes details such as persona, deployed date, and actions. It also provides information on the average user using the agent and productivity gains. Furthermore, the report includes the AI system type, vendor, and total AI usage. You can use the time period selector in the top-right corner to adjust the date range and view metrics for different time periods.

To understand more about the value insights from the ServiceNow AI value dashboard, see [ServiceNow AI Value dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/md-servicenow-ai-value-dashboard.md).

