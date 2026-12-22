---
title: Compliance request workflow
description: Use the request workflow in Compliance Case Management to raise and manage compliance requests within an organization. Understand the stages that a compliance request goes through, from when it's raised until it's closed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/compliance-case-management/compliance-request-workflow.html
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

# Compliance request workflow

Use the request workflow in Compliance Case Management to raise and manage compliance requests within an organization. Understand the stages that a compliance request goes through, from when it's raised until it's closed.

The following diagram shows the workflow of a compliance request in the GRC: Compliance Case Management application.

\[Omitted image "compliance-request-workflow.png"\] Alt text: Workflow of a compliance request.

The different stages of a compliance request are described as follows:

-   Raise a compliance request
-   Triage a compliance request
-   Work on a compliance request
-   Approve or reject a compliance request
-   Cancel a compliance request
-   Close a compliance request

Only the assigned user or a member of the assignment group can change the state of a request.

## Raise a compliance request

A business user or a compliance team can raise a compliance request in the Employee Center application. Compliance case team can raise requests in the Compliance Workspace application. For more information, see [Raising a compliance request in GRC: Compliance Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/raising-compliance-request.md).

## Triage a compliance request

After a compliance request is raised, the compliance team assigns an analyst to work on the request. The analyst triages the request to check that it's valid and relevant before it proceeds further in the compliance process. After the analyst verifies that the request is valid, the request moves to the In progress state. Triage is optional, so an analyst can also move a new request directly to the In progress state. For steps to change the state, see [Update the state of a compliance request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/update-compliance-request-state.md).

## Work on a compliance request

In the In progress stage, the analyst determines the requirements for the request. The analyst identifies supporting documents, such as the policies, controls, citations, and control objectives, that are related to the request. The analyst can approve or reject the compliance request. If necessary, the analyst can seek approvals from the various stakeholders.

## Approve or reject a compliance request

After the request has been reviewed, it reaches this stage where a decision is made regarding its approval or rejection. This stage involves evaluating the raised request. If the request meets the necessary criteria, it’s approved. Otherwise, it may be rejected with the justifications provided to the requester. Requests can be sent for approval to multiple users and can be approved or rejected by any one of them. The **Any Approvers** option enables the request to be closed as soon as it receives an approval or rejection from any of the assigned approvers. For more information, see [Create an approval workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/approval-configuration.md).

To send a request for approval, an analyst must first add at least one approver to the request. After the request is sent for approval, the analyst can no longer change the state of the request.

An approver, such as a compliance case manager, approves or rejects the request from the approval that's listed on the **Approvers** tab of the request.

## Cancel a compliance request

In this stage, a request might need to be canceled if it isn't a compliance request. A request can be canceled with the justifications provided to the requester. A request can be canceled at any stage, including Triage, In Progress, and Awaiting Approval states.

## Close a compliance request

After a compliance request is fully processed and approved or rejected, it enters the Closed stage. This stage indicates that all the necessary actions that are related to the request have been taken. The request is considered resolved, and no further actions are required.

**Parent Topic:**[Exploring Compliance Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/ccm-overview.md)

