---
title: Create a demand
description: Create demands to capture the strategic and operational requirements and centralize information for stakeholder assessment and prioritization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/strategic-planning/create-demand-from-dw.html
release: australia
product: Strategic Planning
classification: strategic-planning
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Manage demands, Use, Next Experience for Demand Management in Strategic Planning, Strategic Planning, Strategic Portfolio Management]
---

# Create a demand

Create demands to capture the strategic and operational requirements and centralize information for stakeholder assessment and prioritization.

## Before you begin

Role required: it\_demand\_manager, it\_demand\_user, or sn\_ppm\_read

## About this task

\[Omitted video\] Description: This video shows how to create a demand in the Strategic Planning Workspace.

By default, a new demand opens in its **Details** page. If you want your demands to land on a different page on creation, the related system property can be modified. See [Configure the landing page for created demand records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/configure-demand-record-landing-page-dw.md).

## Procedure

1.  Navigate to **Workspaces** &gt; **Strategic Planning Workspace**.

2.  Select the Demands icon \[Omitted image "demands-icon.png"\].

3.  Select **New**.

4.  On the Demand form, fill in the fields.

<table id="table_z3j_l11_h3c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the demand. This field is required.

</td></tr><tr><td>

Demand experience

</td><td>

Demand experience to associate with this demand, which determines the demand's form view, the modules shown, and any dynamic attributes available. This is an optional field. If no value is selected in this field, the demand is displayed with the default form view and all modules. After a demand experience is set on a demand, it can't be changed or cleared.

</td></tr><tr><td>

Category

</td><td>

Category of the demand.The available values are:

-   Strategic: For demands for plans, such as projects or stories. These demands go through strategic evaluation and prioritization regardless of scope, from large initiatives, such as a project or epic, to smaller, well-defined changes, such as a story.
-   Operational: For demands for operational work, such as changes or defects. These demands address business-as-usual work that doesn't require strategic evaluation or prioritization.


</td></tr><tr><td>

Type

</td><td>

The **Category** field selection determines the selections available in the **Type** field. If you change the category, the **Type** field is cleared, and you must select a type again.-   The following demand types are available if the demand category is Strategic:
    -   Enhancement
    -   Project
    -   Epic
    -   Story
    -   EAP Epic
    -   EAP Feature
    -   EAP Capability
    -   No Conversion
-   The following demand types are available if the category is Operational:
    -   Change
    -   Defect
    -   No Conversion
The availability of these choices are also defined by the plugins installed in your instance. For more information, see [Demand details form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/demand-form-dw.md).

</td></tr><tr><td>

Description

</td><td>

Description of the demand.

</td></tr><tr><td>

Planned start date

</td><td>

The preliminary or estimated date when the work is initially planned to begin.

</td></tr><tr><td>

Planned end date

</td><td>

The preliminary or estimated date when the planned work is expected to be completed.

</td></tr></tbody>
</table>5.  Select **Create**.

    The created demand opens in the **Details** page.

    \[Omitted image "demand-details-landing.png"\] Alt text: Demand opens in the Details page.

6.  Select **Governed** field using the Governed change list to set a risk regime for the project which is converted from this demand.

    Marking a demand as **Governed** triggers a risk assessment when converted to a planning item or a project. This helps the managers to weigh in the risks for project execution. For more information on governance, see [Enterprise Change Governance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/spm-enterprise-change-governance-landing-page.md)


## What to do next

Review and refine the demand details and progress the demand. See [Update demand details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/update-the-demand-details-from-dw.md).

**Related topics**  


[Add dynamic attributes to a demand](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/add-dynamic-attributes-to-a-demand-dw.md)

