---
title: Review a submitted disbursement
description: Review the deliverables that an awardee submits for a disbursement review task, then approve the disbursement, return it to the awardee for changes, or reject it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-using-gmp-review-award-disbursement.html
release: brazil
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 2
keywords: [review disbursement, return disbursement, reject disbursement]
breadcrumb: [Grant award records in the workspace, Administer grant awards, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Review a submitted disbursement

Review the deliverables that an awardee submits for a disbursement review task, then approve the disbursement, return it to the awardee for changes, or reject it.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager

The awardee has submitted the disbursement review task, so it's in the **In Progress** state. The grant program manager receives a workspace notification when the awardee submits or resubmits a disbursement.

## Procedure

1.  Open the disbursement review task from the notification, or from the **Disbursement** tab of the grant award.

2.  Review each submitted deliverable. Open the document, and then accept or reject it.

    The grant program manager can also review the activity stream for questions or comments from the awardee.

3.  Approve, return, or reject the disbursement.

    -   To approve the disbursement, see [Approve a disbursement and set the Approved Amount](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-approve-disbursement.md).
    -   To return the disbursement, reject the deliverables that need changes and enter a reason for each rejection. Set the **State** to **Returned**. The due date is cleared, so enter a new due date for the awardee.
    -   To decline the disbursement, set the **State** to **Rejected** and enter a rejection reason.
    Rejecting a deliverable doesn't return the disbursement to the awardee. Return it as described above.

    When the grant program manager returns a disbursement, the system posts the rejection remarks and the names of the rejected files as a comment on the disbursement, and removes the files so that the awardee uploads replacements.


## Result

A returned disbursement goes back to the awardee. When the awardee resubmits it, the disbursement returns to **In Progress**, and the grant program manager receives a resubmission notification. **Rejected** is a final state: the system cancels the disbursement's deliverables, and the grant program manager can't edit the record.

**Related topics**  


[Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md)

[Approve a disbursement and set the Approved Amount](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-approve-disbursement.md)

[Handle an overdue milestone or disbursement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-handle-overdue-records.md)

[Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md)

