---
title: Overview tab for compliance cases and requests
description: The Overview tab shows the details about a compliance case or a compliance request. For example, you can see the description and state of a case or request. For a case, you can also see the schedule and milestones, case tasks, and issues in the GRC: Compliance Case Management application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/compliance-case-management/compliance-case-overview.html
release: brazil
product: Compliance Case Management
classification: compliance-case-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Explore, Compliance Case Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Overview tab for compliance cases and requests

The Overview tab shows the details about a compliance case or a compliance request. For example, you can see the description and state of a case or request. For a case, you can also see the schedule and milestones, case tasks, and issues in the GRC: Compliance Case Management application.

The Compliance Case Management Overview tab for a compliance case includes the following sections:

-   Description
-   State
-   Status
-   Case schedules and milestones
-   Action tasks overview
-   Tracking
-   Attachments

The Overview tab for a compliance request includes the following sections:

-   Description
-   State
-   Attachments

## Description section

The Description section includes the detailed information that you can fill in when you’re creating a compliance case or request. For example, you can add the purpose, action being taken, time line, applicable rules and regulations, and any relevant evidence or documents. By using this section, you can understand the context of the case or request and take the necessary steps to resolve it.

## State section

The State section includes the workflow states of a compliance case or request.

For a compliance case, the states are New, Triage, Investigate, Resolve, Post case review, and Close. These states determine the status of the case.

For a compliance request, the states are New, Triage, In progress, Awaiting approval, and Closed. Triage is optional.

A compliance case administrator can configure these states in the GRC: Compliance Case Management application. For more information, see [Create a compliance state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/create-state-model.md).

## Status section

The Status section shows the breach status and the reporting status of a compliance case:

-   **Breach status**

    Whether a breach occurred. The options are To be determined, Breach detected, Future potential, and Not a breach. The default is To be determined.

-   **Reporting status**

    Whether the case must be reported to regulators. The options are To be determined, Potentially reportable, Reportable, and Non-reportable. The value is set from the reporting status of the regulations that are associated with the case.


## Case schedules and milestones section

The Case schedules and milestones section includes the details on all the milestones or events during the case life cycle in a time-line range. In this section, you can see an outline of the key events, such as the date when the case was reported, occurred, discovered, or closed. You can also filter the events to view the following options on the time-line range after you select the **Show events** option:

-   **Case creation date**

    Date when the case was created.

-   **Date of discovery**

    Date when the case was discovered.

-   **Date of occurrence**

    Date when the case occurred.

-   **Milestone**

    Dates related to the investigation remediation milestones.

-   **Breach**

    Dates related to the breach analysis.

-   **Today**

    Current date on the time line.

-   **Case closure**

    Date when the case was closed or met the case closure service level agreement \(SLA\).

-   **Case duration**

    Date when the case was created to the last milestone date.


The following example shows the options available after you select the **Show events** option.

\[Omitted image "case-schedules-milestones.png"\] Alt text: Events available in case schedules and milestones.

**Note:** The options that are displayed after you select the **Show events** option are limited to the events and milestones that are available for the case.

## Case tasks overview section

The case task overview section includes the following subsections:

-   **Tasks**

    Total number of case tasks, any overdue case tasks, and case tasks that are due in seven days.

-   **Ongoing tasks by state**

    Number of active case tasks by the states.

-   **Tasks by type**

    Number of active case tasks by the case type.


## Tracking section

The Tracking section displays the following information:

-   Number of open issues for a compliance case
-   Number of overdue issues
-   Number of issues due in the next seven days

## Attachments section

The Attachment section enables you to upload a file as an attachment to a case or request. In this section you can find all the attachments that have been added.

**Parent Topic:**[Exploring Compliance Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/ccm-overview.md)

