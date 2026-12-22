---
title: Review a submitted performance milestone
description: Review the deliverables that an awardee submits for a performance milestone, then complete the milestone, return it to the awardee for changes, or mark it Not completed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-using-gmp-review-award-milestone.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 2
keywords: [review performance milestone, complete milestone, return milestone]
breadcrumb: [Grant award records in the workspace, Administer grant awards, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Review a submitted performance milestone

Review the deliverables that an awardee submits for a performance milestone, then complete the milestone, return it to the awardee for changes, or mark it Not completed.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager

The awardee has submitted the milestone, so it's in the **In Progress** state. The grant program manager receives a workspace notification when the awardee submits or resubmits a milestone.

## Procedure

1.  Open the milestone from the notification, or from the **Performance milestones** tab of the grant award.

2.  Review each submitted deliverable. Open the document, and then accept or reject it.

    The grant program manager can also review the milestone's activity stream for questions or comments from the awardee.

3.  Complete or return the milestone.

    -   To complete the milestone, accept all of its deliverables. The milestone moves to **Completed** automatically. If the milestone has no deliverables, set its state to **Completed**.
    -   To return the milestone, reject the deliverables that need changes and enter a reason for each rejection. Set the milestone's **State** to **Returned**. The due date is cleared, so enter a new due date for the awardee.
    -   To close a milestone that won't be met, set its **State** to **Not completed** and enter the reason for non-completion, which the system posts as a comment. Not completed is a final state.
    When the grant program manager returns a milestone, the system resets the rejected deliverables so that the awardee must upload them again, posts the rejection remarks and the names of the rejected files to the milestone's additional comments, and notifies the awardee in the portal.


## Result

A completed milestone closes, and the system notifies the awardee in the portal. A returned milestone goes back to the awardee. When the awardee resubmits it, the milestone returns to **In Progress** and the grant program manager receives a resubmission notification.

**Related topics**  


[Performance milestones on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-milestones.md)

[Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md)

