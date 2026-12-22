---
title: Grant Proposal funding statuses
description: Status values a grant proposal can hold during the Funding Allocation workflow, including the trigger, the responsible role, and whether the status is terminal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-gm-proposal-funding-status-ref.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Grants Management reference, Reference, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Grant Proposal funding statuses

Status values a grant proposal can hold during the Funding Allocation workflow, including the trigger, the responsible role, and whether the status is terminal.

<table><thead><tr><th>

Status

</th><th>

Definition

</th><th>

Triggered by

</th><th>

Role

</th><th>

Terminal

</th></tr></thead><tbody><tr><td>

Undecided

</td><td>

Default state after scoring. No recommendation applied.

</td><td>

System \(automatic\)

</td><td>

None

</td><td>

No

</td></tr><tr><td>

Marked for Funding

</td><td>

Grant program manager has flagged the proposal for potential funding. Tentative and reversible before submission.

</td><td>

Mark for funding action

</td><td>

Grant program manager

</td><td>

No

</td></tr><tr><td>

Marked for Decline

</td><td>

Grant program manager has flagged the proposal for potential decline. Tentative and reversible before submission.

</td><td>

Mark for decline action

</td><td>

Grant program manager

</td><td>

No

</td></tr><tr><td>

Submitted for Funding

</td><td>

Grant program manager has submitted the proposal to the Grant Program Director for potential funding as part of a Funding Request. Proposals are locked.

</td><td>

Send for approval action

</td><td>

Grant program manager

</td><td>

No

</td></tr><tr><td>

Submitted for Decline

</td><td>

Grant program manager has submitted the proposal to the Grant Program Director for potential decline as part of a Funding Request. Proposals are locked.

</td><td>

Send for approval action \(decline track\)

</td><td>

Grant program manager

</td><td>

No

</td></tr><tr><td>

Funding confirmed

</td><td>

Grant Program Director has confirmed the funding recommendation. Proceeds to award notice generation, agreement signing, and contracting.

</td><td>

Grant Program Director approves the funding request

</td><td>

Grant Program Director

</td><td>

Yes

</td></tr><tr><td>

Decline confirmed

</td><td>

Proposal formally declined after Grant Program Director review. Proceeds to rejection letter generation.

</td><td>

Grant Program Director approves the funding request \(decline track\)

</td><td>

Grant Program Director

</td><td>

Yes

</td></tr><tr><td>

Returned

</td><td>

Grant Program Director has sent the proposal back for revision. Proposal remains in the Returned state in the grant program manager's working queue. Budget is released.

</td><td>

Grant Program Director rejects the funding request

</td><td>

Grant Program Director

</td><td>

No

</td></tr><tr><td>

Ineligible

</td><td>

The proposal failed screening. It's excluded from funding decisions and from the grant program's budget breakdown.

</td><td>

Reject Proposal action during screening

</td><td>

 

</td><td>

Yes

</td></tr><tr><td>

Funding reclaimed

</td><td>

The funds allocated to the proposal were returned to the grant program's remaining budget, and the proposal's allocated budget is cleared. This happens in the following cases. The award created for the proposal is cancelled while in Draft. The applicant declines the award. The applicant doesn't respond to the award result letter by the response deadline.

</td><td>

-   Cancel award action on a Draft award
-   Proposal state changes to **Declined by applicant** or **No response** \(system\)

</td><td>

Grant program manager or Grant Program Director \(Cancel award\). None for a decline or no response.

</td><td>

Yes

</td></tr></tbody>
</table>