---
title: Performance milestones on a grant award
description: The Performance milestones tab of a grant award holds the milestones the awardee must meet during the award's performance period, together with the deliverables attached to each one.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-using-gmp-grant-award-milestones.html
release: brazil
topic_type: concept
last_updated: "2026-11-03"
reading_time_minutes: 5
keywords: [performance milestone, grant award milestone, milestone deliverables, overdue milestone]
breadcrumb: [Grant award records in the workspace, Administer grant awards, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Performance milestones on a grant award

The **Performance milestones** tab of a grant award holds the milestones the awardee must meet during the award's performance period, together with the deliverables attached to each one.

## How milestones reach an award

Performance milestones are populated when the award record is created, from the grant program. The grant program manager doesn't have to build the milestone set by hand for a standard award but can add or amend milestones afterwards. To add one, see [Add a performance milestone to a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-add-award-milestone.md).

A grant program manager can filter milestones by state to separate the milestones awaiting review from those already accepted or still with the awardee. For the full list of states, see [Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md).

## Deliverables

Each milestone shows the deliverables attached to it, so the grant program manager can see what the awardee must provide and how far each item has progressed. A deliverable shows its description, the document template it must follow if one exists, and its state.

A milestone's deliverables are document verification tasks, generated from the required-document list attached to the milestone. Deliverables come onto the award from the program milestone template when the system creates the award. The system generates the verification tasks when the grant program manager activates the award. Until the award is active, the awardee has nothing to submit. See [Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md).

When the awardee submits a milestone's deliverables, the milestone moves to the **In Progress** state and the grant program manager receives a workspace notification. The grant program manager reviews the submission and completes it, returns it to the awardee for resubmission, or marks it Not completed. For the steps, see [Review a submitted performance milestone](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-review-award-milestone.md).

The grant program manager can edit a milestone's deliverables only while the milestone is in the **Draft** state.

Rejecting a deliverable doesn't return the milestone to the awardee by itself. To return a milestone, see [Review a submitted performance milestone](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-review-award-milestone.md).

When the milestone moves to **Returned**, the system posts the rejection remarks for each rejected deliverable as a comment on the milestone. The system also removes the files that the awardee submitted for the rejected deliverables, so the awardee uploads replacements. For when each state applies, see [Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md).

## Adding and changing milestones

A grant program manager can create and edit performance milestones from the award's workspace view. Changes are recorded in the award's activity history, so an adjustment made after the award is active remains auditable.

The grant program manager can no longer edit a milestone once it reaches the **Completed, Not completed,** or **Cancelled** state. The grant program manager can delete a milestone only while it's in the **Draft** state.

**Note:** The grant program manager configures milestones that apply to a whole grant program, rather than to one award, on the **Award setup** tab of the grant program. See [Configure performance milestones for a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-milestones.md).

## Due dates and overdue milestones

A milestone that is approaching its due date raises a reminder notification while it's still in the **Planned** or **Returned** state.

**Important:** The overdue notification is raised only on the first and second day after a milestone's due date. A milestone that stays overdue for longer doesn't continue to generate notifications, so track overdue milestones from the milestone list rather than from notifications alone.

To cancel a milestone, see [Cancel a milestone or disbursement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-cancel-milestone-disbursement.md). To give the awardee more time on an **Overdue** milestone, see [Handle an overdue milestone or disbursement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-handle-overdue-records.md).

The grant program manager can link a disbursement to a performance milestone. The link shows which milestone the payment relates to; it doesn't hold the payment back. See [Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md).

**Related topics**  


[Grant award records in the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-grant-award-record.md)

[Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md)

[Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md)

[Award setup on a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-about.md)

[Configure performance milestones for a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-milestones.md)

[Add a performance milestone to a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-add-award-milestone.md)

[Review a submitted performance milestone](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-review-award-milestone.md)

