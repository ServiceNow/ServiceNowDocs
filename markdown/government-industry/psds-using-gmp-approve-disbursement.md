---
title: Approve a disbursement and set the Approved Amount
description: Approve a disbursement for its allocated amount, or for a lower amount with a reason.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-using-gmp-approve-disbursement.html
release: brazil
topic_type: task
last_updated: "2026-11-03"
reading_time_minutes: 2
keywords: [approve disbursement, approved amount, partial approval, award management, grants management]
breadcrumb: [Approved Amount, Grant award records in the workspace, Administer grant awards, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Approve a disbursement and set the Approved Amount

Approve a disbursement for its allocated amount, or for a lower amount with a reason.

## About this task

A disbursement in the **In Progress** state waits for a grant program manager to approve it. Approval is a manual action, and it's where the grant program manager provides a value for the Approved Amount.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager

The disbursement is in the **In Progress** state, and it has no deliverables or the grant program manager has approved all of its deliverables. When these conditions are met, the disbursement is ready for approval.

## Procedure

1.  Open the disbursement record to approve.

2.  Select **Approve**.

    The **Approve disbursement task** dialog box opens.

3.  Set the **Approved Amount**.

    Under **Is the approved amount same as the allocated amount?**, select **Yes** to approve the allocated amount, or select **No** and enter the **Approved amount**.

    **Important:** The Approved Amount must be greater than 0 and can't be more than the allocated amount.

4.  After the grant program manager selects No, enter the reason.

    The reason is saved as a comment on the disbursement and is visible to the awardee in the Grants Management portal.

    Enter the reason in the **Reason for a different approval amount** field.

5.  Select **Confirm**.

    The disbursement moves to **Approved**. The awardee is notified in the portal.


## Result

The disbursement is in the **Approved** state with an Approved Amount recorded.

When the disbursement moves to **Disbursed**, the system adds the Approved Amount to the award's **Total disbursed amount**.

## What to do next

After the agency pays the funds, record the disbursal. See [Record a disbursal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-record-disbursal.md).

**Related topics**  


[Approved Amount on a disbursement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-disbursement-approved-amount.md)

[Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md)

[Record a disbursal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-record-disbursal.md)

