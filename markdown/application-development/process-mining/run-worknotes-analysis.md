---
title: Run transition work notes analysis
description: Generate a transition work notes analysis on a transition.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/process-mining/run-worknotes-analysis.html
release: brazil
product: Process Mining
classification: process-mining
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Use, ServiceNow Otto for Process Mining, Use, Process Mining, Discover, AI Workflow Factory Prime, Agentic app development, Building applications]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Run transition work notes analysis

Generate a transition work notes analysis on a transition.

## Before you begin

Role required: sn\_process\_mining\_analyst, sn\_process\_mining\_power\_user, or sn\_process\_mining\_admin

**Note:** Transition work notes with more than 5 words and fewer than 100 words are considered for the analysis.

You can use AI for work notes analysis even with 5-50 eligible work notes. If there are less than 25 eligible work notes, the system will not run clustering, but will put all the work notes into one LLM call, otherwise clustering will be performed before calling the LLM.

## Procedure

1.  Navigate to **All** &gt; **Workspaces** &gt; **Process Mining Workspace**.

2.  From the list of projects, select a project.

3.  Select any transition or node on the Analyst workbench.

    A window is displayed with all the details.

    \[Omitted image "na-worknotes.png"\] Alt text: Work notes analysis

4.  From the **Investigate** section, select **Work notes analysis**.

    A scheduled task starts.

5.  After the scheduled task is complete, select **View result**.

    The result is displayed.

    \[Omitted image "na-worknotes-result.png"\] Alt text: Work notes analysis result using ServiceNow Otto

    Use the thumbs up and thumbs down icons to provide feedback for the result that you have received.


**Parent Topic:**[Using ServiceNow Otto for Process Mining](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/use-na-process-mining.md)

