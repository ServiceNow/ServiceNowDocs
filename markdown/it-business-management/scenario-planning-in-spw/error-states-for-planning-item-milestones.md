---
title: Item milestone errors in Strategic Planning Workspace
description: Learn about the scenarios when the planning item milestones on the portfolio plan roadmap or free-form roadmap can be in an error state in Strategic Planning Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/scenario-planning-in-spw/error-states-for-planning-item-milestones.html
release: australia
product: Scenario Planning in SPW
classification: scenario-planning-in-spw
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Reference, Portfolio Planning in Strategic Planning Workspace, Strategic Planning, Strategic Portfolio Management]
---

# Item milestone errors in Strategic Planning Workspace

Learn about the scenarios when the planning item milestones on the portfolio plan roadmap or free-form roadmap can be in an error state in Strategic Planning Workspace.

An item milestone can fall out of the approved start or end dates of the item when you reschedule the existing planning item.

When you reschedule a planning item on the roadmap, the due dates of its milestones don’t change. So, if the due date of a milestone is falls outside the item’s date range, the indicator for that out-of-range milestone is hidden and moved to an error state. Indicators for milestones that are still within the item's date range are visible.\[Omitted image "milestone-out-of-range.gif"\] Alt text: Milestone out of item's date range.

The milestones that are out of sync with the item's schedule can be viewed from the Milestones tab on the side panel. From the side panel, you can edit and adjust the due date of the milestone to reflect the change of plans. See [Update roadmap item milestones](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/scenario-planning-in-spw/manage-planning-item-milestones.md).\[Omitted image "milestone-out-of-range.gif"\] Alt text: Item milestone out of date range.

**Note:** You can’t update a project milestone from the roadmap view. Updating project milestones may impact the associated cost and resource plans of the project. So, it’s recommended to update project milestones using Project Workspace in Project Portfolio Management \(PPM\).

## Milestones from integrations

Milestones that come in through an integration must also meet the date range condition. If a milestone's due date falls outside the approved start and end dates of its project, the milestone isn't created in the planning item. Instead, the Integrations Errors tab records the Restrict planning item milestone business rule.

Changing the approved start or end date of a project doesn't update existing milestone dates. Update those milestones in Project Workspace so they fall within the approved range, then run the import again.

**Parent Topic:**[Strategic Planning Workspace reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/scenario-planning-in-spw/alignment-planner-workspace-reference.md)

**Related topics**  


[Add dependencies for roadmap items](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/scenario-planning-in-spw/create-planning-item-dependencies-in-a-roadmap.md)

[Update roadmap item dependencies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/scenario-planning-in-spw/manage-planning-item-dependencies-apw.md)

[Dependencies display on the roadmap in Strategic Planning Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/scenario-planning-in-spw/customizing-dependencies-display-on-roadmap.md)

