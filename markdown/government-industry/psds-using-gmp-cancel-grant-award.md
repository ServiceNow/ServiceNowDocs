---
title: Cancel a grant award and reclaim its funds
description: A grant program manager can cancel a Draft grant award that won't go ahead, so that its allocated funds return to the grant program's remaining budget. After the grant program manager activates an award, the grant program manager can't cancel it. To stop work on one performance milestone of an active award, cancel the milestone instead. See Cancel a milestone or disbursement.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-using-gmp-cancel-grant-award.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 2
keywords: [cancel grant award, reclaim award funds, funding reclaimed]
breadcrumb: [Grant award records in the workspace, Administer grant awards, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Cancel a grant award and reclaim its funds

A grant program manager can cancel a Draft grant award that won't go ahead, so that its allocated funds return to the grant program's remaining budget. After the grant program manager activates an award, the grant program manager can't cancel it. To stop work on one performance milestone of an active award, cancel the milestone instead. See Cancel a milestone or disbursement.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager or sn\_svc\_appl\_pgm\_mg.grant\_program\_director

The award is in the **Draft** state.

## About this task

An award might not go ahead if, for example, the applicant withdraws after acknowledging the result letter or becomes ineligible before the grant program manager activates the award. The grant program manager can cancel an award only while it's in the **Draft** state. Cancelling can't be undone.

## Procedure

1.  Open the Draft award.

    For how to reach an award, see [Grant award records in the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-grant-award-record.md).

2.  Select **Cancel award** from the overflow menu in the award header.

    The **Cancel award and reclaim funds** dialog box opens. It explains that cancelling returns the award's allocated funds to the grant program's remaining budget, cancels all of the award's performance milestones and disbursements, and can't be undone.

3.  In the **Reason for cancellation** field, enter why the grant program manager is cancelling the award.

    The reason is required.

4.  Select **Cancel award**.

    To leave the award in **Draft**, select **Keep award** instead.


## Result

The message `Award cancelled successfully.` appears, and the award moves to the **Cancelled** state. When the grant program manager cancels the award:

-   The award's allocated amount is returned to the remaining budget on the grant program's **Funding allocation** tab.
-   The funding status of the proposal changes from **Funding confirmed** to **Funding reclaimed**. The proposal stays in the Award acknowledged state.
-   The Allocated budget field is set to 0 on both the award and the proposal.
-   The award's performance milestones and disbursements are cancelled.
-   The reason is posted as a comment that the awardee can see.

If the message `Unable to cancel this award. It may already be cancelled or not in draft state.` appears, the award was already cancelled or is no longer in the **Draft** state.

**Related topics**  


[Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md)

[Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md)

