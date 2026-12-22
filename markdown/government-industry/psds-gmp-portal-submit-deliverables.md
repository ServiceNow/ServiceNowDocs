---
title: Submit deliverables for a milestone or disbursement task
description: Upload the required deliverables for a milestone or disbursement on the award and submit them to the agency for review. If the agency returns the submission, correct the rejected deliverables and submit again.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-gmp-portal-submit-deliverables.html
release: brazil
topic_type: task
last_updated: "2026-11-03"
reading_time_minutes: 3
keywords: [submit deliverables, resubmit deliverables, milestone deliverables, disbursement deliverables, Grants Management portal]
breadcrumb: [Award records in the portal, Grants Management portal, Grants Management Portal, Portals, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Submit deliverables for a milestone or disbursement task

Upload the required deliverables for a milestone or disbursement on the award and submit them to the agency for review. If the agency returns the submission, correct the rejected deliverables and submit again.

## Before you begin

The agency must have activated the awardee's award. Until then, nothing is available to submit, because the system creates the deliverables for each milestone and disbursement at activation. See [Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md).

Role required: `sn_gsm.business_contact`

## About this task

The milestone or disbursement must be in a state that allows the action. The following table shows when each action is available.

|Record|State|Upload|Delete|Submit|
|------|-----|------|------|------|
|Milestone|Planned|Available|Available|Available|
|Returned|Available|Available for a deliverable that the awardee submitted and the agency hasn't verified. Unavailable for the others.|Available|
|In Progress|Unavailable|Unavailable|Unavailable|
|Draft, Overdue, Cancelled, Not completed|Unavailable|Unavailable|Unavailable|
|Completed|Hidden|Hidden|Hidden|
|Disbursement|Pending prerequisite, Returned|Available|Available|Available|
|Rejected|Unavailable|Unavailable|Unavailable|
|In Progress|Unavailable|Unavailable|Unavailable|
|Draft, Overdue, Cancelled|Unavailable|Unavailable|Unavailable|
|Approved, Disbursed|Hidden|Hidden|Hidden|

## Procedure

1.  In the Grants Management portal, select **My awards**.

2.  Select the award.

3.  Select the tab for the type of record that the awardee is submitting deliverables for.

    |If the awardee is submitting deliverables for|Select|
    |---------------------------------------------|------|
    |**A milestone**|The **Milestones** tab|
    |**A disbursement**|The **Disbursements** tab|

4.  Select the milestone or disbursement to open it.

    The record lists its deliverables, each with a status badge. For what the badges mean, see [View award milestones and disbursements in the portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-view-milestones-disbursements.md).

5.  For each deliverable, select **Upload** and add the required document.

    If the agency attached a template to the deliverable, download it from the **Deliverables** tab first.

6.  If the awardee added a document by mistake, select **Delete** to remove it, and then upload the correct one.

    After the agency returns a milestone or disbursement, the awardee can't delete a deliverable that the agency already verified.

7.  Select **Submit**.

    If the record has no deliverables, select **Mark complete** instead of **Submit**. The record moves to In Progress.

    If a deliverable has no document, the portal shows the banner `Missing required deliverable(s).` Upload the missing documents and select **Submit** again.


## Result

After the awardee submits or marks complete a milestone or disbursement, its state changes to In Progress. For what each state means, see [Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md).

If the agency returns a submission, the rejected deliverable shows the Rejected badge with the rejection reason and remarks. The portal also shows the banner `Deliverable(s) rejected`. Add documents as needed, and submit again. The agency enters a new due date when it returns the record. The files submitted for the rejected deliverables are removed, and the awardee uploads a replacement for each one.

## What to do next

To request a reimbursement on an award with the Reimbursement type, see [Request a reimbursement in the portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-request-reimbursement.md).

**Related topics**  


[Performance milestones on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-milestones.md)

[Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md)

[Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md)

[Grants Management date validations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-date-validation.md)

