---
title: Add a disbursement to a grant award
description: Add a disbursement to a Draft or Active grant award, in addition to the disbursements that the award gets from its grant program.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-using-gmp-add-award-disbursement.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 3
keywords: [add disbursement, award disbursement, disbursement review task]
breadcrumb: [Grant award records in the workspace, Administer grant awards, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add a disbursement to a grant award

Add a disbursement to a Draft or Active grant award, in addition to the disbursements that the award gets from its grant program.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager

The award is in the **Draft** or **Active** state. The grant program manager can't add a disbursement to a cancelled award.

This task adds a disbursement to the plan of an award that already exists. To change the plan itself, see [Set the award dates and disbursement plan](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-set-award-dates-plan.md).

## Procedure

1.  Open the grant award and select the **Disbursement** tab.

2.  Above the **Disbursement Review Task** list, select **New**.

    The **Create New Disbursement Review Task** form opens.

3.  Fill in the fields on the **Details** tab.

    |Field|Description|
    |-----|-----------|
    |**Name**|Required. A name for the disbursement, for example `Disbursement 3`.|
    |**State**|Read-only. A new disbursement shows **Draft**. On an **Active** award, the disbursement moves to **Pending prerequisite** when the grant program manager saves it.|
    |**Type**|Required. The disbursement type: **Reimbursement**, **Scheduled**, or **Lump sum**. It's set to match the award's disbursement plan, and the grant program manager can change it only when the plan type is **Custom**.|
    |**Linked milestone**|Optional. Links an existing performance milestone of this award to the disbursement review task. The grant program manager can select only the performance milestones of this award.|
    |**Assigned to**|Set by the system from the state, so the system replaces a value that the grant program manager enters when the record saves: to the grant program manager while it's in **Draft**, and to the award contact when it moves to **Pending prerequisite**.|
    |**Allocated amount**|Required. The amount allocated to this disbursement, in the award's currency. The amount must be greater than zero, or `Allocated amount must be greater than zero.` appears. If the amount, together with the award's other disbursements that aren't **Cancelled** or **Rejected**, exceeds the award's allocated award amount, the system blocks the save and shows an error message.|
    |**Due date**|Required. The date by which the disbursement is due. It must fall within the award's start and end dates.|
    |**Description**|Optional. Details about the disbursement.|

4.  Optional: To add a deliverable that the awardee must submit, select **Add deliverable**, enter a **Deliverable description**, and select a **Template** if the awardee must follow one.

    Deliverables are optional. Each deliverable on a disbursement needs a description, and the descriptions must be different from each other.

5.  Select **Save**.

    On a **Draft** award, the system creates the disbursement in **Draft** and assigns it to the grant program manager. On an **Active** award, it moves to **Pending prerequisite**, and the system assigns it to the award contact.


## Result

The disbursement now belongs to the award. If its due date has passed by the time the grant program manager activates the award, the error message lists the disbursement number as a link that opens the record. See [Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md).

**Related topics**  


[Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md)

[Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md)

