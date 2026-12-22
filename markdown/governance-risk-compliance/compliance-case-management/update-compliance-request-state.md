---
title: Update the state of a compliance request
description: Move a compliance request through its stages, such as triage, in progress, and approval, so that your compliance team can track the work on the request.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/compliance-case-management/update-compliance-request-state.html
release: brazil
product: Compliance Case Management
classification: compliance-case-management
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 1
breadcrumb: [Use, Compliance Case Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Update the state of a compliance request

Move a compliance request through its stages, such as triage, in progress, and approval, so that your compliance team can track the work on the request.

## Before you begin

The request must be assigned to you.

Role required: sn\_comp\_case.compliance\_case\_analyst

## Procedure

1.  Navigate to **Workspaces** &gt; **Compliance Workspace**.

2.  Select the list \[Omitted image "ws-list-icon.png"\] Alt text: List icon.

3.  In the Lists tab, navigate to **Requests** &gt; **All requests**.

4.  Open a request.

5.  To change the state of the request, select **Update state**.

6.  In the **State** field of the dialog box, select the new state.

    The states that you can select depend on the current state of the request. For details, see [Compliance request workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/compliance-request-workflow.md).

    **Note:** To change the state of the request to Awaiting approval, specify at least one approver in the **Approvers** field of the **Details** tab.

7.  To offer a justification for the state change, enter a comment in the **Additional comments** field.

8.  Select **Submit**.


## Result

The request has the state that you selected. If you selected Awaiting approval, the approvers can approve or reject the request from the **Approvers** tab of the request.

**Parent Topic:**[Using Compliance Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/use-compliance-case-management.md)

