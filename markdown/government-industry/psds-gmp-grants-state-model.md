---
title: Grants Management state model
description: Look up the states of every Grants Management record, from program setup through award management, and what moves each record from one state to the next.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-gmp-grants-state-model.html
release: brazil
topic_type: reference
last_updated: "2026-12-14"
reading_time_minutes: 13
keywords: [state model, grant program states, proposal states, merit review task states, funding decision, reference]
breadcrumb: [Grants Management reference, Reference, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Grants Management state model

Look up the states of every Grants Management record, from program setup through award management, and what moves each record from one state to the next.

This reference covers every Grants Management record that has a state, from program setup through award management. For the award, performance milestone and disbursement states, see [Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md).

## Lifecycle overview

Grants Management work happens in four stages. Each stage has its own records, and each record type has its own states. A record in one stage often starts the next: a grant program that's accepting proposals receives proposals, and a proposal whose result letter the applicant acknowledges becomes an award.

|Stage|What happens|Records with states|
|-----|------------|-------------------|
|Program setup and publication|The grant program manager sets up the grant program, gets it approved, and publishes it to the Grants Management portal.|Grant program, program timeline milestone|
|Proposal intake and review|Applicants submit proposals. The grant program manager screens them and sends them to merit reviewers for scoring.|Proposal, merit review task|
|Funding decision and results|The grant program manager submits a funding proposal, the grant program director approves or rejects it, and result letters go to applicants.|Proposal, funding allocation review task, result letter task|
|Award management|The grant program manager creates and activates awards. The awardee works through performance milestones and disbursements.|Award, performance milestone, disbursement|

\[Omitted image "psds-gmp-grants-lifecycle.png"\] Alt text: The four stages of Grants Management, with the main states of each record in each stage.

In the stage diagrams, a solid arrow is a user action and a dashed arrow is a system action. System actions include a date being reached, a rule, or a change on a related record. The label in a state shows who the record is assigned to in that state. A double outline marks a terminal state.

## Who acts on records

-   **Grant program manager:** An internal user who works in the workspace. Sets up programs, screens proposals, manages merit review, builds funding proposals, releases result letters, and manages awards.
-   **Grant program director:** An internal user who approves or rejects funding proposals. A grant program director, or an approver from the internal program team, approves a grant program before it's published.
-   **Merit reviewer:** An external reviewer who works in the Reviewer Service Portal. Scores the proposals in their merit review tasks, or declines a review.
-   **Applicant:** An external user who works in the Grants Management portal. Submits proposals and acknowledges or declines results. After an award is created, the applicant themselves, their team members, or their contacts act on it as the recipient or the awardee.

Most records are assigned to one person, such as a merit review task to its reviewer. A grant program has an owner instead, and the owner stays the same in every state.

## Program setup and publication

The grant program manager creates the grant program, then requests approval and publishes it. After publication, dates on the grant program move it through its last three states.

\[Omitted image "psds-gmp-grants-program-setup-states.png"\] Alt text: State flows for the grant program and program timeline milestone, showing who each state is assigned to and whether each transition is a user action or a system action.

## Grant program states

|State|Reached when|Assigned to|
|-----|------------|-----------|
|Draft|The grant program manager creates the grant program and works through the setup activities in the program setup playbook.|Program owner, the grant program manager who created it|
|Pending Approval|The grant program manager selects Request Approval in the publish stage. The request goes to an approver from the internal program team, or to the grant program director.|Program owner. The approval request is with the approver.|
|Ready to Publish|The approver approves the request, or the grant program manager selects Skip approval.|Program owner|
|Waiting for Publication|The grant program manager publishes the program with Schedule Publication. The program waits for its scheduled date.|Program owner|
|Published|The program is published to the Grants Management portal, either right away with Publish Now or when the scheduled date is reached.|Program owner|
|Accepting Proposals|The proposal publication date is reached, and applicants can submit proposals. A flow that starts when the proposal publication date is set makes the change.|Program owner|
|Proposals Closed|The proposal close date is reached. Applicants can't submit new proposals, and merit review can start. A flow that starts when the proposal close date is set makes the change.|Program owner|
|Announcement Removed|The announcement removal date is reached, and the program is removed from the announcement page in the portal. A flow that starts when the announcement removal date is set makes the change. Terminal.|Program owner|

When the program lifecycle stepper is turned on, its steps follow these states. See [Configure program lifecycle stepper](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-pgr-lifecycle-stepper.md).

## Program timeline milestone states

Program timeline milestones are key dates on the program announcement, such as a launch date or a deadline. They aren't the performance milestones on an award, and their states don't map to performance milestone states.

|State|Reached when|Assigned to|
|-----|------------|-----------|
|Upcoming|The milestone date hasn't been reached.|Not assigned|
|Achieved|The milestone has been met. Terminal.|Not assigned|
|Missed|The milestone date passed before the milestone was met. Terminal.|Not assigned|

## Proposal intake and review

An applicant submits a proposal from the Grants Management portal. The grant program manager screens it, then creates merit review tasks so that reviewers can score it. When every review is final, the proposal is ready for the funding decision.

\[Omitted image "psds-gmp-grants-proposal-intake-states.png"\] Alt text: State flows for a proposal and a merit review task during intake and review.

## Proposal states during intake and review

Applicants see a simpler proposal status in the portal. When a proposal moves to Draft, New, or Screening, its status changes to In progress, Submitted, or In review.

|State|Reached when|Assigned to|
|-----|------------|-----------|
|Draft|The applicant starts a proposal in the portal, and can save it and come back to it later.|Applicant|
|New|The applicant signs and submits the proposal.|Not assigned until a grant program manager takes the proposal|
|Screening|The proposal is routed to the grant program manager for screening. The grant program manager reviews the proposal, confirms eligibility, approves new contacts, and verifies documents.|Grant program manager|
|Awaiting Documentation|The grant program manager asks the applicant for more documents during screening. When the applicant provides them, the proposal returns to Screening.|Applicant|
|Screening failed|The proposal doesn't pass screening.|Grant program manager|
|Ineligible|The eligibility check finds that the applicant doesn't meet the program's eligibility rules.|Grant program manager|
|Ready for review|The proposal passes screening and moves to the evaluation stage.|Grant program manager|
|Review tasks created|The grant program manager selects a reviewer group and selects Create Tasks.|Grant program manager|
|Review in progress|The grant program manager selects Release Tasks to send the merit review tasks to the reviewers.|Grant program manager|
|Ready for proposal|Every merit review task on the proposal reaches a final state. The system calculates the proposal's final score, and the grant program manager can add the proposal to a funding proposal.|Grant program manager|

## Merit review task states

The grant program manager creates one merit review task for each reviewer in the selected reviewer group. Until a review task is complete, the grant program manager can still change the reviewers.

|State|Reached when|Assigned to|
|-----|------------|-----------|
|Draft|The grant program manager creates the tasks by selecting Create Tasks. Selecting Reset State also moves tasks back to Draft.|Merit reviewer|
|In Progress|The grant program manager selects Release Tasks. Reviewers are notified in the Reviewer Service Portal.|Merit reviewer|
|Complete|The reviewer submits scores for the proposal. Terminal.|Unchanged|
|Declined|The reviewer declines the review. The grant program manager is notified and can cancel the task or assign a new reviewer group.|Unchanged|
|Cancelled|The grant program manager cancels a declined review task. Terminal.|Unchanged|

## Funding decision and results

The grant program manager marks each reviewed proposal for funding or for decline, then submits a funding proposal to the grant program director. The director's decision updates every proposal in it. Result letters then go to applicants, and each applicant acknowledges or declines the result.

\[Omitted image "psds-gmp-grants-funding-decision-states.png"\] Alt text: State flows for a proposal, the funding allocation review task and the result letter task during the funding decision.

## Proposal funding status

Each proposal also has a funding status. When the funding status changes, the system moves the proposal to its next decision state.

|Funding status|Set when|
|--------------|--------|
|Undecided|The proposal hasn't been marked for funding or for decline.|
|Marked for funding|The grant program manager marks the proposal for funding while building the funding proposal.|
|Marked for decline|The grant program manager marks the proposal for decline while building the funding proposal.|
|Submitted for funding|The grant program manager submits the funding proposal with this proposal marked for funding.|
|Submitted for decline|The grant program manager submits the funding proposal with this proposal marked for decline.|
|Funding confirmed|The grant program director approves the funding proposal.|
|Decline confirmed|The grant program director approves the funding proposal, which confirms the proposals submitted for decline.|
|Returned|The grant program director rejects the funding proposal. The rejection reason is added to the proposal.|
|Ineligible|The proposal is found ineligible.|
|Funding reclaimed|The applicant declines the award or doesn't respond, or the grant program manager cancels a Draft award. When the applicant declines or doesn't respond, the proposal's allocated budget is reset to zero.|

## Proposal states during the funding decision

|State|Reached when|Assigned to|
|-----|------------|-----------|
|Decision proposed|The proposal's funding status changes to Submitted for funding or Submitted for decline.|Grant program manager|
|Award pending|The funding status changes to Funding confirmed.|Grant program manager|
|Decline pending|The funding status changes to Decline confirmed.|Grant program manager|
|Award acknowledged|After the result letter is released, the applicant selects Acknowledge on the Results tab in the portal.|Grant program manager|
|Declined by applicant|The applicant selects Decline on the Results tab. The system sets the funding status to Funding reclaimed and resets the allocated budget to zero.|Grant program manager|
|No response|The applicant doesn't respond to the result. The system reclaims the funding, as it does for a declined award.|Grant program manager|
|Declined by agency|The decline result letter is released to the applicant.|Grant program manager|
|Closed|The grant program manager records the outcome, which closes the proposal. Terminal.|Grant program manager|

## Funding allocation review task states

Submitting a funding proposal creates a funding allocation review task for the grant program. The task lists the proposals in the funding proposal and the total allocated budget. The grant program director approves or rejects the whole funding proposal, not single proposals in it. After a rejection, the grant program manager builds and submits a new funding proposal.

|State|Reached when|Assigned to|
|-----|------------|-----------|
|Open|The grant program manager submits the funding proposal.|Grant program manager|
|Awaiting approval|Approval is requested on the task.|Grant program director, as the approver|
|Approved|The approver approves the request. Proposals submitted for funding move to Funding confirmed, and a notification is sent. Terminal.|Unchanged|
|Rejected|The approver rejects the request. Each proposal in it gets the funding status Returned, with the rejection reason, and a comment is added to the task. Terminal.|Unchanged|

## Result letter task states

In the decision stage, the grant program manager creates a result letter for each proposal. The letters are released together, so no applicant hears before every decision on the program is final.

|State|Reached when|Assigned to|
|-----|------------|-----------|
|Ready for release|The result letter for the proposal is ready and waits to be released with the others.|Grant program manager|
|Closed|The grant program manager releases the result letters. The applicant is notified in the portal and can view the letter on the Results tab. Terminal.|Grant program manager|

## Award management

When a proposal's funding is confirmed and the applicant acknowledges the result letter, the grant program manager creates the award from the result notice. The award, its performance milestones, and its disbursements each have their own states. For their transitions, assignment, and cancellation rules, see [Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md).

|Record|States|
|------|------|
|Award|Draft, Active, Cancelled|
|Performance milestone|Draft, Planned, In Progress, Returned, Overdue, Completed, Not completed, Cancelled|
|Disbursement|Draft, Pending prerequisite, In Progress, Returned, Overdue, Approved, Rejected, Disbursed, Cancelled|

Cancelling a Draft award sets the proposal's funding status to Funding reclaimed and returns the allocated budget to the program's remaining budget.

**Related topics**  


[Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md)

[Configure program lifecycle stepper](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-pgr-lifecycle-stepper.md)

