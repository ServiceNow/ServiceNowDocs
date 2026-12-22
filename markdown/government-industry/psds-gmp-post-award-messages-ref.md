---
title: Award management messages
description: The error, warning, confirmation, and success messages that appear as you work with a grant award, its performance milestones, and its disbursements, with when each one appears.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-gmp-post-award-messages-ref.html
release: brazil
topic_type: reference
last_updated: "2026-12-02"
reading_time_minutes: 8
keywords: [grant award messages, error messages, validation messages]
breadcrumb: [Grants Management reference, Reference, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Award management messages

The error, warning, confirmation, and success messages that appear as you work with a grant award, its performance milestones, and its disbursements, with when each one appears.

An error message stops the action that you tried. In the messages, italic text such as *number* stands for a value that the system fills in. For the notifications that the system sends, see [Award management notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-notifications-ref.md).

## Award

These messages appear while you create, activate, or cancel a grant award.

<table id="psds-gmp-post-award-messages-ref-table-award-dates"><thead><tr><th>

Message

</th><th>

When it appears

</th></tr></thead><tbody><tr><td>

Award start date must occur before the award end date.

</td><td>

The start date is on or after the end date.

</td></tr><tr><td>

Award end date must occur after the award start date.

</td><td>

The end date is on or before the start date.

</td></tr><tr><td>

Award start date must fall within the grant program's start and end dates.

</td><td>

The start date is outside the grant program's period.

</td></tr><tr><td>

An agreement that is published on an Active award can't be deleted.

</td><td>

You try to delete the grant agreement document while the award is Active.

</td></tr></tbody>
</table><table id="psds-gmp-post-award-messages-ref-table-award-activate"><thead><tr><th>

Message

</th><th>

When it appears

</th></tr></thead><tbody><tr><td>

Cannot activate award. The award can't be activated because *reason*

</td><td>

You select Activate award and one check fails. The reason is one of: the required award fields aren't complete; it has no performance milestone with a due date; one or more disbursements are missing a due date; the signed grant agreement hasn't been uploaded; the disbursement plan isn't configured; the performance milestone due dates listed are in the past; or the disbursement due dates listed are in the past. The past due dates are listed as links to the records.

</td></tr><tr><td>

Cannot activate award. Resolve the following before you activate this award:

</td><td>

You select Activate award and two or more checks fail. One item is listed for each failed check: Complete the required award fields. Add at least one performance milestone with a due date. Set due dates on all disbursements. Upload the signed grant agreement. Configure the disbursement plan. Update the past-due performance milestone due dates, and Update the past-due disbursement due dates, each followed by links to the records.

</td></tr><tr><td>

Unable to activate this award. It may already be active or not in draft state.

</td><td>

All checks pass but the award can't be activated.

</td></tr><tr><td>

Award activated successfully.

</td><td>

The award is activated.

</td></tr></tbody>
</table><table id="psds-gmp-post-award-messages-ref-table-award-cancel"><thead><tr><th>

Message

</th><th>

When it appears

</th></tr></thead><tbody><tr><td>

Unable to cancel this award. It may already be cancelled or not in draft state.

</td><td>

The award can't be cancelled.

</td></tr><tr><td>

Award cancelled successfully.

</td><td>

The award is cancelled. The page reloads.

</td></tr></tbody>
</table><table id="psds-gmp-post-award-messages-ref-table-award-dialogs"><thead><tr><th>

Message

</th><th>

When it appears

</th></tr></thead><tbody><tr><td>

You are about to activate this award. Once you confirm, it will be published in the applicant's portal and they can view the details. Are you sure to proceed?

</td><td>

You select Activate award. Select Confirm to activate the award or Cancel to leave it in Draft.

</td></tr><tr><td>

Cancel award and reclaim funds

This action returns the award's allocated funds to the grant program's remaining budget so they can be re-awarded, and also cancels all performance milestones and disbursements. This can't be undone.

</td><td>

You select Cancel award. Enter the reason in Reason for cancellation. \(required\), then select Cancel award to cancel or Keep award to leave the award unchanged.

</td></tr></tbody>
</table><table id="psds-gmp-post-award-messages-ref-table-award-activity"><thead><tr><th>

Message

</th><th>

When it appears

</th></tr></thead><tbody><tr><td>

Award cancelled. Reason: *reason*

</td><td>

Added to the award's activity stream when the award is cancelled.

</td></tr><tr><td>

Funding reclaimed - the associated award was cancelled. Reason: *reason*

</td><td>

Added to the linked proposal's activity stream when the award is cancelled.

</td></tr></tbody>
</table>## Disbursement plan and generation

These messages appear when you save the disbursement plan on an award or when the system generates disbursements from it.

<table id="psds-gmp-post-award-messages-ref-table-plan-plan"><thead><tr><th>

Message

</th><th>

When it appears

</th></tr></thead><tbody><tr><td>

Cannot save disbursement plan. Some disbursements may already be processed. Edit the remaining disbursement details individually or contact your admin.

</td><td>

You change a plan field while any disbursement is Approved or Disbursed.

</td></tr><tr><td>

Percentage fund allocated must be greater than zero.

The sum of percentage fund allocation must not exceed 100% for all tasks. Adjust before saving.

</td><td>

You save the disbursement schedule with percentages that are zero, or total more than 100%.

</td></tr></tbody>
</table><table id="psds-gmp-post-award-messages-ref-table-plan-generate"><thead><tr><th>

Message

</th><th>

When it appears

</th></tr></thead><tbody><tr><td>

Set the award start and end dates before generating disbursements.

The award end date must be after the award start date.

Select a disbursement schedule before generating disbursements.

Select a fund distribution type before generating disbursements.

The disbursement due day must be between 1 and 31.

The award period is shorter than the selected disbursement schedule.

No disbursements could be generated for the award period and disbursement schedule.

</td><td>

The system can't generate disbursements from the plan.

</td></tr><tr><td>

Only *created* of *total* disbursements were created. Save the plan again to retry.

</td><td>

The system creates only some of the disbursements.

</td></tr><tr><td>

Disbursements can be regenerated only while the award is in Draft.

</td><td>

You change the plan on an award that isn't in Draft.

</td></tr><tr><td>

Disbursements not generated

Disbursements could not be generated. Try again or contact your administrator.

</td><td>

Generation fails.

</td></tr></tbody>
</table>## Performance milestones

These messages appear when you create, change, or delete a performance milestone.

<table id="psds-gmp-post-award-messages-ref-table-milestone-msgs"><thead><tr><th>

Message

</th><th>

When it appears

</th></tr></thead><tbody><tr><td>

Milestone due date can't be in the past.

</td><td>

You enter or change a due date that is in the past, and the award is Active.

</td></tr><tr><td>

Milestone due date must fall within the award start and end dates.

</td><td>

The due date is outside the award period.

</td></tr><tr><td>

Cannot create a milestone under a cancelled or closed award.

</td><td>

You add a milestone to a cancelled or closed award.

</td></tr><tr><td>

System error - Overdue cannot be triggered from Draft state.

</td><td>

You move a milestone from Draft to Overdue.

</td></tr><tr><td>

Cannot delete milestone. Performance milestones can be deleted only in 'draft' states.

</td><td>

You delete a milestone that isn't in Draft.

</td></tr><tr><td>

Cannot delete milestone. Too many milestones are selected. Select fewer milestones and try again.

</td><td>

You select too many milestones to delete at once.

</td></tr><tr><td>

Cannot delete milestone. You don't have permission to delete milestone *number*.

You don't have permission to delete one or more of the selected milestones.

</td><td>

You don't have access to delete the milestone, or one of the selected milestones.

</td></tr><tr><td>

Deleting this milestone will permanently delete its contents.

</td><td>

You select Delete on a milestone. This is a confirmation.

</td></tr><tr><td>

The selected milestone\(s\) have been successfully deleted.

</td><td>

The milestones are deleted.

</td></tr></tbody>
</table>## Disbursements

These messages appear when you create, change, approve, disburse, or delete a disbursement.

<table id="psds-gmp-post-award-messages-ref-table-disb-msgs"><thead><tr><th>

Message

</th><th>

When it appears

</th></tr></thead><tbody><tr><td>

Amount exceeds total approved budget.

This disbursement request, with prior requests, exceeds the amount approved for this \(*award number*\). Remaining allocation: \(*remaining*\).

</td><td>

You change the amount and the total of the award's disbursements, not counting Cancelled and Rejected ones, is more than the award's Total awarded amount. The message appears for requests from the portal and for edits in the workspace.

</td></tr><tr><td>

Amount must not be zero.

</td><td>

A recipient enters an amount of 0 on the reimbursement request form in the portal.

</td></tr><tr><td>

Disbursement due date can't be in the past.

</td><td>

You enter or change a due date that is in the past, and the award is Active.

</td></tr><tr><td>

Disbursement task due date must fall within the award start and end dates.

Disbursement due date must fall within the award start and end dates.

</td><td>

The due date is outside the award period.

</td></tr><tr><td>

Cannot create a disbursement task under a cancelled or closed award.

</td><td>

You add a disbursement to a cancelled or closed award.

</td></tr><tr><td>

System error - Overdue cannot be triggered from Draft state.

</td><td>

You move a disbursement from Draft to Overdue.

</td></tr><tr><td>

Cannot save disbursement task. *error message*

</td><td>

A disbursement can't be saved. The reason follows the first sentence.

</td></tr><tr><td>

Unable to save disbursement.

</td><td>

Creating a disbursement in the workspace fails.

</td></tr><tr><td>

Cannot delete disbursement. Disbursements can be deleted only in 'draft' states.

Too many disbursements are selected. Select fewer disbursements and try again.

You don't have permission to delete disbursement *number*.

You don't have permission to delete one or more of the selected disbursements.

</td><td>

A delete is blocked.

</td></tr><tr><td>

The selected disbursement\(s\) have been successfully deleted.

</td><td>

The disbursements are deleted.

</td></tr></tbody>
</table><table id="psds-gmp-post-award-messages-ref-table-disb-approve"><thead><tr><th>

Message

</th><th>

When it appears

</th></tr></thead><tbody><tr><td>

Select whether the approved amount is the same as the allocated amount.

The allocated amount isn't available yet. Try again.

Enter a valid approved amount.

Enter a reason for the different approval amount.

Enter an approved amount greater than 0.

</td><td>

You select Confirm approval in the Approve disbursement task dialog box and an answer or amount is missing or not valid.

</td></tr><tr><td>

The approved amount can't be more than the allocated amount \(*allocated amount*\).

</td><td>

The approved amount is more than the allocated amount.

</td></tr><tr><td>

Unable to approve the disbursement task. Try again.

</td><td>

The approval can't be saved.

</td></tr><tr><td>

The approved amount isn't available yet. Try again.

Unable to complete the fund disbursal. Try again.

</td><td>

You select Confirm disbursal and the approved amount is missing, or the disbursement can't be saved.

</td></tr></tbody>
</table><table id="psds-gmp-post-award-messages-ref-table-disb-dialogs"><thead><tr><th>

Message

</th><th>

When it appears

</th></tr></thead><tbody><tr><td>

Is the approved amount same as the allocated amount \(*allocated amount*\)?

</td><td>

You select Approve. Select Yes, or No and then enter the approved amount and Reason for a different approval amount. Then select Confirm approval, or Cancel approval to leave the disbursement as it is.

</td></tr><tr><td>

Before confirming, make sure the funds are already disbursed from your financial system to the recipient. This cannot be undone.

</td><td>

You select Complete fund disbursal. Select Confirm disbursal, or Cancel disbursal to leave the disbursement as it is.

</td></tr><tr><td>

Ready to approve.

This disbursement task is ready to be approved.

</td><td>

A banner on a disbursement that you can approve.

</td></tr><tr><td>

Disburse funds.

Select Complete fund disbursal to review the disbursed amount and notify recipients.

</td><td>

A banner on an approved disbursement.

</td></tr></tbody>
</table>**Related topics**  


[Award management notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-notifications-ref.md)

[Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md)

[Approved Amount on a disbursement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-disbursement-approved-amount.md)

[Grants Management date validations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-date-validation.md)

