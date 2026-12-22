---
title: Delete demands
description: Delete a demand to remove it and all related data from Next Experience for Demand Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/strategic-planning/delete-demands-spw-dw.html
release: brazil
product: Strategic Planning
classification: strategic-planning
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Manage demands, Use, Next Experience for Demand Management in Strategic Planning, Strategic Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Delete demands

Delete a demand to remove it and all related data from Next Experience for Demand Management.

## Before you begin

Role required: it\_demand\_user or it\_demand\_manager

Users with these roles can delete demands in the Draft or Incomplete state.

Only users with the it\_demand\_manager role can delete a demand that has risks, decisions, or resource plans.

A demand that has classicassessment results can't be deleted, regardless of role.

## About this task

Deleting a demand removes all related data, including risks, demand tasks, requirements, decisions, and resource plans. Stakeholders remain in the Stakeholder Register \[dmn\_stakeholders\_register\] table.

Any open assessments for the demand, classic or smart, are cancelled. For more information, see [Assess demands with smart assessments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/strategic-planning/smart-assessments-overview.md).

If a project has already been created from a demand, its reference is removed from the project along with the data related to the demand.

## Procedure

1.  Navigate to **Workspaces** &gt; **Strategic Planning Workspace**.

2.  Select the Demands icon \[Omitted image "demands-icon.png"\].

3.  Open a demand from the **List** page.

4.  Select **Details** from the navigation menu.

5.  Select the **More Actions** option.

6.  Select the More Actions icon \[Omitted image "more-actions-icon.png"\] Alt text: and select **Delete**.

7.  Select **OK**.


