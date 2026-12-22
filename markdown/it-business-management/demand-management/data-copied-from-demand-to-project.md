---
title: Data migrated from a demand to a created project
description: Data fields are migrated from a demand to a project when the project is created from the demand.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/demand-management/data-copied-from-demand-to-project.html
release: brazil
product: Demand Management
classification: demand-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Data migrated from demands to artifacts, Reference, Demand Management, Project Portfolio Management, Strategic Portfolio Management]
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
-   Approved start date
-   Approved end date
-   Short description
-   Program
-   Domain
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

Resource assignments

</td><td>

Resource assignments are migrated to a project by updating the task reference from the demand to project.

</td></tr><tr><td>

Requirements

</td><td>

Demand requirements.

</td></tr><tr><td>

Financial records

</td><td>

Financial records such as cost plans and breakdowns, benefit plans and breakdowns \(monetary and non-monetary\), and demand budgets are migrated to a project. This process updates the task reference from demand to project.

</td></tr><tr><td>

RIDAC

</td><td>

RIDAC entities are migrated to a project by updating the task reference from demand to project. The migrated entities include the risks, issues, decisions, project actions, request changes, and RIDAC\_m2m records.

</td></tr><tr><td>

Assessment

</td><td>

The following assessment data fields are migrated to a project:-   Risk
-   Value
-   Score
-   T-Shirt size

</td></tr><tr><td>

Stakeholders

</td><td>

Stakeholder records.

</td></tr><tr><td>

Project Currency Financial

</td><td>

If the multicurrency feature is active, the project financial fields are calculated according to the project currency and reference rate.

</td></tr></tbody>
</table>**Parent Topic:**[Data migrated from demands to artifacts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/demand-management/data-copied-from-demands-to-artifacts.md)

