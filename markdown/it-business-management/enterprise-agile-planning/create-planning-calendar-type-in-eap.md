---
title: Create a planning calendar in EAP
description: Create any additional planning calendars that you use in your organization, such as Release, so that you can plan and track work in the calendar of your choice.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/enterprise-agile-planning/create-planning-calendar-type-in-eap.html
release: brazil
product: Enterprise Agile Planning
classification: enterprise-agile-planning
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Enterprise Agile Planning, Strategic Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create a planning calendar in EAP

Create any additional planning calendars that you use in your organization, such as Release, so that you can plan and track work in the calendar of your choice.

## Before you begin

Role required: sn\_apw\_advanced.eap\_admin

## About this task

Sprint and Planning Interval are the two planning calendars available by default. To create a different planning calendar, create one from the EAP Settings menu.

**Warning:**

Deleting a planning calendar also deletes its calendar entries and the iterations linked to those entries.

The deletion clears the **Planning calendar** selection in every configuration that uses the calendar. Until you select a calendar again, the **Enterprise agile iterations** list doesn't appear on Agile Release Train and Agile Team records. For more information, see [Create or update a configuration in EAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/enterprise-agile-planning/create-eap-configuration.md).

## Procedure

1.  Navigate to **Workspaces** &gt; **Strategic Planning Workspace**.

2.  From the **Settings** menu, select **Enterprise Agile Planning** &gt; **Planning calendars**.

3.  Select **New**.

4.  On the form, fill in the fields.

<table id="table_jcs_brr_d1c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Unique name for the calendar.

</td></tr><tr><td>

Label

</td><td>

Label of how this calendar shows up in the EAP application.

</td></tr><tr><td>

Plural label

</td><td>

plural form of this calendar's label.

</td></tr><tr><td>

Iteration type

</td><td>

Type that this calendar belongs to. Select one from **Planning Interval** and **Sprint**.

</td></tr><tr><td>

Parent

</td><td>

Parent calendar for this calendar.For example, Planning Interval is the parent for Sprint.

For a Sprint calendar that Agile Teams under an Agile Release Train \(ART\) use, set **Parent** to the Planning Interval calendar of that ART.

If **Parent** is empty, the system can't link new Sprints to a Planning Interval, and Sprint creation fails with the error "parent iteration does not exist."

</td></tr><tr><td>

Description

</td><td>

A brief description of the calendar, its use case, and other details.

</td></tr></tbody>
</table>5.  Select **Save**.


## What to do next

Create entries for the newly created calendar. See [Create calendar entries for iterations in EAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/enterprise-agile-planning/create-calendar-entries-in-eap.md).

