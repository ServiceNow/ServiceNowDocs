---
title: Add a performance milestone to a grant award
description: Add a performance milestone directly to a Draft or Active grant award, in addition to the milestones that the award inherits from its grant program.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-using-gmp-add-award-milestone.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 2
keywords: [add performance milestone, award milestone, milestone due date]
breadcrumb: [Performance milestones on a grant award, Grant award records in the workspace, Administer grant awards, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add a performance milestone to a grant award

Add a performance milestone directly to a Draft or Active grant award, in addition to the milestones that the award inherits from its grant program.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager

The grant award isn't cancelled, and its start and end dates are set. The grant program manager can't add milestones to a cancelled award.

## About this task

What happens to a new milestone depends on the state of the award:

-   On a **Draft** award, the system creates the milestone in the **Draft** state. It moves to **Planned** when the grant program manager activates the award.
-   On an **Active** award, the milestone moves directly to **Planned**, and the system assigns it to the awardee. Document verification tasks are created for its deliverables, and the award contact is notified in the portal. A deliverable added to the milestone later gets its task as soon as it's added.

## Procedure

1.  Open the grant award and select the **Performance milestones** tab.

2.  Create a performance milestone.

3.  Enter a name, description, and due date for the milestone, and add its deliverables.

    The due date must fall between the award's start and end dates. On an **Active** award, the due date also can't be in the past. On a **Draft** award, the system accepts a past due date, but the grant program manager must update it before activating the award.

4.  Save the milestone.

    If the due date isn't valid, the system doesn't save the milestone and shows one of these messages:

    -   `Milestone due date can't be in the past.`
    -   `Milestone due date must fall within the award start and end dates. / Set the award start and end dates before giving a milestone a due date.`

## Result

The milestone now belongs to the award. On an **Active** award, the awardee can see it in the Grants Management portal and start work on it.

## What to do next

To activate a Draft award, every performance milestone needs a due date that isn't in the past. See [Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md).

**Related topics**  


[Performance milestones on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-milestones.md)

[Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md)

