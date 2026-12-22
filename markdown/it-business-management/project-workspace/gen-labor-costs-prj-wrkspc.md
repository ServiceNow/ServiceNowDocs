---
title: Generate labor costs
description: Generate labor costs for projects and sub-projects based on the attribute-based resource assignments and the financial attributes configured in the planning attributes page.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/project-workspace/gen-labor-costs-prj-wrkspc.html
release: brazil
product: Project Workspace
classification: project-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Manage financials, Project Workspace, Project Portfolio Management, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Generate labor costs

Generate labor costs for projects and sub-projects based on the attribute-based resource assignments and the financial attributes configured in the planning attributes page.

## Before you begin

When the distribution of effort for a resource assignment is adjusted without changing the total planned effort, the system recalculates labor costs. These costs align with the updated effort distribution. For example, consider a resource assignment of 100 hours distributed as 60 hours in January and 40 hours in February. Now if you swap the efforts to make 40 hours in January and 60 hours in February. Now the system automatically adjusts the labor costs so that January reflects the cost of 40 hours and February reflects the cost of 60 hours. This ensures that costs accurately correspond to the revised effort distribution.

Role required: it\_project\_manager

## Procedure

1.  Navigate to **Workspaces** &gt; **Project Workspace** and open a project.

2.  Select **Financials** from the left menu.

3.  Select **Generate labor costs** \(\[Omitted image "financials-gen-labor-costs.png"\] Alt text: Generate labor costs button.\).

4.  Select **Generate** on the Generate labor costs confirmation window.

    **Note:** Alternatively, you can [activate a scheduled job](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/scenario-planning-in-spw/labor-cost-scheduler-job-spw.md) to automatically create baselines at the required cadence.


**Parent Topic:**[Managing financials for your projects](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/using-financials-prj-wrkspc.md)

