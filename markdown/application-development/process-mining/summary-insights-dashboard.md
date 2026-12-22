---
title: Summary and insights page
description: The Summary and insights page enables you to view opportunities for optimizing your process. Access the page from a Process Mining project.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/process-mining/summary-insights-dashboard.html
release: brazil
product: Process Mining
classification: process-mining
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Details page, Workspace, Explore, Process Mining, Discover, AI Workflow Factory Prime, Agentic app development, Building applications]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Summary and insights page

The Summary and insights page enables you to view opportunities for optimizing your process. Access the page from a Process Mining project.

You can view the Process overview dashboard where you see some initial information about your mined data. This is showcased in two graphs:

-   Time series graph: Trendline to show the average time taken for completion of records over time.
-   Histogram: Distribution of records by the time taken to reach the process end.

\[Omitted image "proj-metrics.png"\] Alt text: Process overview

**Average time to completion of records over time**: This chart shows how many records finished in each period and how long they took on average. It uses the same project data as the rest of the Summary and insights page, so it needs no extra configuration.

**How to read the chart**

-   Blue bars: The number of records. Read them against the vertical axis on the right.
-   Purple line: The average time taken to reach process end. Read it against the vertical axis on the left.
-   Horizontal axis: The process end date. Each point reflects only the records that completed in that period.

**What to look for**

-   Sharp rises in the line: The line shows an average, so a few long-running records can raise it sharply in the month they close, even when few records completed that month.
-   Broad slowdown or a few outliers: Compare the line with the bars, and with the Distribution of records by time to completion chart, to tell the two apart.

**Note:** The most recent period is usually incomplete, so its values may not be representative until more records close.

## Improvement opportunities overview

On the Summary and insights page, see the Improvement opportunities overview. Here you find an overview of project-related statistics that are generated on the project.

\[Omitted image "improve-opp.png"\] Alt text: Improvement opportunities

## Variation Analysis

On the Summary and insights page, you can also see the variation analysis of your data.

Variation analysis enables you to compare different variants of a mined project and view the analysis of a selected variant.

\[Omitted image "variation-analysis-sum.png"\] Alt text: Variation Analysis from Summary and insights page

-   Filter the routes using the filter icon.
-   Sort the results using the **Sort by** list.
-   Select **View process analysis** to view the graph for the selected variant in Analyst workbench.

## Opportunities

In the Opportunities section, you can view a list of rule-based and automated improvement opportunities associated with the project.

\[Omitted image "action-find.png"\] Alt text: Improvement Opportunities

You can view the following details:

-   Improvement opportunities that are new, under review, and archived.
-   List of improvement opportunities associated with the project with all the details.
-   Select \[Omitted image "details-finding.png"\] Alt text: finding details beside the title to see the details about the Improvement opportunities.
-   Select the list beside **View in Workbench** to get more options.

    -   The states, New, Under review, and Archived, are available to track your progress taken on the improvement opportunities listed there. Any new improvement opportunity on which no work is done is in the New state. If an action is taken, then the improvement opportunity is moved to Under review. If some action has been taken in the background, you can manually set the improvement opportunity to Under review. If something is not relevant anymore, you can archive it. However, if an improvement opportunity is in the Archived state, you can only move it to New. Also, when you add a note, CIM, or Automation request to an improvement opportunity that is in the New state. Then, the improvement opportunity automatically moves to Under review.
    -   You can start any investigative actions, such as running a root cause analysis.
    -   You can also add a note, create a CIM, or create an automation request.
    -   You can also edit the improvement opportunity by selecting **Edit definition**.
-   Select \[Omitted image "show-hide-find.png"\] Alt text: Show/hide icon to hide or show columns.
-   Select \[Omitted image "order-by-find.png"\] Alt text: Sort to sort the columns.
-   Select \[Omitted image "filter-finding.png"\] Alt text: Filter to filter the list of improvement opportunities.
-   Select the **Card view** toggle to view the improvement opportunities in card view.

## Integration with Performance Analytics dashboards

Integrate Performance Analytics dashboards to include the KPIs and visualizations you want to see. Using the dashboard builder, you can create your own dashboards with custom widgets/KPIs specifically for your project. These dashboards can be linked at the project or process configuration level.

**Parent Topic:**[Process details page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/project-view-screen.md)

