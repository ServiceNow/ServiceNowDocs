---
title: Handle an overdue milestone or disbursement
description: When an awardee misses a due date, the milestone or disbursement review task becomes Overdue and the system assigns it to the grant program manager. Decide how to move it forward.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-using-gmp-handle-overdue-records.html
release: brazil
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 2
keywords: [overdue milestone, overdue disbursement, extend due date]
breadcrumb: [Grant award records in the workspace, Administer grant awards, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Handle an overdue milestone or disbursement

When an awardee misses a due date, the milestone or disbursement review task becomes Overdue and the system assigns it to the grant program manager. Decide how to move it forward.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager

The milestone or disbursement review task is in the **Overdue** state. Two daily jobs do this: Set Milestone state to Missed moves a milestone to **Overdue** from **Planned** or **Returned**, and Set Disbursement Task state to Overdue moves a disbursement review task from **Pending prerequisite** or **Returned**.

## Procedure

1.  Open the overdue record from the **Performance milestones** or **Disbursement** tab of the grant award.

2.  Choose what to do.

    -   To give the awardee more time on a milestone, change its due date to a date after today and within the award's start and end dates. When the grant program manager saves the due date, the milestone moves back to **Planned**. Changing a disbursement's due date doesn't change its state; return it instead.
    -   To close a milestone that won't be delivered, set its **State** to **Not completed** and enter the reason for non-completion.
    -   To send a milestone or disbursement back to the awardee, set its **State** to **Returned** and enter a new due date.
    -   To decline a disbursement, set its **State** to **Rejected**.
    -   To stop work on the record, cancel it. See [Cancel a milestone or disbursement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-cancel-milestone-disbursement.md).

## Result

The record moves to **Planned**, **Returned**, **Rejected** or **Cancelled**, depending on the option the grant program manager chose.

**Related topics**  


[Performance milestones on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-milestones.md)

[Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md)

[Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md)

[Award management notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-notifications-ref.md)

