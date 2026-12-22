---
title: Edit a work item
description: Correct or adjust the details of a work item in an Autonomous Engineer plan before the plan runs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/edit-autonomous-engineer-work-item.html
release: australia
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 2
keywords: [Autonomous Engineer, work items, edit, plan, draft, Markdown]
audience: programmer
breadcrumb: [Use, Autonomous Engineer, Agentic development on the ServiceNow AI Platform, Building applications]
category: AI-assisted application development
---

# Edit a work item

Correct or adjust the details of a work item in an Autonomous Engineer plan before the plan runs.

## Before you begin

You can rework or edit work items in plans that have not yet run, are in progress, or have already run. To create a plan, see [Use Autonomous Engineer to implement an application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/use-autonomous-engineer.md).

Role required: admin

## About this task

You can correct or adjust the details of a work item. When you change a work item, Autonomous Engineer returns it to the **Draft** state.

## Procedure

1.  Open the plan that contains the work item.

    For information about opening a plan, see [Plans in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-plans.md).

2.  Select the work item to edit.

3.  For work items in plans that are in progress or have already run, select the **Make changes** button.

    The work item status returns to the **Draft** state to enable editing.

4.  Select the field to change.

    The field changes to a text box.

    \[Omitted image "ae-edit-work-item-text-box.png"\] Alt text: Work item detail view with the Acceptance criteria text box highlighted and active for editing.

5.  Enter your changes.

    Format the content in Markdown. A work item description can contain up to 40,000 characters.

6.  Select outside the field.

    The change is saved automatically.


## Result

The work item is edited.

## What to do next

Editing a work item does not start a review of the plan. After you edit one or more work items, ask Autonomous Engineer in the chat panel to review the plan. For example, you can ask it to check that the plan is consistent and to resequence the work items. For plans that are in progress or have already run, you can select the **Submit for execution** button to have Autonomous Engineer execute the work item.

For information about work item states, see [Autonomous Engineer plan and work item states](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown). For information about managing work items while a plan runs, see [Manage work items during execution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/manage-autonomous-engineer-work-items.md).

**Parent Topic:**[Using Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-using-autonomous-engineer.md)

