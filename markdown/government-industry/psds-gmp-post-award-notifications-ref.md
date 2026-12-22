---
title: Award management notifications
description: Workspace, email, and portal notifications sent when a grant award, milestone, or disbursement review task changes state or approaches a due date.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-gmp-post-award-notifications-ref.html
release: brazil
topic_type: reference
last_updated: "2026-12-02"
reading_time_minutes: 6
keywords: [grant award notifications, milestone notifications, disbursement notifications, portal notifications]
breadcrumb: [Grants Management reference, Reference, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Award management notifications

Workspace, email, and portal notifications sent when a grant award, milestone, or disbursement review task changes state or approaches a due date.

For the states themselves, see [Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md).

## Workspace and email notifications

The system sends workspace notifications to the user named in the record's **Assigned to** field. The assigned user switches between the grant program manager and the award contact as the state changes. Review notifications reach the grant program manager through the **Assigned to** field, not through a role. Award contacts receive only the two Due Soon workspace notifications, which the system sends while the record lists them in Assigned to. Otherwise they're notified in the Grants Management portal.

|Notification|Record|Sent when|
|------------|------|---------|
|Milestone Submitted|Performance milestone|The awardee submits a milestone for review for the first time.|
|Milestone Resubmitted|Performance milestone|The awardee resubmits a milestone that the grant program manager returned.|
|Milestone Due Date Missed|Performance milestone|A milestone's due date has passed. Sent on the first and second day after the due date only.|
|Milestone Due Soon|Performance milestone|A **Planned** or **Returned** milestone is due in the next one to five days. Goes to the award contact.|
|Disbursement Submitted|Disbursement review task|The awardee submits a disbursement request for review for the first time.|
|Disbursement Resubmitted|Disbursement review task|The awardee resubmits a disbursement request that the grant program manager returned.|
|Disbursement Overdue|Disbursement review task|A disbursement review task becomes Overdue from Pending prerequisite or Returned.|
|Disbursement Due Soon|Disbursement review task|A Pending prerequisite or Returned disbursement is due in the next one to five days. Goes to the award contact.|

The application also includes equivalent email notifications for milestone and disbursement due dates and state changes.

State-change emails go to the user named in the record's **Assigned to** field when a milestone moves to In Progress, and when a disbursement moves to In Progress or Overdue. A second state-change email also goes to the award contact's email address when a milestone moves to Overdue, Completed, Returned, or Cancelled. The award contact also receives an email when a disbursement moves to Approved, Rejected, Disbursed, or Cancelled.

The following table lists each email notification and who receives it.

|Notification|Sent when|Recipients|
|------------|---------|----------|
|Milestone State Change Email|A milestone moves to In Progress.|The user named in the milestone's Assigned to field|
|Milestone State Change Email To Contact|A milestone moves to Overdue, Returned, Completed, or Cancelled.|The assigned user and the award contact|
|Milestone Due Date Reminder|On each of the five days before the due date of a Planned or Returned milestone.|The assigned user and the award contact|
|Milestone Due Date Missed Email|One or two days after a milestone's due date passes.|The assigned user and the award contact|
|Disbursement State Change Email|A disbursement moves to In Progress or Overdue.|The user named in the disbursement's Assigned to field|
|Disbursement State Change Email - Contact|A disbursement moves to Approved, Rejected, Disbursed, or Cancelled. A returned disbursement sends no email; the awardee is notified in the portal.|The assigned user and the award contact|
|Disbursement Due Date Reminder|On each of the five days before the due date, while the disbursement is Pending prerequisite or Returned.|The assigned user and the award contact|
|Disbursement Due Date Missed Email|One or two days after a disbursement's due date passes.|The assigned user and the award contact|

## Portal notifications

The award contact receives these notifications in the Grants Management portal. For how they appear to the awardee, see [Award records in the Grants Management portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-award-record.md).

|Notification|When the awardee receives it|
|------------|----------------------------|
|Congratulations! Award is now active.|The agency activates the award.|
|New milestone added|A milestone on the active award moves to Planned, ready for the awardee to work on.|
|Milestone *number* is due in *n* days. Complete it to avoid it becoming overdue.|On each of the five days before the due date of a milestone in the Planned or Returned state. On the last day it reads "due in 1 day".|
|Milestone is now overdue and needs your attention.|A Planned or Returned milestone becomes Overdue.|
|Milestone *number* returned. Reason: reason.|The agency returns the milestone. The reason is the agency's remarks on the rejected deliverables. The message omits "Reason:" when the agency entered no remarks.|
|Milestone completed.|The agency completes the milestone.|
|New disbursement task added|A disbursement on the active award moves to Pending prerequisite, ready for the awardee to work on.|
|Disbursement *number* is due in *n* days. Complete it to avoid it becoming overdue.|On each of the five days before the due date of a disbursement in the Pending prerequisite or Returned state. On the last day it reads "due in 1 day".|
|Disbursement is now overdue and needs your attention.|A Pending prerequisite or Returned disbursement becomes Overdue.|
|Disbursement *number* returned. Reason: *reason*.|The agency returns the disbursement. The reason is the agency's remarks on the rejected deliverables. The message omits "Reason:" when the agency entered no remarks.|
|Disbursement approved|The agency approves the disbursement.|
|Disbursement complete.|The agency records the disbursal of the funds.|

**Note:** Daily scheduled jobs raise the overdue notifications, not the due date passing itself. Two daily jobs set the Overdue state: Set Milestone state to Missed and Set Disbursement Task state to Overdue.

## Scheduled jobs

These scheduled jobs set the **Overdue** state and send the reminders and overdue notices.

|Job|Runs|What it does|
|---|----|------------|
|Set Milestone state to Missed|Daily|Moves milestones whose due date has passed from **Planned** or **Returned** to Overdue.|
|Set Disbursement Task state to Overdue|Daily|Moves disbursement review tasks whose due date has passed from **Pending prerequisite** or **Returned** to Overdue.|
|Daily Milestone Due Date Check|Daily at 03:30 UTC|Sends a due soon reminder by email, in the portal and in the workspace for each **Planned** or **Returned** milestone that's due in the next one to five days.|
|Check for Overdue Milestones|Daily at 03:30 UTC|Sends an overdue notice for each milestone that's one or two days past its due date.|
|Daily Disbursement Due Date Check|Daily at 03:30 UTC|Sends a due soon reminder by email, in the portal and in the workspace for each disbursement in **Pending prerequisite** or **Returned** that's due in the next one to five days.|
|Check for Overdue Disbursement|Daily at 03:30 UTC|Sends an overdue notice for each disbursement that's one or two days past its due date. The two state jobs run daily with no fixed time. 03:30 UTC applies only to the four reminder and overdue-notice jobs.|

**Related topics**  


[Grant award records in the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-grant-award-record.md)

[Performance milestones on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-milestones.md)

[Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md)

[Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md)

