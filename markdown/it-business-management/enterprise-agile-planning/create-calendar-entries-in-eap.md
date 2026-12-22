---
title: Create calendar entries for iterations in EAP
description: Optionally, define timelines for planning calendars centrally so that the teams can create their own iterations in the Backlog and Planning Board of Enterprise Agile Planning.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/enterprise-agile-planning/create-calendar-entries-in-eap.html
release: brazil
product: Enterprise Agile Planning
classification: enterprise-agile-planning
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 3
breadcrumb: [Configure, Enterprise Agile Planning, Strategic Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create calendar entries for iterations in EAP

Optionally, define timelines for planning calendars centrally so that the teams can create their own iterations in the Backlog and Planning Board of Enterprise Agile Planning.

## Before you begin

Roles required: sn\_apw\_advanced.eap\_scrum\_master, sn\_apw\_advanced.eap\_admin

## About this task

This task is explained using Planning Interval \(PI\) and Sprint as an example. These are the calendars available by default in the workspace and PI is set as the parent for Sprint.

The **Create child entries on Sprint** option appears only when another calendar lists the calendar that you're adding an entry to as its parent. Sprint has no child calendar, so its entries don't show the option.

By the end of this task, you define the timeline for a PI and its child Sprints. The EAP teams can then create their own team-specific PIs and Sprints, within this defined timeline, in a naming convention of their choice.

From EAP version 4.17.0, teams don't need predefined calendar entries. An EAP scrum master creates Planning Intervals and Sprints directly from the Backlog by entering the dates, and the calendar entries are created in the background. Define calendar entries in advance only if you have a specific requirement to manage iteration timelines from a central place. For more information, see [Creating iterations for teams in EAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/enterprise-agile-planning/simplified-iteration-creation-in-eap.md).

**Note:** You can create PIs in a naming convention of your choice, but the Sprint names are predefined. After creating Sprints for the PI, you can manually update their names per your preference.

## Procedure

1.  Navigate to **Workspaces** &gt; **Strategic Planning Workspace**.

2.  From the **Settings** menu, select **Enterprise Agile Planning** &gt; **Planning calendars**.

3.  Select **Planning Interval** to create entries for it.

4.  Select **New calendar entry**.

5.  On the form, fill in the name of the entry, and the start and end dates for the planning interval.

    For example, you’re creating a PI for 01 January 2024 to 31 March 2024.

6.  Create calendar entries for the Sprint calendar based on the PI start and end dates.

    1.  Select **Create child entries on Sprint**.

        If this option doesn't appear, open the Sprint calendar and set its **Parent** field to **Planning Interval**. For more information, see [Create a planning calendar in EAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/enterprise-agile-planning/create-planning-calendar-type-in-eap.md).

    2.  In the **Number of child entries \(Sprint\)** field, enter the number of sprints you want to create for this PI.

    3.  In the **Sprint length \(days\)** field, enter the number of days your Sprint is made of.

    For the PI that spans from 01 January 2024 to 31 March 2024, you can create 6 Sprints with a length of 14 days each.

    \[Omitted image "eap-new-calendar-entry.png"\] Alt text: New Planning Interval Calendar entry.

7.  Select **Create**.


## Result

A PI and its child sprints are created with the timelines that you defined. The EAP teams can create their own PI and Sprint iterations with their own naming convention.

## Example

PI 1 is created for 2024-01-01 to 2024-03-31. Within this PI, child six Sprints are created, each with a length of 14 days.

\[Omitted image "eap-pi-and-sprint.png"\] Alt text: PI1 and its child Sprints.

Under the Digital Banking portfolio, the teams create their own ARTs and Sprints as follows:

-   Payment Analytics ART creates two PIs: **Digi bank ST2 ART1 PI1** and **Digi bank ST2 ART1 PI2**.
-   The Agile Teams PAT Team 1 and PAT Team 2 create sprints within these PIs:
    -   PAT Team 1 creates **PAT 1 Sprint 1**, **PAT 1 Sprint 2**, and so on.
    -   PAT Team 2 creates **PAT 2 Sprint 1**, **PAT 2 Sprint 2**, and so on.

If the **Parent** field of the Sprint calendar is empty, no calendar has Planning Interval as its parent. The **New calendar entry** form for PI 1 then shows only the name, start date, and end date.

In that case, create the PI first. Then open the Sprint calendar and create each Sprint entry separately, with dates that fall within the PI.

The teams can use these PIs and Sprints to schedule their work.

\[Omitted image "eap-teams-sprints.png"\] Alt text: Team-specific sprints in EAP Backlog.

