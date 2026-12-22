---
title: Set data filter and map filter
description: Set the data and map filters to focus on the data as per your requirement.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/process-mining/map-data-filter.html
release: brazil
product: Process Mining
classification: process-mining
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Filtering project data, Analyzing and getting process insights, Use, Process Mining, Discover, AI Workflow Factory Prime, Agentic app development, Building applications]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Set data filter and map filter

Set the data and map filters to focus on the data as per your requirement.

## Before you begin

Role required: sn\_process\_mining\_analyst, sn\_process\_mining\_power\_user, or sn\_process\_mining\_admin

There are two types of filters:

-   Data filters: Data filters are always applied before map filters. They can be applied in any order and the result will not change. They are unordered. All advanced data filters, breakdown filters, variant filters, and findings are listed as data filters.
-   Map filters: Map filters are applied in chronological order, with latest at the bottom. They are ordered. All transition filters, repetition filters, View and Crop conditions are listed as map filters.

## Procedure

1.  Navigate to **Workspaces** &gt; **Process Mining Workspace**.

2.  Select a project.

3.  Select the **Analyst workbench** tab.

4.  In the filters list, you see the filters that are applied to the project.

    \[Omitted image "data-map-filter.png"\] Alt text: Data and map filters

5.  Select any filter, and select **Clear** to remove the filter.


**Parent Topic:**[Filtering project data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/filter-project.md)

