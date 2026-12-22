---
title: Viewing my approvals
description: Use this section to review and approve the import job records.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/threat-intelligence-security-center/viewing-my-approvals.html
release: brazil
product: Threat Intelligence Security Center
classification: threat-intelligence-security-center
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [viewing my approvals, import job approvals, review approvals]
breadcrumb: [Working with Data Imports, Use, Threat Intelligence Security Center, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Viewing my approvals

Use this section to review and approve the import job records.

## Before you begin

Role required: sn\_sec\_tisc.analyst

## Procedure

1.  Navigate to **Workspaces** &gt; **Threat Intelligence Security Center** &gt; **Imports**.

2.  Select **Data Imports** &gt; **My Approvals**

    This page displays all the import records that are awaiting approval by the logged in user.

3.  Open any record to approve or reject the import record.

4.  Click **Approve** to approve the import job record.

    The **Approve Import** dialogue box is displayed and a confirmation message is displayed whether to approve the select imports.

    **Note:** An email notification is sent to the respective user\(s\) that the import job that was in process is now approved. For more information on approving rules, see [Defining Data Imports Approval Rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/threat-intelligence-security-center/defining-data-imports-approval-rules.md).

5.  Select **Approve** from the dialogue box.

    An email notification is sent to the user who created the import job and the import job that was in process is now approved.

6.  Click **Reject** to reject a record.

    **Note:**

    -   You can review and resubmit the rejected import job. Make sure to add comments for rejection.
    -   An email notification is sent to the user who created the import job import job when the import job that was in process is rejected.
    -   An email notification is sent to the approvers requesting for the approval.

**Parent Topic:**[Working with Data Imports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/threat-intelligence-security-center/working-with-data-imports.md)

**Related topics**  


[Viewing all imports]()

[Viewing my imports]()

