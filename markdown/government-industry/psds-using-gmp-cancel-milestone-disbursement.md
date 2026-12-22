---
title: Cancel a milestone or disbursement
description: Stop work on a performance milestone or disbursement review task that is no longer needed. Cancelling also cancels its deliverables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-using-gmp-cancel-milestone-disbursement.html
release: brazil
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 1
keywords: [cancel milestone, cancel disbursement]
breadcrumb: [Grant award records in the workspace, Administer grant awards, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Cancel a milestone or disbursement

Stop work on a performance milestone or disbursement review task that is no longer needed. Cancelling also cancels its deliverables.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager

Ensure that the milestone isn't **Completed**, **Not completed**, or **Cancelled** or the disbursement isn't **Disbursed**, **Rejected**, or **Cancelled**.

## Procedure

1.  Open the milestone or disbursement review task from the grant award.

2.  Set the **State** to **Cancelled**.

3.  If the record is In Progress or Overdue, enter the reason for the cancellation. A Draft record needs no reason.

    On a milestone, enter the reason as a comment. On a disbursement, enter it in the **Reason for Cancellation** field.

4.  Save the record.


## Result

The record moves to the **Cancelled** state, and the system cancels its deliverables. **Cancelled** is a final state.

**Related topics**  


[Performance milestones on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-milestones.md)

[Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md)

[Cancel a grant award and reclaim its funds](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-cancel-grant-award.md)

[Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md)

