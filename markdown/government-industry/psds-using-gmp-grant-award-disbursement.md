---
title: Disbursements on a grant award
description: The Disbursement tab of a grant award holds the disbursement plan that governs how the agency releases funds to the awardee, and the individual disbursement review tasks that track each release.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-using-gmp-grant-award-disbursement.html
release: brazil
topic_type: concept
last_updated: "2026-11-03"
reading_time_minutes: 7
keywords: [grant award disbursement, disbursement plan, disbursement schedule, disbursement review task]
breadcrumb: [Grant award records in the workspace, Administer grant awards, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Disbursements on a grant award

The **Disbursement** tab of a grant award holds the disbursement plan that governs how the agency releases funds to the awardee, and the individual disbursement review tasks that track each release.

## The disbursement plan

**Note:** Each award has its own disbursement plan, copied from the grant program's plan when it creates the award. The grant program manager can change it while the award is in **Draft**. See [Set the award dates and disbursement plan](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-set-award-dates-plan.md).

The disbursement plan is populated when the award is created and contains the following fields.

|Field|Description|
|-----|-----------|
|Plan type|How funds are released: **Reimbursement**, **Scheduled**, **Lump sum**, or **Custom**.|
|Disbursement frequency|How often the agency releases funds: **Weekly**, **Monthly**, **Quarterly**, **Bi-Annually**, **Annually**, or **Ad-hoc**. The Edit Disbursement Plan form labels this field Disbursement schedule. It's set on the award only, not on the program's Award setup tab.|
|Fund distribution type|Whether each disbursement is for an **Equal** share of the award or a **Custom** amount.|
|Due date \(per period\)|The day of the month, in the last month of each period, on which each scheduled disbursement falls due \(1 to 31\).|
|Total allocated award amount|The total funding committed to this award. Read-only.|
|Total disbursed amount|The sum of the approved amounts of the award's disbursements that have moved to the **Disbursed** state. Read-only and maintained by the system.|

The award's start and end dates bound the plan's performance period, and the disbursement schedule runs on those dates.

The tab shows the plan card above the **Disbursement Review Task** list, which has a **New** button. The list shows **Number**, **Type**, **Due date**, **Name**, **State**, **Allocated amount**, **Approved amount**, **Linked milestone** and **Assigned to**.

The grant program manager can edit the plan from the **Disbursement** tab only while the award is in the **Draft** state. In the **Edit Disbursement Plan** card, select **Save plan** to keep the changes. To add a disbursement, see [Add a disbursement to a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-add-award-disbursement.md).

The plan type and fund distribution type that a grant program's awards start with on the program's **Award setup** tab. See [Award setup on a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-about.md). The grant program manager sets the disbursement frequency and due day on each award. The values on an individual award govern that award.

For how the grant program manager configures the disbursement plan on the grant program, see [Configure the disbursement plan for a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-disbursement-plan.md). For how the system generates the schedule from the plan, see [How disbursements are generated from the award setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-award-setup-disbursement-generation.md).

## Disbursement review tasks

Each individual fund release on an award is a disbursement review task. A task records the allocated amount, the share of the award it represents, and the milestone it depends on.

|Field|Description|
|-----|-----------|
|Number|Disbursement number, with the `DSB` prefix. Read-only.|
|Name|The name of the disbursement.|
|Program|Grant award that the disbursement belongs to.|
|Disbursement type|**Scheduled**, **Lump sum**, or **Reimbursement**. Set to match the disbursement plan, and editable only when the plan type is **Custom**.|
|Allocated amount|The amount of funding this disbursement releases.|
|Approved amount|Amount that the grant program manager approved for release. Set when the disbursement is approved and shown from the Approved state onward.|
|Linked Milestone|Links an existing performance milestone to the disbursement review task. The grant program manager can select only performance milestones that belong to the same award. See [Performance milestones on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-milestones.md).|
|Due date|The date the disbursement falls due.|
|State|Where the disbursement has reached in its review. See [Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md).|
|Assigned to|The grant program manager named as Program lead on the grant program, or the award contact, whoever must act next. The field is set from the state, so a value entered by hand is replaced when the record is saved.|

Changes to disbursement records are audited.

Linking a disbursement to a milestone records which milestone the payment relates to. It doesn't hold the payment back until the Grant Program Manager accepts the milestone.

The grant program manager can edit a disbursement's deliverables only while the disbursement is in the **Draft** state.

Rejecting a deliverable doesn't return the disbursement to the awardee by itself. To return or reject a disbursement, see [Review a submitted disbursement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-review-award-disbursement.md).

To handle an **Overdue** disbursement, see [Handle an overdue milestone or disbursement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-handle-overdue-records.md). To cancel a disbursement, see [Cancel a milestone or disbursement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-cancel-milestone-disbursement.md).

Only a disbursement that moves to the **Disbursed** state adds its approved amount to the award's Total disbursed amount.

## Disbursements and award activation

Activating an award publishes its payment schedule to the awardee, so the system checks the disbursement information first.

For the full set of activation checks, see [Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md).

**Note:** To activate an award, it needs a plan type and at least one disbursement. The disbursements can add up to less than 100% of the allocated award amount.

**Related topics**  


[Grant award records in the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-grant-award-record.md)

[Performance milestones on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-milestones.md)

[Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md)

[Approve a disbursement and set the Approved Amount](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-approve-disbursement.md)

[Configure the disbursement plan for a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-disbursement-plan.md)

[How disbursements are generated from the award setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-award-setup-disbursement-generation.md)

[Add a disbursement to a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-add-award-disbursement.md)

