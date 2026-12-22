---
title: Configure performance milestones for a grant program
description: Add the performance milestones that each award of a grant program starts with, and the deliverables for each milestone.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-gmp-award-setup-milestones.html
release: brazil
topic_type: task
last_updated: "2026-11-03"
reading_time_minutes: 4
keywords: [performance milestone, milestone deliverables, award setup, award management]
breadcrumb: [Award setup, Configure the award: Award setup tab, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure performance milestones for a grant program

Add the performance milestones that each award of a grant program starts with, and the deliverables for each milestone.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager

## About this task

A performance milestone is a checkpoint in an award's performance period, such as an interim or final report. The awardee must complete each milestone, and the grant program manager reviews it. Each milestone can have deliverables, which are the documents that the awardee submits.

The grant program manager configures performance milestones on the Award setup tab after the grant program manager creates the grant program. They aren't part of the Setup playbook. Once created, the grant program manager can edit them throughout the duration of the program.

When the system creates an award, it applies the program's performance milestone template, with its deliverables, to the award. The grant program manager can set the due dates for these milestones between the award start and end dates. The grant program manager sets due dates on each award's milestones, not on the **Award setup** tab.

**Note:** Performance milestones aren't the same as the key milestones the grant program manager adds when defining the program. Key milestones are dates on the grant program's timeline that applicants see on the announcement, and they move through **Upcoming**, **Achieved**, and **Missed**. Performance milestones are obligations on a single award, with deliverables that the awardee submits and the grant program manager reviews. For a comparison, see [Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md).

## Procedure

1.  Navigate to **All** &gt; **Public Sector Workspace**.

2.  Navigate to **Lists** &gt; **Grant Programs** &gt; **My grant programs** and open a running grant program.

3.  Select the **Award setup** tab.

    The **Performance milestones** section opens by default.

4.  Select **Add milestone**.

5.  On the milestone card, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|The name of the milestone. The card uses it as its title.|
    |Type|The milestone type. The system sets it to Performance milestone, and the grant program manager can't change it.|
    |Description|A description of the milestone. The card shows it under the title.|

    After the grant program manager saves the milestone, the card also shows its **Number** and **Type**.

6.  To add a deliverable, select **Add deliverable** and fill in the details.

    |Field|Description|
    |-----|-----------|
    |**Deliverable Description**|A description of the deliverable. The card shows it under the title.|
    |**Template**|Select a deliverable template from the drop-down list. To create a template, see [Create a document template for Grants Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-create-doc-template.md).|

    A milestone with no deliverables shows **No deliverables**. A milestone can have more than one deliverable.

7.  Save the milestone.

    If a required field is missing, an error message appears, and the system doesn't save the milestone until the grant program manager completes the field.

8.  Repeat steps 4 to 7 to add more performance milestones.

9.  To remove a milestone, select the delete icon on its card, and then confirm in the **Confirm delete milestone** dialog box.


## Result

The grant program has performance milestones, listed on cards with the newest first. Award records created after these milestones are saved start with these milestones. On a new award, the inherited milestones start in the **Draft** state.

## What to do next

Define the disbursement plan: [Configure the disbursement plan for a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-disbursement-plan.md).

**Related topics**  


[Award setup on a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-about.md)

[Performance milestones on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-milestones.md)

[Grants Management date validations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-date-validation.md)

[Create a document template for Grants Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-create-doc-template.md)

