---
title: Create a project using agentic AI
description: Create a project using agentic AI data to understand any bottlenecks and inefficiencies caused when using agentic AI in your processes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/process-mining/project-agentic-ai.html
release: brazil
product: Process Mining
classification: process-mining
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Use, Process Mining, Discover, AI Workflow Factory Prime, Agentic app development, Building applications]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Create a project using agentic AI

Create a project using agentic AI data to understand any bottlenecks and inefficiencies caused when using agentic AI in your processes.

## Before you begin

Role required: sn.aia.viewer, sn.aia.admin

You must have the agentic AI plugin installed.

## Procedure

1.  Navigate to **Workspaces** &gt; **Process Mining Workspace**.

2.  Select **Create new project** from the projects page.

    The Set objectives tab is displayed.

    \[Omitted image "agentic-proj-obj.png"\] Alt text: Agentic AI project set up

3.  Provide details on the Set objectives tab.

<table id="choicetable_j24_f5k_nzb"><thead><tr><th align="left" id="d83252e100">

Field

</th><th align="left" id="d83252e103">

Description

</th></tr></thead><tbody><tr><td id="d83252e109">

**Select type**

</td><td>

Select `Project`.

</td></tr><tr><td id="d83252e121">

**Name**

</td><td>

Provide an intuitive name for the project that you’re creating.

</td></tr><tr><td id="d83252e130">

**Short description**

</td><td>

Provide a short description for the project you’re creating.

</td></tr><tr><td id="d83252e139">

**Source Type**

</td><td>

Select `Agentic AI data` from the list.

</td></tr><tr><td id="d83252e152">

**Table**

</td><td>

This is auto-populated \(Execution Plan\).

</td></tr><tr><td id="d83252e161">

**Mark as restricted**

</td><td>

Select the check box if you want to limit project access to the owner and the users they explicitly share it with. Administrators and power users don't have access to the mined data unless the project is shared with them. Once a project is marked as restricted, only the owner can clear this field.

When you’re dealing with sensitive data and must restrict access, you can use this option.

</td></tr><tr><td id="d83252e174">

**Auto retire**

</td><td>

This field is available only if you choose the type as **Project**.

 Select the **Auto Retire** check box if you want to retire the project automatically based on inactivity for a specified number of days \(Default: 90 days\).

 If you don’t change the retired status within the specified days, the mined versions are permanently deleted. However, the project definition isn’t deleted. You can opt out of auto retirement by clearing this check box.

 The default value of 90 days can be changed by the administrator in the System Properties. For more information see, [Data cleanup properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/data-cleanup.md).

 **Note:** If a project has been automatically retired, you can remine it directly. Remining a retired project automatically sets its state to Draft if the project wasn't shared earlier, or to Published if it was shared. Previously, you had to open the project and manually change its state to Draft or Published before you could remine it.

</td></tr><tr><td id="d83252e214">

**Add a KPI dashboard**

</td><td>

Select the check box if you want to add a KPI dashboard. You must then select a dashboard. If you want to create a dashboard, select the **New Dashboard** button. It automatically takes you to the Performance Analytics workspace.

</td></tr><tr><td id="d83252e229">

**Quick start**

</td><td>

The template for agentic AI project is auto-selected.

</td></tr></tbody>
</table>4.  Select **Create project**.

    A dialog box is displayed asking your confirmation to proceed with the template. Select **Yes**.

    You will be taken to the **Review and mine** tab.

    **Note:** You can go to any of the tabs and edit any information you want. No improvement opportunities are added by default. You can add if required. The touchpoint and idle-time metrics are grayed out for agentic AI projects.

    After you mine your project, you can't use the some analysis such as root cause analysis, work notes analysis, and clustering. Task Mining is also not available for agentic AI projects.

    \[Omitted image "agentic-ai-project.png"\] Alt text: Agentic AI project


**Parent Topic:**[Using Process Mining](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/use-process-mining.md)

