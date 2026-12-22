---
title: Performance period of a grant award
description: The performance period is the time between an award's start and end dates, after the grant program manager activates the award. During this time the awardee works against the award's performance milestones and disbursements, and the grant program manager reviews each submission.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-gmp-performance-period.html
release: brazil
topic_type: concept
last_updated: "2026-11-04"
reading_time_minutes: 4
keywords: [performance period, active award, award start date, award end date, award management]
breadcrumb: [Award management, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Performance period of a grant award

The performance period is the time between an award's start and end dates, after the grant program manager activates the award. During this time the awardee works against the award's performance milestones and disbursements, and the grant program manager reviews each submission.

## Award states

An award moves through these states through its lifecycle:

|State|Description|
|-----|-----------|
|**Draft**|The grant program manager sets up the award. The awardee can't see the award, and the grant program manager can cancel it.|
|**Active**|The grant program manager activates the award. The award is published to the awardee in the Grants Management portal, and the performance period begins.|
|**Cancelled**|The grant program manager cancelled the award while it was in **Draft**.|

An award is created in the **Draft** state, where the agency completes the award setup: the start and end dates, the milestones and disbursements from the program's templates, the team, and the grant agreement. When the grant program manager activates the award, the performance period begins. The system moves the award's milestones to **Planned** and its disbursements to **Pending** prerequisite and assigns them to the awardee.

The award's start date and end date, which must fall within the grant program's dates, are the agreed boundaries of the work. For the date rules, see [Grants Management date validations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-date-validation.md).

## Deliverable lifecycle

Two kinds of record carry the work of the performance period: performance milestones and disbursements. Each follows the same shape.

1.  The awardee uploads the record's deliverables, if it has any, and submits the record in the Grants Management portal. For a record with no deliverables, the awardee selects **Mark complete**.
2.  The grant program manager reviews the submission. The grant program manager completes the milestone, returns it with a new due date, or marks it Not completed. The grant program manager approves the disbursement, returns it with a new due date, or rejects it.
3.  A record whose due date passes without action becomes **Overdue** and the system assigns it to the grant program manager.

Rejecting a deliverable doesn't return the milestone or disbursement to the awardee. To return or reject a record, see [Review a submitted performance milestone](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-review-award-milestone.md) and [Review a submitted disbursement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-review-award-disbursement.md). For what the awardee sees, see [Submit deliverables for a milestone or disbursement task](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-submit-deliverables.md).

For each state of a milestone or disbursement, who it's assigned to, and what moves it to the next state, see the tables in [Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md). For the steps, see [Performance milestones on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-milestones.md) and [Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md). For what's checked at activation, see [Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md).

## How the performance period ends

The performance period runs until the award's end date. The award stays in the **Active** state after that date, and its milestones and disbursements continue unaffected.

**Related topics**  


[Create grant awards from result notices](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-create-grant-award.md)

[Award setup on a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-about.md)

[Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md)

