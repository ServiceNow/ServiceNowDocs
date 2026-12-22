---
title: Analyze your staff alignment using Demand Forecast
description: Use Demand Forecast to plan the number of staff members that you require so that you have enough agents to do the job.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/workforce-optimization-for-it-service-management/analyze-staffing-demand-forecast-wfo-itsm.html
release: brazil
product: Workforce Optimization for IT Service Management
classification: workforce-optimization-for-it-service-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Scheduling your teams' work, Scheduling, Workforce Optimization for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Analyze your staff alignment using Demand Forecast

Use Demand Forecast to plan the number of staff members that you require so that you have enough agents to do the job.

## Before you begin

**Important:** Starting with the Brazil release, Workforce Optimization for ITSM is being prepared for future deprecation. It will be hidden and no longer installed on new instances but will continue to be supported. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support Knowledge Base.

Role required: sn\_agent\_forecast.user

## About this task

Using Demand Forecast, you can:

-   Monitor agent or team shift coverage for any day or week.
-   Analyze if you are overstaffed, understaffed, perfectly staffed, or not aligned well with your staffing needs.
-   Adjust your staff alignment depending on the coverage that you need and the schedule of your teams.
-   Analyze your staff alignment as you are creating a schedule.
-   You can analyze the agent coverage you have and the actual demand for the number of agents based on assignment groups and work shifts in a day.

## Procedure

1.  Navigate to **All** &gt; **Workforce Optimization for ITSM** &gt; **Manager Workspace**.

2.  Click the Schedule icon \( \[Omitted image "schedule-icon.png"\] Alt text: Schedule icon\).

3.  Click the **Team Calendar** tab.

4.  Analyze your staff alignment for each shift.

    You can click the filter icon and select the assignment groups and shift plans for which you want to view the staff alignment.

<table id="choicetable_pwx_2tw_nnb"><thead><tr><th align="left" id="d87892e142">

To analyze staff alignment

</th><th align="left" id="d87892e145">

Do the following

</th></tr></thead><tbody><tr><td id="d87892e151">

**For each day**

</td><td>

Select **Day** from the list.The Total coverage/demand row displays the number of agents that cover each shift in a day. It also shows the demand for the number of agents that you forecast to work for that day.

 For example, 24/20 shows the following:

-   You have 24 agents scheduled for all shifts for that day.
-   The agent demand forecast for that day is 20.
You can also view the number of agents you have and the demand for every hour for each group. The current agent coverage and the demand is highlighted as follows:

|Highlight color for each day for a group|Description|
|----------------------------------------|-----------|
|Green|The number of agents you have scheduled for that hour and demand for that hour are an exact match—your staffing needs are perfectly aligned.|
|Yellow|The number of agents you have scheduled are more than the demand you have for that hour.|
|Red|The number of agents you have scheduled are less than the demand you have for that hour.|

</td></tr><tr><td id="d87892e229">

**For a given week**

</td><td>

1.  Select **Week** from the list.

The Total coverage/demand row has indicators for the staff alignment.

    |If the row displays|Then|
    |-------------------|----|
    |An arrow that points downwards|The predicted forecast is lower than the number of agents that you need for that day.|
    |An arrow that points upwards|The predicted forecast is higher than the number of agents you need for that day.|
    |A checkmark|The perfect alignment of the predicted forecast and the required number of agents.|

2.  Click any of the indications that are displayed in the Total coverage/demand row to analyze further details about the forecast.
 You can also view the coverage and demand for every hour for each group.

</td></tr></tbody>
</table>    The following image shows an example of the staffing alignment in a Week view. The misaligned staffing indicator in the pop-up window shows that the forecast manager has scheduled four agents for each shift but more agents are needed to cover the shifts.\[Omitted image "demand-forecast-rome.gif"\] Alt text: Demand Forecast


**Parent Topic:**[Scheduling your teams' work in Workforce Optimization for ITSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/workforce-optimization-for-it-service-management/scheduling-configurable-workforce-optimization-itsm.md)

