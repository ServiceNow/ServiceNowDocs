---
title: Data migrated from a demand to a created project
description: Data fields are migrated from a demand to a project when the project is created from the demand.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/strategic-planning/data-migrated-from-demand-to-project-dw.html
release: brazil
product: Strategic Planning
classification: strategic-planning
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Data migrated from demands to created entities, Reference, Next Experience for Demand Management in Strategic Planning, Strategic Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Data migrated from a demand to a created project

Data fields are migrated from a demand to a project when the project is created from the demand.

<table id="table_ujx_fxg_vfc"><thead><tr><th>

Field type

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Demand

</td><td>

The following demand fields are migrated to a project:-   Description
-   Business case
-   Investment Class
-   Investment Type
-   Risk of performing
-   Risk of not performing
-   Enablers
-   Barriers
-   In scope
-   Out of scope
-   Assumptions
-   Business Unit
-   Department
-   Impacted Business Units
-   Business Capabilities
-   Priority
-   Impact
-   Rate Model
-   Short description
-   Program
-   Portfolio
-   Domain
-   Financial benefit
-   Model ID
-   Software Model
-   Goals
-   Strategies
-   Impacted Business Applications
-   Configuration item
-   Company
-   Urgency
-   Project Manager
-   Project currency
-   Project calculation

</td></tr><tr><td>

Resource plans

</td><td>

If Resource Management is installed, the resource plans and resource allocations of the demand are migrated to the project. This is done by updating the task reference from the demand to the project.

</td></tr><tr><td>

Resource assignments

</td><td>

Resource assignments are migrated to a project by updating the task and planning item, if applicable, reference from the demand to the project.

 The start and end dates of the resource assignments are retained. The **Offset** of each assignment is the number of days between the start date of the task and the start date of the assignment. The offset is recalculated based on the project schedule. A demand does not have a schedule, so all days, including weekends, are counted in the offset. For a project, the offset for the associated resource assignments is calculated based on the working days defined in the project schedule. For more information about project schedules, see [Project scheduling in Project Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-management/project-scheduling.md).

 If actual hours are captured on a resource assignment, its offset is not recalculated, and a warning is added to the resource plan logs.

</td></tr><tr><td>

Requirements

</td><td>

The requirements of the demand are copied to the project as new requirements, with new numbers and their attachments. The original requirements remain on the demand.

</td></tr><tr><td>

Financial records

</td><td>

If PPM Standard is active, financial records such as cost plans and breakdowns, benefit plans and breakdowns, project funding, and demand budgets are migrated to a project. This process updates the task reference from demand to project.

</td></tr><tr><td>

Financial values

</td><td>

If PPM Standard is active, the Discount Rate %, Net present value, Internal rate of return %, Capital expense, Operating expense, and Total planned cost of the demand are copied to the project.

</td></tr><tr><td>

Baselines

</td><td>

If PPM Standard is active, a system-generated baseline of the demand is created before the conversion, and a financial baseline of the project is created after it.

</td></tr><tr><td>

Investment

</td><td>

If Financials Core or Investment funding for PPM Legacy is active and projects are set up as funding entities, the investment of the demand is moved to the project and renamed for the project. If the demand has no investment, a new investment is created for the project.

</td></tr><tr><td>

RIDAC

</td><td>

RIDAC entities are migrated to a project by updating the task reference from demand to project. The migrated entities include the risks, issues, decisions, project actions, request changes, and RIDAC\_m2m records. Each migrated record keeps a reference to the original demand.

</td></tr><tr><td>

Assessment

</td><td>

The following assessment data fields are migrated to a project:-   Risk
-   Value
-   Score
-   Size

If PPM Standard is active, the risk level of the project is derived from the risk score of the demand.

</td></tr><tr><td>

Stakeholders

</td><td>

If Project Portfolio Suite is active, the stakeholders of the demand are copied to the project and replace the stakeholders that are added to the project by default.

</td></tr><tr><td>

Attachments

</td><td>

The attachments of the demand are copied to the project.

</td></tr><tr><td>

Stories

</td><td>

If Agile Development 2.0 and Project Portfolio Suite are active, the stories of the demand are moved to the project, under a new project phase named Agile Phase.

</td></tr><tr><td>

Secondary goals

</td><td>

If Goal Framework is active, the secondary goals of the demand are copied to the project.

</td></tr><tr><td>

Purchase lines

</td><td>

The purchase lines and purchase order lines of the demand are moved to the project if the following plugins are active:-   Project Costing for Sourcing and Procurement Operations
-   Source-to-Pay Common Architecture

</td></tr><tr><td>

Project Currency Financial

</td><td>

If the multicurrency feature is active, the project financial fields are calculated according to the project currency and reference rate. If the **Project currency** field of the demand is empty, the functional currency is set on both the demand and the project.

</td></tr></tbody>
</table>## Project dates and duration

The project dates and duration are derived from the demand dates:

-   **Planned start date** of the project: The **Planned start date** of the demand. If it's empty, the **Approved start date** of the demand is used. If both are empty, the current date is used. The date is adjusted to the first working time in the project schedule.
-   Duration of the project: Calculated in working time from the planned start date of the project to the end of the **Planned end date** of the demand. If the **Planned end date** of the demand is empty, its **Approved end date** is used. The duration defaults to 1 day if neither date is set, or if the demand has no **Planned start date** and its **Planned end date** is in the past.
-   **Planned end date** of the project: Calculated from the planned start date and duration of the project, based on the project schedule.
-   **Approved start date** of the project: The **Approved start date** of the demand. If it's empty, the **Planned start date** of the demand is used. If both are empty, the planned start date of the project is used.
-   **Approved end date** of the project: The **Approved end date** of the demand. If it's empty, the **Planned end date** of the demand or the planned end date of the project is used.

