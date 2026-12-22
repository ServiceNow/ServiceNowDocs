---
title: View award milestones and disbursements in the portal
description: Check what's due, what the awardee has submitted, and what the agency has approved by reviewing the award's milestones, deliverables, and disbursements in the Grants Management portal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-gmp-portal-view-milestones-disbursements.html
release: brazil
topic_type: task
last_updated: "2026-11-03"
reading_time_minutes: 3
keywords: [award milestones, deliverables, disbursements, My awards, Grants Management portal]
breadcrumb: [Award records in the portal, Grants Management portal, Grants Management Portal, Portals, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# View award milestones and disbursements in the portal

Check what's due, what the awardee has submitted, and what the agency has approved by reviewing the award's milestones, deliverables, and disbursements in the Grants Management portal.

## Before you begin

The agency must have activated the awardee's award. The agency publishes an award to the portal when it activates the award. See [Award records in the Grants Management portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-award-record.md).

Role required: `sn_gsm.business_contact`

## About this task

Milestones are the performance checkpoints the agency set for the award. Each milestone has deliverables, which are the documents the awardee provides for it. Disbursements are the scheduled or requested releases of funds.

## Procedure

1.  In the Grants Management portal, select **My awards**.

2.  Select the award to review.

3.  Select the **Milestones** tab.

    The tab lists the award's performance milestones, with each milestone's name, description, due date, and state. For what each state means, see [Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md). A submitted milestone shows the **In Progress** state. An **Overdue** milestone returns to **Planned** if the agency moves its due date to a date after today. Due dates fall between the award start and end dates. See [Grants Management date validations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-date-validation.md).

4.  Select a milestone to open it.

    The milestone lists its deliverables, and each deliverable shows a status badge.

    |Badge|When it appears|
    |-----|---------------|
    |Submitted|The milestone or disbursement is In Progress.|
    |Approved|The agency verified the deliverable, and the milestone is Completed or the disbursement is Approved or Disbursed.|
    |Rejected|The agency rejected the deliverable and returned the milestone or disbursement to the awardee, with a rejection reason and remarks.|
    |Past Due|The milestone or disbursement is Overdue. An alert on the deliverable page also tells the awardee that the due date has passed and the awardee didn't submit the required deliverables.|

5.  Return to the award record and select the **Disbursements** tab.

    The tab shows the disbursement plan summary with **Fund Type**, **Award total award amount**, Total disbursed amount, and the funding start and end dates. **Disbursement frequency** also appears when it has a value. The disbursement list shows each disbursement's number, linked milestone, type, due date, amount, and state. The state column uses the labels **Pending prerequisite** and **In Progress**, among others.

6.  Select a disbursement number to open the disbursement.

    The disbursement lists its deliverables with the same status badges. The disbursement header shows its **Allocated amount** and, once the disbursement is **Approved** or **Disbursed**, its **Approved amount**.


## What to do next

To provide the deliverables, see [Submit deliverables for a milestone or disbursement task](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-submit-deliverables.md). To request a reimbursement, see [Request a reimbursement in the portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-request-reimbursement.md).

**Related topics**  


[Performance milestones on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-milestones.md)

[Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md)

[Grants Management date validations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-date-validation.md)

