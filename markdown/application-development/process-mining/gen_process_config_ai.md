---
title: Generate process configuration with AI
description: Use AI to generate a suggestion for the process configuration fields for a table, instead of selecting each field manually.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/process-mining/gen\_process\_config\_ai.html
release: brazil
product: Process Mining
classification: process-mining
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [process mining, process configuration, ai, now assist]
breadcrumb: [Creating process configuration, Use, Process Mining, Discover, AI Workflow Factory Prime, Agentic app development, Building applications]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Generate process configuration with AI

Use AI to generate a suggestion for the process configuration fields for a table, instead of selecting each field manually.

## Before you begin

The following skills must be activated:

-   Generate process configuration skill: For more information, see [Generate process configuration using AI skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/activate-pro-config-skill.md).
-   Generate state responsibility mapping skill: For more information, see [Generate state responsibility mapping using AI skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/activate-gen-state-resp.md).

**Note:** These skills are turned ON by default if the subscription is available.

Role required: sn\_process\_mining\_power\_user or sn\_process\_mining\_admin

## About this task

AI generation analyzes your table's fields and how frequently they change. It then suggests which fields to use for your control flow \(state\), team, and agent definitions, along with suggested breakdown, transition work notes, clustering, and root-cause-analysis fields.

## Procedure

1.  Navigate to **Workspaces** &gt; **Process Mining Workspace**.

2.  On the left of the page, select the Process configurations icon \(\[Omitted image "icon-process-config.png"\] Alt text: Process configuration builder\).

3.  Select **Create New**.

    The New process configuration dialog box is displayed.

    \[Omitted image "new-pr-config.png"\] Alt text: New process configuration dialog box

4.  Select a table.

5.  Select **Generate configuration** from the header.

    \[Omitted image "gen-process-config-ai-1.png"\] Alt text: Generate configuration button

    A loading indicator appears while suggestions are generated.

6.  Review the suggested fields in the dialog box that appears.

    \[Omitted image "gen-process-config-ai-2.png"\] Alt text: Review configuration

    If a field already has an existing value, it's shown alongside the suggestion in an **Existing value** column so you can compare before deciding.

    **Note:** Selecting an alternative Control flow value clears any existing Kanban mapping.

7.  Select or deselect the fields you want to apply, then select **Confirm**.

    The process configuration is displayed with all the selected values.

8.  On the Process details tab, select **Map state responsibilities** under State definition.

    The mapping is created by AI, make updates as required.


## Result

The fields you confirmed are applied to your process configuration.

**Parent Topic:**[Creating process configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/creating-process-config.md)

