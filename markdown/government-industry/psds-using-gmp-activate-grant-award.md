---
title: Activate a grant award
description: Activate a grant award to publish it to the awardee and start the award's performance period. The award is checked for completeness first and stays in the Draft state until every check passes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-using-gmp-activate-grant-award.html
release: brazil
topic_type: task
last_updated: "2026-11-03"
reading_time_minutes: 4
keywords: [activate grant award, award activation, award validation, publish award to awardee]
breadcrumb: [Grant award records in the workspace, Administer grant awards, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Activate a grant award

Activate a grant award to publish it to the awardee and start the award's performance period. The award is checked for completeness first and stays in the **Draft** state until every check passes.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager or sn\_svc\_appl\_pgm\_mg.grant\_program\_director

The award must be in the **Draft** state. The **Activate award** button isn't available in any other state. A Draft award shows the banner "Prerequisites for award activation" until the milestone and disbursement due dates are complete.

## About this task

Activating an award is the point at which it becomes visible to the awardee, so the system validates the award first. If anything is missing, the activation fails and the award remains in **Draft** so the grant program manager can fix it.

## Procedure

1.  Open the grant award to activate.

2.  Review the award's tabs to confirm the award is complete.

    See [Grant award records in the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-grant-award-record.md) for what each tab holds.

3.  Select **Activate award**.

4.  In the **Activate Award** confirmation, select **Confirm**.

    The confirmation explains that the system will publish the award to the awardee in the Grants Management portal, and reminds the grant program manager to add any deliverables before activating.

    If every check passes, the award moves to the **Active** state and the message **Award activated successfully.** appears.

    If any of the checks fail, the award stays in **Draft** and an appropriate error message appears.


## Result

Activating the award also moves its draft content into play. Draft performance milestones become **Planned** and draft disbursement review tasks become **Pending prerequisite**, which is the state in which the awardee can act on them. Document verification tasks are created for the award's milestones and disbursements from their required-document lists, so the awardee knows what to supply.

**Note:** Activation doesn't change existing milestones and disbursements that are already past the draft stage.

The following checks run when the grant program manager activates an award. The award also needs at least one disbursement.

|Message|What to do|
|-------|----------|
|Complete the required award fields.|Set the award start date and the award end date on the **Details** tab.|
|Add at least one performance milestone with a due date.|Add a performance milestone, and provide a due date for every milestone on the award.|
|Update the past-due performance milestone due date\(s\)|Move the listed milestones' due dates into the future. The message links to each milestone.|
|Configure the disbursement plan.|Select a plan type on the **Disbursement** tab.|
|Set due dates on all disbursements.|Provide a due date for every disbursement on the award.|
|Update the past-due disbursement due date\(s\)|Move the listed disbursements' due dates into the future. The message links to each disbursement.|
|Upload the signed grant agreement.|Upload the signed agreement on the **Grant agreement** tab. This check runs only when the grant agreement is required. It checks that a document is uploaded, not that it's signed.|

**Important:** The sn\_svc\_appl\_pgm\_mg.grant\_agreement.required system property controls whether a signed grant agreement is required before activation. The property ships as `false`, so by default the grant program manager can activate an award without an agreement document. Set it to `true` to enforce the check. Don't delete the property to turn the check off. If the property record is missing, the system treats the check as turned on. To turn the check off, set the value to `false`.

## What to do next

The grant program manager can cancel a draft award that shouldn't proceed instead of activating it. Select **Cancel award** from the overflow menu in the award header. Like activation, this option is available only while the award is in **Draft**. For the steps and everything that changes, see [Cancel a grant award and reclaim its funds](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-cancel-grant-award.md).

**Related topics**  


[Grant award records in the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-grant-award-record.md)

[Manage grant agreement documents on an award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-agreement.md)

[Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md)

[Award records in the Grants Management portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-award-record.md)

[Cancel a grant award and reclaim its funds](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-cancel-grant-award.md)

