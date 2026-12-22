---
title: Change award states that can be edited
description: Allow more of an award, milestone, disbursement, or deliverable to be edited, or change the states in which edits are allowed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-gmp-change-editable-states.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 3
keywords: [record editability, editable states, access controls, UI Builder]
breadcrumb: [Foundation, Grants Management, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Change award states that can be edited

Allow more of an award, milestone, disbursement, or deliverable to be edited, or change the states in which edits are allowed.

## Before you begin

Role required: admin. Changing access controls also needs the security\_admin role.

## About this task

What a grant program manager can change on an award, a performance milestone, or a disbursement depends on the state of the record. For the states and what each allows, see Record editability in [Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md). Each procedure here changes one part of that behavior.

## Procedure

1.  Choose what to change.

    -   To allow the disbursement plan to be edited in more states, open the **Disbursement - List view** page in UI Builder. Select the disbursement plan card, and then open **Configure**. In **editableStates**, enter the state values in which the **Edit** button appears, separated by commas, for example `draft,active`.

        **Note:** These are the award's states \(draft, active, cancelled\), not the disbursement's.

        Leave the field empty to show the button in every state. Save the page.

    -   To allow deliverables to be edited after Draft, open the **Award setup**, **Performance milestones**, and **Disbursement** pages in UI Builder. On each deliverables component, clear **blockDeliverableEditAfterDraft**. A page can have more than one component, so change each of them. Save each page.
    -   To change the states in which a record can be edited, elevate your role to security\_admin. In the navigator filter, enter `sys_security_acl.list`. Filter **Operation** to **write** and **Name** to the table for the record: `sn_svc_appl_pgm_mg_grant_award_program` for a grant award, `sn_svc_appl_pgm_mg_milestone` for a performance milestone, or `sn_svc_appl_pgm_mg_disbursement_review_task` for a disbursement. Open each access control that applies to the role and edit its **Condition**. Select **Update**.
    **Important:** The states in the editability table come from access controls. Changing one changes what every user with that role can edit, so review the change with your security team first. A user can edit a record when any access control for one of their roles allows it, so change every access control that applies.


## Result

The **Edit** button appears in the states that you list, deliverables stay editable after Draft, or records become editable in the states that you set.

## What to do next

Some locks protect the award's funding totals and have no setting. Changing them requires a script change.

-   The disbursement plan can't be saved once a disbursement on the award is Approved or Disbursed.
-   The approved amount can't be more than the allocated amount. If it is, the save is refused with the message, for example `The approved amount can't be more than the allocated amount($1000000.00).`

**Parent Topic:**[Configure Grants Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-foundation.md)

**Previous topic:**[Change when reminders are sent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-change-reminder-schedule.md)

**Next topic:**[Assign user personas, roles, groups, and responsibilities in Grants Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-assign-user-roles-responsibilities.md)

**Related topics**  


[Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md)

[Set the award dates and disbursement plan](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-set-award-dates-plan.md)

[Change a notification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-change-notification.md)

