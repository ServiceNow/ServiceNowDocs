---
title: Edit the disbursement schedule for a grant program
description: Adjust the placeholder disbursements that the disbursement plan generated, or add new ones, including the percentage of funds, the linked milestone, and the deliverables for each one.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-gmp-award-setup-disbursement-schedule.html
release: brazil
topic_type: task
last_updated: "2026-11-03"
reading_time_minutes: 4
keywords: [disbursement schedule, placeholder disbursement, percentage fund allocated, linked milestone, award setup]
breadcrumb: [Configure the disbursement plan, Award setup, Configure the award: Award setup tab, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Edit the disbursement schedule for a grant program

Adjust the placeholder disbursements that the disbursement plan generated, or add new ones, including the percentage of funds, the linked milestone, and the deliverables for each one.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager

Define the disbursement plan first. See [Configure the disbursement plan for a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-disbursement-plan.md).

## About this task

The **Disbursement schedule** section lists the program's placeholder disbursements. Each card has a **Template** badge because it is a placeholder, not a real disbursement. The system applies the placeholders to each award as its disbursement template when it creates the award.

**Important:** If the grant program manager saves the disbursement plan again, the system deletes every placeholder in the schedule, including the ones that the grant program manager edited or added, and generates them again.

## Procedure

1.  Open the grant program, select the **Award setup** tab, and then select **Disbursements**.

    To add a placeholder, select **Add disbursement request**. To change one, select the edit icon on its card.

2.  Fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Short description|The name of the disbursement. The card uses it as its title. Generated placeholders are named **Disbursement 1**, **Disbursement 2**, and so on.|
    |Disbursement type|The type of the disbursement. The system sets it from the plan type \(Reimbursement, Scheduled, or Lump sum\) and the grant program manager can't change it, unless the plan type is **Custom**. For what each type is for, see the plan types table in [Configure the disbursement plan for a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-disbursement-plan.md).|
    |Percentage fund allocated|The share of the award's funds that this disbursement releases. Required.|
    |Linked Milestone|The performance milestone that the disbursement links to. For the milestones, see [Configure performance milestones for a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-milestones.md).|

    The system rejects a percentage that is zero or less, and a plan whose percentages add up to more than 100%. A total below 100% is allowed.

3.  To add a deliverable to the disbursement, select **Add deliverable**, and then enter the deliverable details.

    Each award created afterwards gets these deliverables with the placeholder.

4.  Save the disbursement.

5.  To delete a placeholder, select the delete icon on its card, and then confirm in the **Delete disbursement task** dialog box.


## Result

The disbursement schedule shows the placeholders that awards for this program start with.

**Note:** A disbursement can't be saved in these cases:

-   The percentage is zero or less.
-   The percentages of all the placeholders add up to more than 100%. The error message is `The sum of percentage fund allocation must not exceed 100% for all tasks. Adjust before saving.`

Change the percentages so that each is greater than zero and the total doesn't exceed 100% and then save again.

**Related topics**  


[Award setup on a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-about.md)

[How disbursements are generated from the award setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-award-setup-disbursement-generation.md)

[Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md)

[Grants Management date validations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-date-validation.md)

