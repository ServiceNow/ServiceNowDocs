---
title: Summarize supplier performance in Source-to-Pay Workspace
description: Generate comprehensive performance summary including overall performance scores, trends, and action items by using the supplier performance summarization skill in the ServiceNow Otto for Supplier Lifecycle Operations \(SLO\) application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/summarize-supp-perf.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [Supplier Lifecycle Operations, Source-to-Pay Workspace, supplier performance, KPI Management, ServiceNow Otto, SLO, generative AI skill]
breadcrumb: [Use, ServiceNow Otto for SLO, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Summarize supplier performance in Source-to-Pay Workspace

Generate comprehensive performance summary including overall performance scores, trends, and action items by using the supplier performance summarization skill in the ServiceNow Otto for Supplier Lifecycle Operations \(SLO\) application.

## Before you begin

**Important:** Beginning with the December 2026 release, this generative AI skill is turned OFF by default.

Role required: sn\_kpi.admin, slm manager

## About this task

Use the supplier performance summarization skill to generate a performance summary for a supplier from the **KPI Management** tab of the supplier details page in Source-to-Pay Workspace. ServiceNow Otto analyzes the KPIs available for the supplier and displays the summary in the **Supplier performance summarized by ServiceNow Otto** card.

**Note:** The card appears only when the supplier performance summarization skill is active. For information about activating the skill, see [Configure ServiceNow Otto for Supplier Lifecycle Operations \(SLO\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/now-assist-slo-configuring.md).

## Procedure

1.  Navigate to **Source-to-Pay Workspace**.

2.  Select the list icon \[Omitted image "cases-list-icon.png"\] Alt text:.

3.  Navigate to **Lists** &gt; **Suppliers** and select the legal name of the supplier for which you want to generate the performance summary.

    The supplier details page is displayed.

4.  Under the **KPI management** tab, select **Summarize** to generate the performance summary with ServiceNow Otto.

5.  Review the summary details.

    A concise summary includes the overall supplier performance score, trend, performance details, historical context, and next steps. The information that is displayed is based on the KPIs available for the selected supplier.

    -   **Supplier performance score**: Latest overall supplier performance score calculated from the weighted average scores of all KPIs.
    -   **Trend**: KPI failure patterns over time, performance trends, and recurring areas of concern.
    -   **Performance details**: All failing KPIs, failing KPIs in action plans, and at-risk KPIs.
    -   **Historical context**: Number of action plans created, targets achieved, and previous focus areas.
    -   **Steps ahead**: Actions that the supplier managers must take next.

