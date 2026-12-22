---
title: Create grant awards from result notices
description: Create award records for one or more successful proposals from the grant program's Results notices tab. Each award is created in the Draft state with its details carried over from the grant program and the proposal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-using-gmp-create-grant-award.html
release: brazil
topic_type: task
last_updated: "2026-11-03"
reading_time_minutes: 3
keywords: [create grant award, manual award creation, result notices, Create Awards]
breadcrumb: [Award management, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create grant awards from result notices

Create award records for one or more successful proposals from the grant program's **Results notices** tab. Each award is created in the **Draft** state with its details carried over from the grant program and the proposal.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager

The grant program manager must have released the grant program's results. For each proposal, the funding status is Funding confirmed, the applicant has acknowledged the result letter, and the result notice case task is Closed. For releasing results, see [Release result notices to applicants](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gm-release-result-notices-task.md).

## About this task

The grant program manager creates awards from the result notices that recorded the funding decision, which keeps the award traceable to the decision and avoids re-entering data that the program and proposal already hold. A grant program manager can create awards for several proposals in one action.

## Procedure

1.  Navigate to **All** &gt; **Public Sector Workspace**.

2.  Open the grant program that the awards are for.

3.  Select the **Results notices** tab.

4.  Select the check box beside each result notice to create an award for.

    A result notice is eligible when its proposal is Funding confirmed, the applicant has acknowledged the result letter, and the result notice case task is Closed. If a selected proposal already has an award, no awards are created and an error message appears.

5.  Select **Create Awards**.

6.  In the confirmation window, select **Confirm**.

    If any selected result notice isn't eligible, no awards are created and an error message appears.


## Result

Each award is created in the **Draft** state, with the following values carried over.

|On the award|Carried over from|
|------------|-----------------|
|Grant Program|The proposal's grant program|
|Proposal|The proposal that the award belongs to|
|Contact|The proposal's contact|
|Assigned to|The grant program manager named as Program lead on the grant program|
|Allocated budget|The proposal's allocated budget|
|Plan type and Fund distribution type|The grant program's disbursement configuration|

Each award also gets the goals and deliverables from the proposal, the Internal team from the grant program, and a Recipient team that starts with the proposal applicant and the key personnel named in the proposal. The internal team is copied from the grant program once both award dates are saved.

The award start date and award end date aren't carried over from the proposal. Enter them on the **Details** tab, because the grant program manager can't activate the award without them.

## What to do next

A new award is incomplete until the grant program manager reviews its tabs and activates it. See [Grant award records in the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-grant-award-record.md) and [Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md).

**Related topics**  


[Grant award records in the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-grant-award-record.md)

[Track the awards of a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-program-awards-tab.md)

[Release result notices to applicants](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gm-release-result-notices-task.md)

