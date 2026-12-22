---
title: Create Business Process form
description: Use the Create Business Process form in Operational Resilience Workspace to set up a business process and configure its related lists.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/create-new-business-process-form.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Add a business process to Operational Resilience reporting, Gathering data aligned with the CSDM setup, Manage, Operational Resilience, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create Business Process form

Use the Create Business Process form in Operational Resilience Workspace to set up a business process and configure its related lists.

## Create Business Process form

For a description of the field values, see the following table.

<table id="table_krg_hgd_qtb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td class="sub-head" colspan="2">

Details tab

</td></tr><tr><td>

Name

</td><td>

Name of the business process.

</td></tr><tr><td>

Parent

</td><td>

Parent service that is associated with the business process.

</td></tr><tr><td>

Life Cycle Stage

</td><td>

Life cycle stage of the business process, for example, Ideation.

</td></tr><tr><td>

Life Cycle Stage Status

</td><td>

Status of the life cycle stage, for example, Evaluation.

</td></tr><tr><td>

Review frequency

</td><td>

Review frequency for the business process. Available options are:-   **Monthly**
-   **Quarterly**
-   **Semi Annual/Half Yearly**
-   **Annually**

</td></tr><tr><td>

Next review date

</td><td>

Next review date for the business process. This field is auto-assigned by the system.

</td></tr><tr><td>

Description

</td><td>

Description of the business process.

</td></tr></tbody>
</table><table id="table_vjd_mmd_qtb"><thead><tr><th>

Related tab

</th><th>

Description

</th></tr></thead><tbody><tr><td class="sub-head" colspan="2">

General

</td></tr><tr><td>

Overview tab

</td><td>

Displays the following red flags data:1.  Total red flags
2.  Red flags by type
    -   Issues
    -   Failed controls
    -   Risks
    -   Outages
    -   Incidents
    -   Change requests
    -   Operational vulnerabilities
    -   Vulnerabilities
    -   Third party risk assessments
3.  Assets impacted by red flags

</td></tr><tr><td>

Details tab

</td><td>

Details of the selected business process record.

</td></tr><tr><td class="sub-head" colspan="2">

Services and dependencies

</td></tr><tr><td>

Child services

</td><td>

Child services that are associated with the business process.

 The tab displays the following sample information about the child services:

-   Dependency
-   Pillar
-   Impacted objects
-   Red flags count

</td></tr><tr><td>

Business processes

</td><td>

Processes that are associated with the business process.

 The tab displays the following sample information about the business processes:

-   Dependency
-   Pillar
-   Impacted objects
-   Red flags count

</td></tr><tr><td>

Dependencies

</td><td>

Dependencies that are associated with the business process. The tab displays the following sample information about the dependencies:

-   Dependency
-   Pillar
-   Impacted objects
-   Red flags count

</td></tr><tr><td class="sub-head" colspan="2">

Ongoing events

</td></tr><tr><td>

Incidents

</td><td>

Incidents that are associated with the business process.

 The tab displays the following sample information about the incidents:

-   Incident
-   Short description
-   Owner
-   Opened
-   Caller
-   Priority
-   State
-   Category
-   Assignment group
-   Assigned to
-   Updated
-   Updated by
-   Dependency
-   Pillar

</td></tr><tr><td>

Outages

</td><td>

Outages that are associated with the business process. You can create an outage for the service.

 The tab displays the following sample information about the outages:

-   Number
-   Outage
-   Type
-   Begin
-   End
-   Dependency
-   Pillar

</td></tr><tr><td colspan="2">

Red flags

</td></tr><tr><td>

Issues

</td><td>

Issues that are associated with the business process.

 The tab displays the following sample information about the issues:

-   Issue
-   Priority
-   Status
-   Planned end date
-   Dependency
-   Pillar

</td></tr><tr><td>

High risks

</td><td>

High risks that are associated with the business process.

 The tab displays the following sample information about the high risks:

-   Risk
-   Risk assessment
-   Risk statement
-   Risk response
-   Inherent rating
-   Computed inherent rating
-   Residual rating
-   Computed residual rating
-   Dependency
-   Pillar

</td></tr><tr><td>

Failed controls

</td><td>

Failed controls that are associated with the business process.

 The tab displays the following sample information about the failed controls:

-   Control
-   Control objective
-   Status
-   Dependency
-   Pillar

</td></tr><tr><td>

Change requests

</td><td>

Change requests that are associated with the business process.

 The tab displays the following sample information about the change requests:

-   Change request
-   Short description
-   Type
-   State
-   Planned start date
-   Planned end date
-   Assigned to
-   Dependency
-   Pillar

</td></tr><tr><td>

Tasks

</td><td>

Tasks that are associated with the business process.

 The tab displays the following sample information about the tasks:

-   Task
-   Short description
-   State
-   Task type
-   Priority
-   Assigned to
-   Dependency
-   Pillar

</td></tr><tr><td>

Vulnerabilities

</td><td>

Vulnerabilities associated with the business process. The tab displays the following sample information about the vulnerabilities:

-   Vulnerability
-   Dependency
-   Pillar

</td></tr><tr><td>

Operational vulnerabilities

</td><td>

Operational vulnerabilities associated with the business process. The tab displays the following sample information about the operational vulnerabilities:

-   Number
-   Case
-   Related area
-   Related area table
-   Title
-   Related area type
-   Domain

</td></tr><tr><td>

Third party risk assessments

</td><td>

Third party risk assessments associated with the business process. The tab displays the following sample information about the Third party risk assessments:

-   Third party risk assessment
-   Dependency
-   Pillar

</td></tr><tr><td class="sub-head" colspan="2">

Program activities

</td></tr><tr><td>

Business continuity plans

</td><td>

List of the Business continuity plans that are associated with the business process. The tab displays the following sample information about the plans:

-   Plan
-   Plan asset
-   Activated plan
-   Event
-   Event asset
-   Dependency
-   Pillar
-   Status
-   RTO
-   RPO
-   BIA date
-   RTO gap

</td></tr><tr><td>

Importance and impact assessment

</td><td>

Importance and impact assessment that is done for the business process.

 The tab displays the following sample information about the assessment:

-   Impact tolerance \(Duration\)
-   Impact tolerance assessment
-   Justification for overriding impact tolerance \(Duration\)
-   Justification for overriding impact tolerance \(Customer impact\)
-   Justification for overriding impact tolerance \(Financial impact\)
-   Justification for overriding impact tolerance \(Transaction Volume\)
-   Overridden importance
-   Impact tolerance \(Customer impact\)
-   Impact tolerance \(Financial impact\)
-   Impact tolerance \(Transaction Volume\)
-   Importance

</td></tr><tr><td>

Scenario analysis

</td><td>

Scenario analysis that is associated with the business process.

 The tab displays the following sample information about the scenario analysis:

-   Breach status
-   Disruption duration
-   Impact tolerance
-   Deviation \(%\)
-   Importance
-   Scenario analysis
-   Service
-   Created by
-   Created
-   Domain

</td></tr></tbody>
</table>