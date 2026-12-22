---
title: December 2026
description: Grants Management version 2.0.1 adds award records, disbursement planning, performance milestones, and portal notifications to help grant program managers create and manage awards from acknowledged result notices. Awardees can view awards, submit deliverables, and request reimbursements in the Grants management portal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/psds-grants-management-rn-2026-12.html
release: brazil
topic_type: topic
last_updated: "2026-12-15"
reading_time_minutes: 4
keywords: [Grants Management]
breadcrumb: [Grants Management, Public Sector Digital Services release notes, Product release notes]
---

# December 2026

Grants Management version 2.0.1 adds award records, disbursement planning, performance milestones, and portal notifications to help grant program managers create and manage awards from acknowledged result notices. Awardees can view awards, submit deliverables, and request reimbursements in the Grants management portal.

## What's new

-   **Grant award records [Create grant awards from result notices](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-create-grant-award.md)**

    After a proposal is funded and the applicant acknowledges the result letter, the grant program manager creates an award from an acknowledged result notice. The award record holds the grant agreement, performance milestones, disbursement plan, and team. It links back to the grant program and proposal it came from. It also inherits data from the proposal, including goals and teams, so that users don't have to enter them again.

    From the Results notices tab, the grant program manager can create awards for several proposals in one action. The Awards tab tracks every award for a program. Selecting a proposal that already has an award shows an error.

-   **Award setup on a grant program [Award setup on a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-about.md)**

    The **Award setup** tab defines the performance milestones, with their deliverables, and the disbursement plan that new awards start with. Changes that the grant program manager makes on the Award setup tab apply only to awards created afterward. Existing awards don’t change.

    Plan types are Scheduled, Lump sum, Custom, and Reimbursement. For a Scheduled plan, the grant program manager defines the number of disbursement to be created along with an Equal or Custom fund distribution type on each award.

-   **Disbursement plan, approved amount, and disbursal**

    A grant program manager defines the disbursement plan that awards of a grant program start with. Disbursement planning defines how and when the agency releases funds for an award. The grant program manager defines the plan once for the grant program, and it acts as the disbursement template that each award created from the program starts from. On each award, the grant program manager then sets the schedule, adjusts the amounts, and links disbursements to milestones.

    After the agency pays the funds, the grant program manager records the disbursal, and awardees can see the disbursed amount in the portal.

-   **[Award activation, cancellation, and fund reclaim](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md)**

    Activating an award publishes it to the Grants management portal for the awardee to view and starts the performance period. Activation checks the award dates, at least one performance milestone, at least one disbursement, due dates, and the plan type.

    A grant program manager can cancel an award in Draft. Canceling the award returns the allocated amount to the program’s remaining budget and empties the funding allocation on the award and proposal. The proposal’s funding status is set to Funding reclaimed.

    Funds are also reversed automatically when an applicant declines the award or doesn’t respond by the deadline, where the allocated amount becomes zero.

-   **[Overdue and cancelled records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-handle-overdue-records.md)**

    When an awardee misses a due date, the milestone or disbursement becomes Overdue. The grant program manager can give the awardee more time, return the record, reject a disbursement, close a milestone as Not completed, or cancel the record.

-   **Award management notifications [Award management notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-notifications-ref.md)**

    Grants Management sends workspace, email, and portal notifications when records change state or approach a due date. Daily scheduled jobs send reminders and overdue notices. Notifications that previously appeared elsewhere in the portal now use the notifications bell icon.

    Administrators can also change a notification, create their own from an award event, and change which record states allow edits.

-   **[Performance milestones and deliverables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-milestones.md)**

    A grant program manager adds, edits, and reviews the performance milestones on an award. Each milestone can have deliverables that the awardee submits. The grant program manager completes the milestone, returns it with a reason, or closes it as Not completed.

    Milestones move through Draft, Planned, In Progress, Returned, Overdue, Completed, Not completed, and Cancelled.


## What's changed

-   **[Grants Management portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-award-record.md)**

    Awardees open My Awards to see an award’s details, milestones, disbursements, team, and grant agreement. The My Awards table shows the award details such as the proposal, the Award Start, and Award End Date. Awardees upload and submit deliverables, request reimbursements when the plan type is Reimbursement, and read award notifications in the portal. A reimbursement’s due date defaults to the award end date.

-   **Result letter response**

    When an applicant declines an award or doesn’t respond by the deadline, the proposal’s funding status becomes Funding reclaimed. The allocated amount becomes zero and returns to the program’s remaining budget on the Funding allocation tab.

-   **Merit review**

    The grant program manager chooses a reviewer group when conducting a merit review. The case now has a Reviewer group field.


**Parent Topic:**[Grants Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/psds-grants-management-rn.md)

