---
title: Award management state model
description: Grants Management tracks three record types through their own lifecycles: the award, its disbursement records, and its performance milestones. Use this reference to look up supported states and transition triggers for each record type. It also covers record assignment and cancellation rules.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-gmp-post-award-state-model.html
release: brazil
topic_type: reference
last_updated: "2026-11-03"
reading_time_minutes: 7
keywords: [award management, state model, award lifecycle, disbursement states, milestone states, cancellation, reference]
breadcrumb: [Grants Management reference, Reference, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Award management state model

Grants Management tracks three record types through their own lifecycles: the award, its disbursement records, and its performance milestones. Use this reference to look up supported states and transition triggers for each record type. It also covers record assignment and cancellation rules.

## State flows

The following diagram shows how the award, its performance milestones, and its disbursements move between states. It also shows who each state is assigned to and whether each transition is a user action or a system action.

\[Omitted image "psds-gmp-post-award-state-flow.png"\] Alt text: State flow for a grant award, its performance milestones, and its disbursements.

## Award states

<table><thead><tr><th>

State

</th><th>

Reached when

</th></tr></thead><tbody><tr><td>

**Draft**

</td><td>

The grant program manager creates the award from a result notice that meets all of the following conditions: -   The proposal is **Funding confirmed**.
-   The applicant has acknowledged the result letter.
-   The case task is **Closed**.

</td></tr><tr><td>

**Active**

</td><td>

The grant program manager activates the award and all validations pass. The award stays in this state after its end date passes.

</td></tr><tr><td>

**Cancelled**

</td><td>

The grant program manager cancels the award from Draft.

</td></tr></tbody>
</table>## Activation preconditions

Activation is blocked until all of the following conditions are met:

-   Required award fields are complete.
-   The award has at least one performance milestone with a due date.
-   The award has at least one disbursement, and every disbursement has a due date.
-   The grant program manager selects a plan type.
-   No milestone or disbursement due date is in the past.

When two or more checks fail, they're reported together in one message.

The agency can also make a signed grant agreement a precondition. The system property `sn_svc_appl_pgm_mg.grant_agreement.required` controls this behavior. When set to `true`, the grant program manager must upload an agreement before activating the award. When set to `false`, all other checks still apply, including award dates and the disbursement plan.

## Award cancellation and fund reclaim

Cancelling an award reverses the funding committed to it. The allocated award amount returns to the grant program's remaining budget on the Funding allocation tab. The Allocated budget field is set to 0 on the award and the proposal. The proposal's funding status moves to **Funding reclaimed**; the proposal stays in the Award acknowledged state. The reason is posted as a comment the awardee can see, on both the award and the proposal.

**Important:**

The grant program manager can cancel an award only from **Draft**. Because child records are also in Draft at that point, the cascade cancels them without requiring a reason on each one.

## Disbursement record states

|State|Reached when|Assigned to|
|-----|------------|-----------|
|**Draft**|The disbursement plan generates the record while the award is in Draft.|Grant program manager|
|**Pending prerequisite**|The award moves to Active, cascading all Draft disbursements. A disbursement created directly under an Active award skips Draft and is created in this state.|Awardee|
|**In Progress**|The awardee submits the required information and any deliverables from the portal. For a disbursement with no deliverables, the awardee selects **Mark complete**.|Grant program manager|
|**Returned**|The grant program manager returns the record from In Progress or Overdue. The due date is cleared on the transition and the grant program manager must enter a new one before the awardee can resubmit.|Awardee|
|**Overdue**|The due date passes while the record is in Pending prerequisite or Returned. A scheduled job performs the transition.|Grant program manager|
|**Approved**|The grant program manager selects **Approve** to approve the disbursement review. This action is available in In Progress when the record has no deliverables or all deliverables are approved. Approval is never automatic. The approved amount is added to the award's Total disbursed amount when the record moves to Disbursed.|Grant program manager|
|**Rejected**|The grant program manager rejects the disbursement review from Pending prerequisite, In Progress, Approved, Overdue, or Returned, with a rejection reason. Terminal: the grant program manager can't edit the record, and the system cancels its deliverables.|Grant program manager|
|**Disbursed**|The grant program manager records that the agency paid the funds outside the application after approval. The system adds the approved amount to the award's Total disbursed amount. Terminal: the record is set to read-only.|Grant program manager|
|**Cancelled**|The grant program manager cancels the disbursement from Draft, Pending prerequisite, In Progress, Approved, Overdue, or Returned. See the cancellation rules. Terminal.|Grant program manager|

## Performance milestone states

|State|Reached when|Assigned to|
|-----|------------|-----------|
|**Draft**|The milestone is created while the award is in Draft.|Grant program manager|
|**Planned**|The award moves to Active, cascading all Draft milestones. A milestone created under an Active award skips Draft and is created in this state.|Awardee|
|**In Progress**|The awardee submits deliverables from Planned or Returned. For a milestone with no deliverables, the awardee selects **Mark complete**.|Grant program manager|
|**Returned**|The grant program manager returns the milestone from In Progress or Overdue. The due date is cleared and the grant program manager must enter a new one.|Awardee|
|**Overdue**|The due date passes while the milestone is in Planned or Returned. A scheduled job performs the transition. If the grant program manager moves the due date to a date after today, the milestone returns to Planned.|Grant program manager|
|**Completed**|When the grant program manager approves all deliverables, the milestone advances automatically from In Progress. Where the milestone has no deliverables, the grant program manager marks it Completed manually. This is a terminal state.|Unchanged|
|**Not completed**|The grant program manager sets **State** to Not completed from Planned, In Progress, Overdue, or Returned and enters a **Reason for Non-completion**, which the system posts as a comment. This is a terminal state. The record becomes read-only, and the system sends no email or portal notification.|Unchanged|
|**Cancelled**|The grant program manager cancels the milestone from Draft, Planned, In Progress, Overdue, or Returned. See the cancellation rules. This is a terminal state.|Not applicable|

**Warning:** As with disbursements, a milestone can't become **Overdue** from **Draft**.

A milestone with deliverables waits for the awardee to submit. A milestone with no deliverables has nothing to submit, so the awardee selects **Mark complete**, and the milestone moves to **In Progress**.

When the grant program manager sets a milestone to **Returned**, the system clears the due date. Until the grant program manager enters a new due date, the system doesn't save the Returned state, and the awardee still sees the milestone as In Progress.

## Cancellation rules

-   Cancelling a **Draft** milestone or disbursement needs no reason, because no work has happened on it yet.
-   Cancelling a milestone or disbursement from any state other than Draft needs a cancellation reason, for the audit trail.
-   A milestone's cancellation reason is posted as a comment the awardee can see; a disbursement's reason is kept in close notes.
-   Cancelling or rejecting a disbursement also cancels its deliverables.
-   Cancelling a milestone also cancels its document verification tasks.
-   Cancelling a **Draft** award cancels its Draft milestones and disbursements, without a reason on each one. No milestone or disbursement can go back to Draft once the award is active.

## Record editability

What the grant program manager can change on an award, a milestone, or a disbursement depends on the record's state.

|Record|What the grant program manager can edit|
|------|---------------------------------------|
|Grant award|In **Draft**, the grant program manager can edit the award and its disbursement plan, and can activate or cancel the award. After activation, the grant program manager can't change the disbursement plan or regenerate the schedule.|
|Performance milestone|The grant program manager can edit a milestone's deliverables only while it's in **Draft**. The grant program manager can't edit a milestone once it's Completed, Not completed, or **Cancelled**.|
|Disbursement|The grant program manager can edit a disbursement's deliverables only while it's in **Draft**. Once a disbursement is **Approved**, the grant program manager can't edit its allocated amount or Approved Amount. A **Disbursed** disbursement is read-only.|

## Award milestones and program timeline milestones

Grants Management has two separate milestone models.

|Model|Purpose|States|
|-----|-------|------|
|Award performance milestone|Obligations on a single award, with deliverables and review.|Draft, Planned, In Progress, Returned, Overdue, Completed, Not completed, Cancelled|
|Grant program timeline milestone|Pre-award program dates shown to applicants on the announcement.|Upcoming, Achieved, Missed|

**Related topics**  


[Award setup on a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-about.md)

[Configure performance milestones for a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-milestones.md)

[Configure the disbursement plan for a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-disbursement-plan.md)

